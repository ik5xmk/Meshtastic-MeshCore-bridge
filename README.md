# Meshtastic ↔ MeshCore Bridge

**Version 0.07 · Experimental Windows application**

This project was created to bring together LoRa mesh experimenters using different network infrastructures. It enables bidirectional exchange of text messages between a selected Meshtastic channel and a selected MeshCore channel, without changing either radio protocol or modifying the device firmware.

## Architecture and requirements

```text
Meshtastic network <-- LoRa --> Meshtastic Client
                                      |
                                   TCP/IP
                                      |
                               Windows Bridge
                                      |
                                   TCP/IP
                                      |
MeshCore network   <-- LoRa --> MeshCore Companion
```

- A Meshtastic Client and a MeshCore Companion with compatible Wi-Fi/TCP interfaces.
- Both devices must already be configured for Wi-Fi and reachable over IP from the Windows computer running the bridge. USB serial and Bluetooth connections are not supported.
- The selected messaging channel and its encryption key must already be configured and active on each device. Channel names, indices and keys may differ between the two networks.
- **Exclusive access:** while the bridge is running, neither device may be used by other applications or client connections. Stop the bridge before connecting a management application.
- A Windows computer and the distributed `meshtastic_meshcore_bridge_v007.exe` executable.

## Operation

The bridge forwards only group text messages from the selected channels. Private messages, positions and telemetry are excluded. Forwarded messages carry an `[MT:sender]` or `[MC:sender]` prefix identifying their origin. A temporary duplicate cache and bridge-marker filtering reduce the risk of forwarding loops.

Messages exceeding the configured UTF-8 byte limit are **truncated rather than discarded**. The limit includes the origin prefix. Truncation preserves valid UTF-8 characters and the bridge marker; exceptionally long sender names may also be shortened. The console reports the original and resulting byte counts, and the statistics include a cumulative truncation counter.

If a radio connection is lost, both endpoints are closed and reconnected after the configured delay. Counters and the duplicate cache survive reconnections; pending queued messages are discarded. Invalid channel selection stops the application. Press Ctrl+C to stop the bridge and release both connections.

## Command-line arguments

### Required endpoint and channel selection

| Argument | Default | Description |
|---|---|---|
| `--mt-host HOST` | Required | Meshtastic IP address or hostname. |
| `--mc-host HOST` | Required | MeshCore IP address or hostname. |
| `--mt-channel NAME` | None | Exact stored Meshtastic channel name. Alternative to index selection. |
| `--mt-channel-index N` | None | Active Meshtastic slot (0–7). Alternative to name selection. |
| `--mc-channel NAME` | None | Exact stored MeshCore channel name. Alternative to index selection. |
| `--mc-channel-index N` | None | Active MeshCore slot (0–254). Alternative to name selection. |

Specify **exactly one** channel selector (name or index) for each endpoint. The actual slot must exist and be active. Names are matched exactly; use double quotes around names containing spaces. The primary Meshtastic channel may have an empty stored name even when an application displays the radio preset name. In that case, select slot 0 by index. Active channels are listed at startup.

### Optional arguments

| Argument | Default | Description |
|---|---|---|
| `--mt-port N` | `4403` | Meshtastic TCP port (1–65535). |
| `--mc-port N` | `5000` | MeshCore TCP port (1–65535). |
| `--mc-scan-slots N` | `8` | Fallback slot count when the device does not report its maximum (1–255). |
| `--reconnect-seconds N` | `15` | Delay before reconnecting both endpoints, in seconds. |
| `--max-bytes N` | `120` | Maximum forwarded UTF-8 bytes including prefix; longer messages are truncated (minimum 7). |
| `--dedup-seconds N` | `300` | Duplicate cache lifetime, in seconds. |
| `--queue-size N` | `100` | Maximum number of pending messages. |
| `--tx-interval N` | `1` | Delay between normal transmissions, in seconds; 0 disables the delay. |
| `--listen-only` | Off | Receive messages without forwarding them. |
| `--self-test` | Off | Simulated reception and real RF transmission; overrides listen-only. |
| `--test-interval N` | `10` | Delay between test transmissions, in seconds. |
| `--test-count N` | `3` | Test messages per direction (1–50). |
| `--stats-interval N` | `0` | Periodic statistics interval, in seconds; 0 disables periodic output. |
| `--stats-on-reconnect` | Off | Print statistics before reconnection. |
| `--stats-on-exit` | On | Print final statistics. |
| `--no-stats-on-exit` | Off | Disable final statistics. |
| `--error-traceback` | Off | Show detailed tracebacks for expected connection errors. |
| `--link-debug` | Off | Show per-second link diagnostics during self-test. |
| `-h`, `--help` | — | Display command-line help and exit. |
| `--version` | — | Display the application version and exit. |

