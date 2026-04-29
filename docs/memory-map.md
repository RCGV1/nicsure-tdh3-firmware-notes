# Memory Map

This page lists codeplug regions used by NicTUI. These are implementation facts,
not a full firmware memory map.

## Global Layout

| Region | Value |
| --- | --- |
| EEPROM/codeplug size | `0x2000` bytes |
| Block size | `32` bytes |
| Total blocks | `256` |

Source:
[protocol types](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/types.rs#L3-L7).

## Known Regions

| Region | Offset / block | Size / count | Notes |
| --- | --- | --- | --- |
| Channels | block `2`, offset `0x0040` | `198` records, each one block | Main channel table. |
| Settings | offset `0x1900`, block `200` | `4` blocks, `128` bytes | Contains NicSure magic `0xD82F`. |
| Band plan | offset `0x1A02`, block `208` | `20` records, 10 bytes each | Stored within 7 blocks. |
| Scan presets | offset `0x1B00`, block `216` | `8` records, 20 bytes each | Stored within 5 blocks. |
| Group labels | offset `0x1C90` | `16` labels, 6 bytes each | Region can span block boundaries. |
| DTMF presets | offset `0x1CF0`, block `231` | `20` records, 13 bytes each | Stored within 9 blocks. |

Sources:
[device region constants](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/device.rs#L30-L52),
[group label constants](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/types.rs#L8-L14).

## Settings Fields

NicTUI models the settings block as a typed structure. The first two bytes are
the NicSure magic:

```text
offset 0x00: magic u16, expected 0xD82F after endian inference
```

Selected public fields:

| Offset | Field |
| --- | --- |
| `0x02` | squelch |
| `0x03` | dual watch |
| `0x05` | active VFO |
| `0x06` | step |
| `0x0C` | PTT mode |
| `0x0E` | mic gain |
| `0x11` | battery style |
| `0x19` | LCD brightness |
| `0x46` | key lock |
| `0x47` | Bluetooth setting |
| `0x49` | key tones |
| `0x55` | TX timeout |
| `0x5C` | PIN |

Source:
[SettingsBlock layout](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/types.rs#L147-L203).

## Implementation Advice

- Treat untouched bytes as important.
- Prefer read-modify-write for small edits.
- Preserve existing endianness for settings.
- Validate field bounds before writing.
- Re-read the changed region after writing.
