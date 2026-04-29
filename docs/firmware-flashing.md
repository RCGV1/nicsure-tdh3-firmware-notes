# Firmware Flashing

NicTUI includes a raw firmware flashing path for `.bin` images. Flashing is
separate from EEPROM/codeplug programming and uses the radio bootloader, not the
normal `0x30`/`0x31` block protocol.

This page documents the transaction implemented by NicTUI so other tools can
recognize the flow. It is not a recommendation to flash unverified images.

## Transport

| Item | Value |
| --- | --- |
| Baud rate | `115200` |
| Data packet size | 36 bytes |
| Firmware payload per packet | 32 bytes |
| Maximum rounded payload | `0xF800` bytes |
| Timeout waiting for bootloader | 60 seconds |

NicTUI rounds the input image length up to the next 32-byte boundary before
checking the `0xF800` limit.

Sources:
[flash_firmware](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/device.rs#L928-L1048),
[firmware image validation](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/cli.rs#L4313-L4335).

## Bootloader Detection

NicTUI waits for `0xA5` bytes from the bootloader. After seeing three `0xA5`
bytes, it sends this 36-byte initialization sequence:

```text
A0 EE 74 71 07 74
55 55 55 55 55 55 55 55 55 55
55 55 55 55 55 55 55 55 55 55
55 55 55 55 55 55 55 55 55 55
```

After bootloader detection, later `0xA5` bytes allow transfer to begin.

## Data Packet Layout

Each transfer packet is 36 bytes:

| Offset | Size | Field |
| --- | --- | --- |
| `0x00` | 1 | packet type |
| `0x01` | 2 | block index, big-endian |
| `0x03` | 1 | checksum |
| `0x04` | 32 | firmware data, zero-padded at end |

Packet type:

| Value | Meaning |
| --- | --- |
| `0xA1` | normal firmware block |
| `0xA2` | final firmware block |

The checksum is the additive wrapping sum of bytes `0x04..0x23`.

## Flow Summary

```text
open serial at 115200
wait up to 60 seconds for bootloader 0xA5 bytes
after three 0xA5 bytes, send init sequence
on subsequent bootloader readiness, send 36-byte data packets
retry sending a block if no progress occurs after roughly 500 ms
send final block with packet type 0xA2
power-cycle radio after completion
```

## Safety Notes

- Validate image size before opening the serial port.
- Do not publish or redistribute firmware images through this documentation
  repository.
- Keep flashing UI separate from codeplug editing UI.
- Tell users that a power cycle is required after a completed flash.
