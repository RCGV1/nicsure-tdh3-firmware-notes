# BLE Transport

NicSure firmware can advertise a BLE programming transport. NicTUI talks to this
transport natively; no Python bridge is required.

## UUIDs

| Purpose | UUID |
| --- | --- |
| Service | `0000ff00-0000-1000-8000-00805f9b34fb` |
| Notify/read characteristic | `0000ff01-0000-1000-8000-00805f9b34fb` |
| Write characteristic | `0000ff02-0000-1000-8000-00805f9b34fb` |

Source:
[BLE constants](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/ble.rs#L24-L31).

## Scan Behavior

NicTUI scans with a filter for the TD-H3 BLE service UUID. Results include:

- device identifier
- advertised name, when present
- RSSI, when present

Devices are kept when they advertise the expected service or when their
normalized local name contains `tdh3`. Results are sorted by stronger RSSI and
deduplicated by device ID.

Sources:
[scan implementation](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/ble.rs#L393-L442).

## Target Selection

An app can support the same target forms as NicTUI:

- explicit BLE device ID
- advertised device name
- `ble://<device-id>` URI

Name matching should be treated as convenience only. If multiple radios match a
name, require the user to select an explicit device ID.

Sources:
[target parsing and resolution](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/ble.rs#L285-L365).

## Connect Behavior

NicTUI connect flow:

1. Start a service-filtered scan.
2. Wait for the requested peripheral ID.
3. Connect if not already connected.
4. Discover services.
5. Require FF01 notify/read characteristic.
6. Require FF02 write characteristic.
7. Subscribe to FF01 notifications.
8. Forward only notifications from FF01.

Sources:
[connect flow](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/ble.rs#L578-L681).

## Reads And Writes

BLE notifications are exposed to higher layers as a byte stream.

Writes are split into 20-byte GATT chunks before transmission. NicTUI uses
`WriteType::WithoutResponse` when the characteristic supports it, otherwise
`WriteType::WithResponse`.

Sources:
[write_all](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/ble.rs#L162-L183),
[write type selection](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/ble.rs#L658-L667),
[chunking tests](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/ble.rs#L997-L1018).

## macOS Permission Caveat

On macOS, CoreBluetooth permission is attributed to the process that opens
Bluetooth. If an app is launched through a wrapper, permission prompts may be
attributed to the wrapper instead of the app. NicTUI release docs recommend the
signed app bundle for first-run Bluetooth permission attribution.

Source:
[macOS BLE error guidance](https://github.com/RCGV1/NicTUI/blob/7ec01e961a92310d427bbe7b7883e78a4dfe0b40/src/ble.rs#L489-L557).

## What BLE Does Not Prove

Successful BLE scan/connect proves only that the host can open the BLE
programming transport. It does not prove:

- remote control works
- live/PVOJH block access works
- the radio Bluetooth setting was changed by the host
- the firmware is NicSure

Your app should still run the normal protocol probe and firmware detection
before write operations.
