# Troubleshooting

## Handshake Fails

Likely causes:

- wrong serial port
- port already open in another app
- radio not in programming mode
- BLE connected to wrong peripheral
- stock/original firmware or unsupported image

Recommended response:

1. Close other serial/BLE tools.
2. Re-scan ports or BLE devices.
3. Run a read-only probe.
4. Do not write until the firmware classification is clear.

## BLE Scan Finds Nothing

Check:

- radio Bluetooth setting is enabled
- radio is awake and advertising
- OS Bluetooth is enabled
- macOS permission prompt was granted to the actual app process
- target is not already connected to another central

On macOS, prefer launching a signed app bundle directly for first-run Bluetooth
permission attribution.

## BLE Connect Works But Protocol Fails

BLE connect only proves transport access. After BLE connect, the app still needs
the normal `0x01` protocol handshake and firmware probe.

## Live/PVOJH Fails With `0x4A`

The PVOJH opener contains `0x4A`. Some NicSure builds appear to route the opener
into remote-mode parsing. Treat this as live-mode unavailable for that firmware
and fall back to normal block reads/writes.

## Remote Shows Voltage But Keys Do Nothing

Voltage telemetry is not proof of remote control. Treat remote as telemetry-only
until a key command produces a decoded state delta.

## Write Succeeds But Radio Looks Wrong

Do not continue writing. Re-read the affected blocks and compare with the packed
bytes your app intended to write. Restore from backup if needed.

## Firmware Flash Does Not Start

Likely causes:

- radio is not in bootloader mode
- wrong serial port selected
- another tool has the serial port open
- firmware image exceeds the supported size after 32-byte rounding

The normal programming handshake is not used for flashing. Flashing waits for
bootloader `0xA5` bytes at 115200 baud.
