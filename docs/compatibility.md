# Compatibility

This page separates facts observed in NicTUI from assumptions an app should not
make.

## Known Target Class

| Target | Status | Evidence |
| --- | --- | --- |
| TD-H3 with NicSure firmware | Supported by NicTUI for programming workflows | Firmware detection uses settings magic `0xD82F`. |
| TD-H3 with stock/original firmware | Not a NicSure target | NicTUI treats non-`0xD82F` settings magic as stock/original or unsupported. |
| Other TD-H3-derived firmware | Unknown | Do not assume layout, live mode, or remote behavior matches NicSure. |

Source:
[firmware classification](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/device.rs#L1428-L1461).

## Feature Matrix

| Feature | USB serial | BLE | Notes |
| --- | --- | --- | --- |
| Echo handshake | Supported | Supported | Both paths expose byte-stream semantics to the protocol layer. |
| Full 8 KiB backup | Supported | Supported | Normal block reads use 256 blocks of 32 bytes. |
| Channel read/write | Supported | Supported | Use channel endianness inference before packing writes. |
| Settings read/write | Supported | Supported | Use settings magic to classify firmware. |
| Raw codeplug backup/restore | Supported | Supported | Backup files are raw 8 KiB EEPROM images. |
| CSV/JSON channel import/export | Supported | Supported | File parsing happens host-side before block writes. |
| Firmware flashing | USB bootloader only | Not documented over BLE | Uses a separate 115200 baud bootloader flow. |
| Live/PVOJH block access | Experimental | Experimental | Some builds route the opener into remote parsing. |
| Remote telemetry | Partially decoded | Partially decoded | Battery/status/display packets can be observed. |
| Remote control | Unconfirmed by default | Unconfirmed by default | Require decoded state-delta evidence per target/build. |

## App Behavior Recommendations

- Treat USB and BLE as transports for the same programming protocol.
- Require firmware detection before enabling NicSure-only writes.
- Require a full backup before any write.
- Present remote control as experimental unless your app captures decoded
  command-result evidence on the current target.
- Do not infer compatibility from BLE name alone; scan/connect only proves the
  BLE transport is reachable.

## What To Record For New Reports

Useful public compatibility reports include:

- radio model and firmware version, if known
- transport used: USB serial or BLE
- whether the `0x01` handshake succeeded
- whether settings magic parsed as `0xD82F`
- whether full backup, edited write, and readback verification succeeded
- whether remote telemetry appeared
- whether remote control produced a decoded state delta

Do not publish private channel plans, EEPROM dumps, personal device IDs, or logs
that contain local machine paths.
