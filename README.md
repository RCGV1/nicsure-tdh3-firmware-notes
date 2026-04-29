# NicSure TD-H3 Firmware Notes

Public, fact-based notes for building software that talks to TD-H3 radios running
NicSure firmware.

These notes were distilled from the NicTUI implementation and live-radio testing
work through NicTUI release `v1.0.5`, commit
`7ec01e961a92310d427bbe7b7883e78a4dfe0b40`.

This repository is not a firmware image, flashing package, or endorsement by
TIDRADIO or NicSure. It is an interoperability reference for app developers.

## What Is Documented

- USB serial programming transport.
- Native BLE programming transport.
- Codeplug and settings layout facts that NicTUI currently uses.
- Channel, scan preset, band plan, DTMF, and group-label record layouts.
- Public file formats for backups and channel import/export.
- Bootloader flashing transaction facts used by NicTUI.
- Live/PVOJH mode behavior and guardrails.
- Remote telemetry and experimental remote-control findings.
- Safe app-builder workflows for backup, validation, write, and verification.

## Status

| Area | Status | Notes |
| --- | --- | --- |
| USB serial block reads/writes | Implemented in NicTUI | Normal codeplug workflows use this path. |
| BLE programming transport | Implemented in NicTUI | Uses Nordic-style FF00/FF01/FF02 service layout. |
| Settings and channel parsing | Implemented in NicTUI | Endianness is inferred from radio data. |
| Live/PVOJH block access | Experimental | Some NicSure builds route the opener into remote parsing. |
| Remote telemetry | Partially decoded | Voltage/status/display-update packets are observable. |
| Remote control | Not generally proven | Treat control as unconfirmed unless a decoded state delta is observed. |

## Start Here

- [Overview](docs/overview.md)
- [Compatibility](docs/compatibility.md)
- [Serial Protocol](docs/serial-protocol.md)
- [BLE Transport](docs/ble-transport.md)
- [Memory Map](docs/memory-map.md)
- [Codeplug Records](docs/codeplug-records.md)
- [File Formats](docs/file-formats.md)
- [Firmware Flashing](docs/firmware-flashing.md)
- [Remote Telemetry and Control](docs/remote-telemetry-control.md)
- [Building Your Own App](docs/app-builder-guide.md)
- [Safety and Compliance](docs/safety-and-compliance.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Evidence Index](docs/evidence-index.md)

## Source Baseline

All source-code links point at:

`https://github.com/RCGV1/NicTUI/tree/7ec01e961a92310d427bbe7b7883e78a4dfe0b40`

If NicTUI changes later, update this repository by citing the newer commit and
recording what changed.

## For App Developers

A safe first implementation should:

1. Open USB serial or BLE.
2. Perform the `0x01` echo handshake.
3. Probe firmware identity before writes.
4. Read and save a full 8 KiB backup.
5. Validate user edits locally.
6. Write only the minimum necessary 32-byte blocks.
7. Re-read changed data and verify it.

Do not use remote-control success as a prerequisite for codeplug editing. Remote
telemetry and programming access are separate workflows.

## Sensitive Data Policy

Do not commit:

- Real codeplug dumps or EEPROM backups.
- Real channel plans, DTMF presets, or private group labels.
- Personal BLE UUIDs, serial paths, screenshots, or logs.
- Apple Developer certificates, notary keys, GitHub secrets, or signing assets.
- Local debug, capture, or test artifact directories.

## License

Documentation and examples are released under the MIT License. See
[LICENSE](LICENSE).
