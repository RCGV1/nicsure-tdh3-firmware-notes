# File Formats

This page documents public file formats used by NicTUI. It does not include
private radio dumps or sample codeplugs.

## Codeplug Backup

NicTUI uses `.nfw` as a raw EEPROM/codeplug backup extension.

| Property | Value |
| --- | --- |
| File size | exactly `8192` bytes |
| Contents | raw 8 KiB EEPROM/codeplug image |
| Block size | 32 bytes |
| Block count | 256 |

NicTUI rejects backup files whose size is not exactly 8 KiB.

Source:
[codeplug load/save](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/codeplug.rs#L10-L33).

## Channel JSON

Channel JSON is a pretty-printed array of channel objects. Field names match the
`Channel` model:

```json
[
  {
    "channel_num": 1,
    "name": "EXAMPLE",
    "rx_freq": "145.31000",
    "tx_freq": "144.71000",
    "rx_tone": "Off",
    "tx_tone": "94.8",
    "power": 255,
    "bandwidth": "Wide",
    "modulation": "FM",
    "reverse": false,
    "busy_lock": false,
    "groups": [1, 0, 0, 0],
    "ptt_id": 0,
    "position": 1
  }
]
```

Frequencies are strings in MHz form because NicTUI preserves display precision
through import/export.

Source:
[Channel model](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/types.rs#L33-L61).

## Channel CSV

NicTUI accepts `.csv` and `.json` for channel import/export. CSV header matching
is case-insensitive. Supported CSV aliases include:

| Model field | Accepted CSV headers |
| --- | --- |
| channel number | `Channel_Num`, `channel_num` |
| name | `Name` |
| RX frequency | `RX`, `RX_Freq`, `rx_freq` |
| TX frequency | `TX`, `TX_Freq`, `tx_freq` |
| RX tone | `RX_Tone` |
| TX tone | `TX_Tone` |
| power | `TX_Power` |
| groups | `Slot1`, `Slot2`, `Slot3`, `Slot4` |
| bandwidth | `Bandwidth` |
| modulation | `Modulation` |
| busy lock | `BusyLock` |
| reverse | `Reversed` |
| PTT ID | `PTTID` |
| active flag | `Active` |

Group slots accept letters `A` through `Z` or a numeric value. The radio record
stores only four-bit group values in channel records, so app authors should
validate values before writing.

Source:
[channel CSV loader](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/channel_file.rs#L85-L178).

## JSON Payloads For Other Tables

The following commands use JSON arrays or objects matching their Rust models:

| Data | Model |
| --- | --- |
| settings | `SettingsBlock` |
| scan presets | `ScanPreset[]` |
| band plans | `BandPlan[]` |
| DTMF presets | `DTMFPreset[]` |
| group labels | `String[]` |

Relevant model definitions:
[SettingsBlock and table structs](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/types.rs#L64-L203).

## Validation Rules

NicTUI validates these conditions before targeted writes:

- channel numbers are unique
- channel numbers are in range `1..=198`
- channel payload has at most 198 records
- scan preset indices are unique and less than 8
- band plan indices are unique and less than 20
- DTMF preset indices are unique and less than 20

Source:
[payload validation](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/device.rs#L1541-L1585).
