# Codeplug Records

This page documents record layouts currently implemented by NicTUI. Treat these
as interoperability facts, not as a complete vendor specification.

## Channel Record

Each channel occupies one 32-byte EEPROM block. Channel 1 is stored at block 2,
so the block number is `channel_number + 1`.

| Offset | Size | Field | Encoding |
| --- | --- | --- | --- |
| `0x00` | 4 | RX frequency | `u32`, selected channel endianness, `MHz * 100000` |
| `0x04` | 4 | TX frequency | `u32`, selected channel endianness, `MHz * 100000` |
| `0x08` | 2 | RX tone | tone encoding below |
| `0x0A` | 2 | TX tone | tone encoding below |
| `0x0C` | 1 | power | raw byte |
| `0x0D` | 2 | groups | four 4-bit group slots packed into a `u16` |
| `0x0F` | 1 | flags | bitfield below |
| `0x10` | 4 | reserved | written as `0xFF` by NicTUI |
| `0x14` | 12 | channel name | ASCII/UTF-8 bytes, space/NUL padded |

Channel flag byte:

| Bits | Meaning |
| --- | --- |
| bit 0 | bandwidth: `0` wide, `1` narrow |
| bits 1-2 | modulation: `0` LSB, `1` FM, `2` AM, `3` USB |
| bit 3 | active/position flag |
| bits 4-5 | PTT ID |
| bit 6 | reverse |
| bit 7 | busy lock |

Tone encoding:

| Human value | Raw value |
| --- | --- |
| `Off` | `0x0000` |
| analog CTCSS, for example `94.8` | tone Hz times 10, stored as `u16` |
| normal DCS, for example `D023n` | `0x8000 | code` |
| inverted DCS, for example `D023i` | `0xC000 | code` |

NicTUI treats a fully erased slot and one known synthesized placeholder record
as empty.

Sources:
[parse_channel](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L806-L905),
[pack_channel](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L907-L973),
[tone helpers](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L1794-L1821).

## VFO Memories

The first two EEPROM blocks are parsed using the same channel-record layout and
are treated as VFO memories A and B.

Source:
[VFO extraction](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/codeplug.rs#L79-L96).

## VFO State In Settings

The settings block stores two 19-byte VFO state records starting at settings
offset `0x20`.

| Relative offset | Size | Field |
| --- | --- | --- |
| `0x00` | 1 | current group |
| `0x01` | 1 | last group |
| `0x02` | 16 | group-mode channel slots |
| `0x12` | 1 | mode |

The second VFO state starts 19 bytes after the first.

Source:
[settings VFO parsing](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L975-L990).

## Band Plan Record

Band plans start at offset `0x1A02`. There are 20 records, 10 bytes each.

| Offset | Size | Field | Encoding |
| --- | --- | --- | --- |
| `0x00` | 4 | start frequency | `u32`, inferred band-plan endianness |
| `0x04` | 4 | end frequency | `u32`, inferred band-plan endianness |
| `0x08` | 1 | max power | raw byte |
| `0x09` | 1 | flags | raw byte preserved when nonzero |

Known flag interpretations in NicTUI:

| Raw flag | Meaning used by NicTUI |
| --- | --- |
| `0x27` | TX allowed / wrap |
| `0x4A` | modulation flag set |
| `0xA0` | bandwidth flag set |

Source:
[band-plan parser](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L1361-L1408).

## Scan Preset Record

Scan presets start at offset `0x1B00`. There are 8 records, 20 bytes each.

| Offset | Size | Field | Encoding |
| --- | --- | --- | --- |
| `0x00` | 4 | start frequency | `u32`, inferred scan-preset endianness |
| `0x04` | 2 | range | `u16`, inferred scan-preset endianness |
| `0x06` | 2 | step | `u16`, inferred scan-preset endianness |
| `0x08` | 1 | resume | raw byte |
| `0x09` | 1 | persist | raw byte |
| `0x0A` | 1 | mode | high nibble preserved, low nibble maps modulation |
| `0x0B` | 8 | label | space-padded text |
| `0x13` | 1 | ultrascan/tail | raw byte preserved when not overridden |

Low-nibble modulation values used by NicTUI are `0`, `1`, and `2`.

Source:
[scan-preset parser](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L1410-L1489).

## DTMF Preset Record

DTMF presets start at offset `0x1CF0`. There are 20 records, 13 bytes each.

| Offset | Size | Field | Encoding |
| --- | --- | --- | --- |
| `0x00` | low nibble | digit count | maximum 9 digits |
| `0x00` | high nibble | digit 0 | 4-bit digit |
| `0x01..0x04` | nibbles | digits 1-8 | low nibble then high nibble |
| `0x05` | 8 | label | text bytes |

NicTUI preserves only the first 9 DTMF digits when packing.

Source:
[DTMF preset parser](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L1491-L1569).

## Group Labels

Group labels start at offset `0x1C90`. There are 16 labels, 6 bytes each.
NicTUI trims whitespace and NUL bytes on read, and truncates each label to 6
characters on write.

Source:
[group label parser](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L1572-L1608).
