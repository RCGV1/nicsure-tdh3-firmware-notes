# Remote Lab Flow

Remote support should be treated as a lab feature unless your app observes
decoded control evidence.

```text
open transport
send 01 ten times
send 4B
send 4A
require 4A echo

loop:
    parse packets
    ignore 00
    decode known opcodes
    preserve unknown payloads
    suppress repeated idle telemetry

when testing a key:
    send mapped programmer byte
    send FF release
    capture reaction window
    confirm control only if decoded state delta changes

on exit:
    send 4B
```

Known useful telemetry:

- `0x70 00 00` as idle small status candidate.
- Display text such as `6.5V` as battery/voltage telemetry.

Known warning:

- Telemetry after a key attempt is activity, not proof of control.
