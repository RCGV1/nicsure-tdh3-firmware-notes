# Remote Telemetry And Control

Remote mode is the least complete part of the findings. The transport can show
telemetry and display-update packets, but reliable remote control is not proven
for every NicSure build.

## Remote Session Constants

| Item | Value |
| --- | --- |
| Remote baud | `38400` |
| Sync byte | `0x01` |
| Sync count | `10` |
| Remote start | `0x4A` |
| Remote stop | `0x4B` |
| Release byte in newer command path | `0xFF` |
| ACK timeout | `500 ms` |
| BLE settle delay | `350 ms` |

Source:
[remote constants](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/remote.rs#L12-L21).

## Session Phases

NicTUI models remote sessions with:

- `opening`
- `armed`
- `probing`
- `live`
- `recovering`
- `stopped`

Source:
[RemoteSessionPhase](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/remote.rs#L23-L45).

## Remote Mode Entry

Observed/implemented entry sequence:

1. Open transport.
2. Send ten `0x01` bytes and `0x4B` as bootstrap cleanup.
3. Send `0x4A`.
4. Require immediate `0x4A` echo.

Remote-off sends `0x4B`.

Sources:
[remote_on helper](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/remote.rs#L654-L689),
[remote_off helper](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/remote.rs#L691-L699).

## Packet Families

Decoded packet families in NicTUI:

| Opcode | Meaning |
| --- | --- |
| `0x64` | Display text |
| `0x65` | Draw rectangle |
| `0x66` | Draw symbol |
| `0x67` | Signal strength style packet |
| `0x68`, `0xE8` | Noise level style packet |
| `0x69`, `0xE9` | Signal bar position style packet |
| `0x70..0x7F` | Small status |
| other nonzero | Unknown frame with preserved payload |
| `0x00` | Ignored no-op/noise byte |

Sources:
[RemotePacket model](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L28-L74),
[packet parser](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L1210-L1338).

## Idle Telemetry

Known idle telemetry examples:

- `0x70 00 00` is treated as an idle small-status candidate.
- Display text ending in `V`, such as `6.5V`, is treated as battery text when
  positioned in the lower display area.

Source:
[idle telemetry classification](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L151-L159).

## Command Encoding

NicTUI has two command strategies:

- `raw-key`: logical key code translated to programmer wire byte, followed by
  release.
- `sequence`: arbitrary byte sequence for experiments.

Known mapping in NicTUI:

| Logical key | Logical code | Programmer byte |
| --- | --- | --- |
| menu | `0x0B` | `0x8A` |
| up | `0x0C` | `0x8B` |
| down | `0x0D` | `0x8C` |
| exit | `0x0E` | `0x8D` |
| star | `0x0F` | `0x8E` |
| pound | `0x10` | `0x8F` |
| V/M | `0x11` | `0x91` |
| flashlight | `0x12` | `0x92` |
| PTT-A | `0x13` | `0x90` |
| PTT-B | `0x1A` | `0x91` |

Source:
[programmer_remote_key_code](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/remote.rs#L285-L310).

## Control Evidence Rule

Do not treat any of the following as proof of control:

- an RX echo
- surfaced telemetry
- battery voltage text
- unknown packets
- PVOJH opener collision
- carrythrough telemetry after a command

Remote control is confirmed only when a command produces a decoded state delta.

Sources:
[remote evidence tests](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/remote.rs#L1173-L1197),
[README remote notes](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/README.md#L413-L417).

## Known Unknowns

- Unknown frames are intentionally preserved, but their semantic meaning is not
  decoded.
- The telemetry-prime sequence can wake telemetry without proving command
  control.
- BLE programming access and remote control are separate workflows.
- Some NicSure builds expose telemetry but no confirmed control path through the
  tested sequences.
