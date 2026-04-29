# Serial Protocol

This page describes the normal USB serial programming path used by NicTUI.

## Transport

| Item | Value |
| --- | --- |
| Default serial baud | `38400` |
| Firmware flashing baud | `115200` |
| EEPROM size | `0x2000` bytes, 8 KiB |
| Block size | `32` bytes |
| Total blocks | `256` |

Sources:
[types.rs constants](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/types.rs#L3-L7).

## Basic Packet IDs

| Byte | Meaning in NicTUI |
| --- | --- |
| `0x01` | Ping/handshake byte |
| `0x30` | Read EEPROM block |
| `0x31` | Write EEPROM block |
| `0x45` | Disable radio / live-mode end byte in PVOJH flow |
| `0x46` | Enable radio |
| `0x49` | Reboot |
| `0x4A` | Remote on |
| `0x4B` | Remote off |

Sources:
[packet constants](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/types.rs#L16-L23).

## Handshake

The normal handshake sends `0x01` and expects a one-byte `0x01` echo. NicTUI
tries this up to three times with a short delay between attempts.

Source:
[handshake implementation](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L430-L444).

Pseudo-code:

```text
for attempt in 1..=3:
    write [0x01]
    response = read 1 byte, timeout 500 ms
    if response == [0x01]:
        handshake ok
    sleep 200 ms
handshake failed
```

## Read Block

Normal block reads:

1. Clear input.
2. Send `[0x30, block_number]`.
3. Expect `1 + 32 + 1` response bytes.
4. Require first byte `0x30`.
5. Treat bytes `1..33` as block data.
6. Require byte `33` to equal the additive checksum of the 32 data bytes.
7. Retry on failure.

Source:
[read_block](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L619-L665).

Response shape:

```text
30 <32 data bytes> <sum(data) mod 256>
```

## Write Block

Normal block writes:

1. Require exactly 32 data bytes.
2. Send `[0x31, block_number] + data + checksum`.
3. Expect one-byte acknowledgement `0x31`.
4. Retry on unexpected acknowledgement or timeout.

Source:
[write_block](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L763-L790).

Packet shape:

```text
31 <block_number> <32 data bytes> <sum(data) mod 256>
```

## Firmware Detection

NicTUI classifies firmware by reading the settings block and parsing the settings
magic. If the parsed settings magic equals `0xD82F`, it classifies the radio as
NicSure. Otherwise, it treats the radio as stock/original or unsupported.

Sources:
[settings magic](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L13),
[classification](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/device.rs#L1428-L1461).

## Endianness

NicTUI uses separate endianness detection for different areas:

- General detection reads block 240 and treats leading `0x57` as little-endian;
  otherwise it uses big-endian.
- Channel endianness is inferred from plausible RX frequency values in blocks
  2 through 9.
- Settings endianness checks whether `0xD82F` appears as big-endian first, then
  little-endian, and defaults to big-endian.

Sources:
[detect_endianness](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L491-L520),
[infer_settings_endianness](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L522-L538).

## Live/PVOJH Mode

NicTUI implements an experimental live block path with opener:

```text
50 56 4F 4A 48 5C 14
```

Expected start sequence:

```text
host: 50 56 4F 4A 48 5C 14
radio: 06
host: 02
radio: <8-byte id>
host: 06
radio: 06
```

Live block read command:

```text
52 <addr_hi> <addr_lo> 20
```

Expected live read response:

```text
57 <addr_hi> <addr_lo> 20 <32 data bytes> <sum(data) mod 256>
```

Live block write command:

```text
57 <addr_hi> <addr_lo> 20 <32 data bytes> <sum(data) mod 256>
```

Important limitation: some NicSure builds route the PVOJH opener into the
remote parser because the opener contains `0x4A`. If that happens, live block
access through this public opener should be treated as unavailable on that
firmware.

Sources:
[PVOJH constants](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L20-L26),
[live_mode_begin](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L667-L713),
[live_read_block](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L735-L742),
[live_write_block](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/protocol/radio.rs#L744-L760).

## Safety Rules For Implementers

- Never write before taking a full backup.
- Never write a block with the wrong size.
- Verify additive checksums on reads.
- Re-read after writes.
- Treat `stock/original` firmware as unsupported for NicSure-specific live and
  remote workflows.
- Do not assume live/PVOJH mode is available just because normal block access
  works.
