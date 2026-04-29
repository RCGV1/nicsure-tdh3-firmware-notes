# Building Your Own App

This guide describes a conservative app architecture for TD-H3/NicSure support.

## Recommended Modules

| Module | Responsibility |
| --- | --- |
| Transport | USB serial and BLE byte streams. |
| Protocol | Handshake, block reads/writes, checksums, firmware probe. |
| Codeplug | Parse and pack channels/settings/records. |
| File Formats | Import/export CSV, JSON, and raw 8 KiB backups. |
| Safety | Backup, validation, dry-run, write confirmation, readback verify. |
| UI | Device selection, progress, warnings, recoverable errors. |
| Flashing | Optional bootloader flow, isolated from normal programming. |
| Remote Lab | Optional telemetry/probe console, clearly marked experimental. |

## Transport Interface

Use one common byte-stream interface for USB and BLE:

```text
trait RadioTransport:
    write_all(bytes)
    read_exact_or_timeout(length, timeout)
    clear_input()
```

BLE should subscribe to FF01 notifications and feed them into the same read
buffer used by serial.

## Probe Flow

```text
open transport
if !echo_handshake():
    show "radio did not respond"
read settings blocks
infer settings endianness
parse settings magic
if magic != 0xD82F:
    disable NicSure-only writes
read one or more channel blocks
infer channel endianness
show target summary
```

## Safe Write Flow

```text
read full 8 KiB backup
save backup outside app cache
parse current data
apply user edit in memory
validate field bounds
calculate affected 32-byte blocks
show diff summary
write affected blocks
re-read affected blocks
verify bytes match packed output
offer reboot only when needed
```

## BLE Flow

```text
scan for service 0000ff00-0000-1000-8000-00805f9b34fb
show name, RSSI, shortened stable ID
connect selected peripheral
discover FF01 and FF02
subscribe FF01
choose write-without-response if supported
chunk writes to 20 bytes
run normal protocol probe
```

## Error Handling

Good user-facing errors distinguish:

- no serial device found
- port busy
- no BLE adapter
- macOS Bluetooth permission problem
- BLE target not found
- BLE target ambiguous
- protocol handshake failed
- stock/original firmware
- checksum mismatch
- write acknowledgement failed
- readback verification failed

## What Not To Hide

Do not silently continue after:

- firmware probe fails
- checksum mismatch repeats
- write readback differs
- multiple BLE devices match a name
- remote control is unconfirmed

## Remote UI Guidance

If you build remote features, label them as telemetry/experimental unless your
app has evidence of a decoded control delta. A good remote screen shows:

- session phase
- last decoded packet
- idle telemetry status
- last command attempted
- whether control is confirmed
- unknown packet count

Avoid presenting battery voltage updates as control success.
