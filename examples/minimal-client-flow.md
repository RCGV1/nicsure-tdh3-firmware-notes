# Minimal Client Flow

This is not complete source code. It is a protocol-level outline for app
builders.

## USB Serial

```text
open serial at 38400
set read timeout around 500 ms
clear input and output buffers

write 01
read 1 byte
require 01

read settings blocks:
    for block in 200..204:
        write 30 <block>
        read 34 bytes
        require first byte 30
        verify additive checksum over 32 data bytes

infer settings endianness
parse magic
require 0xD82F for NicSure-specific writes
```

## BLE

```text
scan service 0000ff00-0000-1000-8000-00805f9b34fb
connect selected peripheral
discover services
find notify/read characteristic 0000ff01-0000-1000-8000-00805f9b34fb
find write characteristic 0000ff02-0000-1000-8000-00805f9b34fb
subscribe notifications
use notifications as read buffer
chunk writes to 20 bytes
run the same 01 handshake and block protocol
```

## Safe Write

```text
read full backup first
parse current data
apply edit in memory
pack affected block
write 31 <block> <32 bytes> <checksum>
read ack
require 31
read block again
compare bytes
```