### Optional MQTT output

| Argument | Default | Description |
|---|---|---|
| `--mqtt-host` | Disabled | Broker IP address or DNS name; enables publish-only mode alongside the radio bridge. |
| `--mqtt-port` | `1883` | TCP port. Set explicitly for TLS. |
| `--mqtt-root` | `meshbridge` | Common prefix. Use `--mqtt-root=` for independent full paths. |
| `--mqtt-mt-topic` | `meshtastic/rx` | Meshtastic source suffix. |
| `--mqtt-mc-topic` | `meshcore/rx` | MeshCore source suffix. |
| `--mqtt-user` | None | Optional broker username. |
| `--mqtt-password-env` | `BRIDGE_MQTT_PASSWORD` | Environment variable containing the password, read only with a username. |
| `--mqtt-qos` | `1` | 0 or 1. QoS 1 can deliver duplicates. |
| `--mqtt-tls` | Off | Enable certificate-verified TLS. Use on untrusted networks; otherwise credentials and messages travel in clear text. |

Only accepted messages from the selected channels are exported after loop and duplicate filtering, before RF truncation. No MQTT subscriptions, retained publications or simulated test events. Use `meshbridge/#` to subscribe to both default topics. Example UTF-8 JSON:

```json
{"schema":1,"event_id":"958306a6-3028-4d33-8479-2dc8333059f4","timestamp":"2026-12-26T15:45:00+00:00","network":"meshtastic","channel_index":1,"channel":"CHANNEL1","sender":"NODE1","text":"Hello"}
```

Timestamp is UTC processing time. Channel may be empty. MeshCore sender is parsed from the text prefix. Use event_id to identify MQTT redeliveries. Broker reconnects independently. Offline messages are skipped and logged; queued does not mean delivered. Shutdown can lose pending events. Run a persistent subscriber for history. Restrict broker access and obtain permission before exporting decrypted messages.

### How MQTT publication topics are built

Set `--mqtt-host` to enable publishing. For each accepted message, the bridge selects **one topic based on the receiving network**, not the network to which the message is forwarded. It joins the common root and the source-specific suffix with `/`:

| Received from | Root (`--mqtt-root`) | Suffix added by the bridge | Published topic |
|---|---|---|---|
| Meshtastic | `meshbridge` (default) | `meshtastic/rx` | `meshbridge/meshtastic/rx` |
| MeshCore | `meshbridge` (default) | `meshcore/rx` | `meshbridge/meshcore/rx` |
| Meshtastic | `lab/bridge01` | `meshtastic/rx` | `lab/bridge01/meshtastic/rx` |
| MeshCore | `lab/bridge01` | `meshcore/rx` | `lab/bridge01/meshcore/rx` |

For example, with `--mqtt-root lab/bridge01`, subscribe to `lab/bridge01/#` in an external MQTT client to receive both streams. To monitor only MeshCore, subscribe to `lab/bridge01/meshcore/rx`. The bridge does not append the channel name, slot or sender to the topic. These values are in the JSON payload.

To replace the default suffixes, add the following options to the bridge command:

```cmd
--mqtt-root lab/bridge01 --mqtt-mt-topic mt/in --mqtt-mc-topic mc/in
```

The resulting topics are `lab/bridge01/mt/in` and `lab/bridge01/mc/in`. To use two independent paths without a shared prefix, specify an empty root:

```cmd
--mqtt-root= --mqtt-mt-topic siteA/radio/mt --mqtt-mc-topic siteB/radio/mc
```

The bridge publishes directly to `siteA/radio/mt` and `siteB/radio/mc`. It strips leading and trailing slashes from each component before joining them. Omission of `--mqtt-root` restores the default prefix; it does not disable it.

### Setting the MQTT password on Windows

When `--mqtt-user` is supplied, the bridge reads the broker password from the `BRIDGE_MQTT_PASSWORD` environment variable at startup. **Do not pass the password as a command-line argument.** Choose either method below before launching the executable.

