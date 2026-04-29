# Overview

NicSure firmware extends TD-H3-compatible radios with behavior that NicTUI uses
for programming, settings access, BLE transport, and limited remote telemetry.

This repository records observed behavior only. Claims are tied to NicTUI source
or tests at commit `7ec01e961a92310d427bbe7b7883e78a4dfe0b40`.

## Core Concepts

- The normal programming model is block-based EEPROM access.
- The codeplug window is 8 KiB.
- Blocks are 32 bytes.
- The common serial baud rate is 38,400.
- Firmware detection is based on a settings magic value, not on a marketing name.
- BLE is a transport for the programming protocol; it does not prove remote
  control.
- Remote telemetry is visible, but remote control is only confirmed when a
  command causes a decoded state delta.

## Known Good App Workflow

```text
discover target
  -> open transport
  -> echo handshake
  -> probe firmware
  -> read backup
  -> parse sections
  -> validate edit
  -> write changed blocks
  -> re-read and verify
```

## Compatibility Notes

The findings are based on TD-H3-class radios using NicSure firmware and NicTUI
v1.0.5. Stock/original firmware should be treated as unsupported for NicTUI live
read/write and remote workflows.

Some NicSure builds do not expose the same live/PVOJH behavior. App code should
detect support rather than assuming it.

## Confidence Labels

This repository uses:

- `confirmed`: implemented and tested in NicTUI or observed in repeated live use.
- `implemented`: implemented in NicTUI, but may still depend on firmware variant.
- `experimental`: useful for investigation, not a guaranteed app feature.
- `unknown`: captured activity exists, but semantics are not decoded.