**Temporary setting (Command Prompt).** Replace `YOUR_PASSWORD` with the actual password. Run both commands in the same `cmd.exe` window. The variable is available to programs started from this window and disappears when the window closes.

```cmd
set "BRIDGE_MQTT_PASSWORD=YOUR_PASSWORD"
meshtastic_meshcore_bridge_v007.exe --mt-host 192.168.1.100 --mt-channel-index 1 --mc-host 192.168.1.101 --mc-channel-index 2 --mqtt-host broker.example.org --mqtt-port 8883 --mqtt-tls --mqtt-user bridge01
```

Replace the example addresses, channel indices and username with your own. This example assumes a TLS-enabled broker on port 8883. The `set` command displays the password while you type it. Use the Windows dialog below to avoid shell interpretation of special characters.

**Persistent setting (Windows 10/11).**

1. Press **Win + R**, enter `sysdm.cpl` and press **Enter**.
2. Select **Advanced → Environment Variables**.
3. Under **User variables**, click **New** for the account running the bridge. If the variable already exists, select it and click **Edit**. Use **System variables** only if all accounts need access; this normally requires administrator privileges.
4. Enter `BRIDGE_MQTT_PASSWORD` as the variable name and the actual broker password as the value, without surrounding quotes. Click **OK** to close each dialog.
5. Close and reopen your terminal, then restart the bridge with `--mqtt-user` and your broker username. You do not need to repeat the `set` command.

To check that the variable is present without printing its value, run this in the new Command Prompt:

```cmd
if defined BRIDGE_MQTT_PASSWORD (echo Password variable is set) else (echo Password variable is missing)
```

This checks presence only, not broker authentication. For a different variable name, create it using either method above and specify `--mqtt-password-env MY_MQTT_SECRET`. The option takes the **variable name**, not its value. Environment variables are not an encrypted credential store. Prefer user scope and avoid saving passwords in batch files or publishing them on GitHub.

## Windows command examples

Open Command Prompt in the directory containing the executable. Replace the example IP addresses and channel selectors with your own configuration.

**Select both channels by name:**

```cmd
meshtastic_meshcore_bridge_v007.exe --mt-host 192.168.1.100 --mt-channel CHANNEL1 --mc-host 192.168.1.101 --mc-channel GROUP1
```

**Select both channels by index:**

```cmd
meshtastic_meshcore_bridge_v007.exe --mt-host 192.168.1.100 --mt-channel-index 1 --mc-host 192.168.1.101 --mc-channel-index 2
```

**Select the Meshtastic primary slot by index and MeshCore by name:**

```cmd
meshtastic_meshcore_bridge_v007.exe --mt-host 192.168.1.100 --mt-channel-index 0 --mc-host 192.168.1.101 --mc-channel GROUP1
```

**Publish both sources under a custom root:**

```cmd
meshtastic_meshcore_bridge_v007.exe --mt-host 192.168.1.100 --mt-channel-index 1 --mc-host 192.168.1.101 --mc-channel GROUP1 --mqtt-host 192.168.1.102 --mqtt-root lab
```

## Diagnostics and testing

The console reports reception, transmission, truncation, duplicate filtering and connection events. Statistics are cumulative and periodic output is disabled by default. A TX submission indicates that the command was submitted to the device (with a positive API response for MeshCore), not that remote radio reception has been confirmed.

Listen-only mode allows reception testing without RF forwarding. MQTT remains active if enabled. Self-test mode simulates incoming messages, sends real RF test messages in both directions, ignores normal incoming traffic and exits when the test completes. It does not verify actual RF reception. The queue capacity must be at least twice the configured test count.

## Experimental status and disclaimer

The original radio bridge, and the MQTT extension, was tested with the latest Meshtastic and MeshCore LoRa firmware versions available in November 2026. This is a historical test reference, not a guarantee of compatibility with every device or later firmware release.

**This software is experimental and provided AS IS. No technical assistance or support is offered, and no warranty or guarantee of correct operation, availability, compatibility or message delivery is provided. Use it at your own risk.**

Use only authorized channels, inform participants that messages may be forwarded to another network, and comply with applicable radio regulations. The bridge handles decrypted text and retransmits it according to the destination device configuration. It does not add encryption to the IP connection. Use a trusted IP network and do not expose device ports directly to the Internet. Loop prevention is not guaranteed in every network topology.
