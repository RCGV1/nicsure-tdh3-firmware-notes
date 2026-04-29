# Safety And Compliance

Radio programming software can change transmit behavior. Firmware flashing can
also leave a device unusable. Treat these notes as engineering documentation, not
as permission to transmit or modify hardware.

## User Responsibility

Users are responsible for:

- radio licensing
- legal frequency use
- transmit power limits
- band plans and local rules
- emergency-service and public-safety restrictions
- safe firmware recovery procedures

## App Safety Checklist

Before writes:

- identify the radio
- verify firmware support
- save a backup
- validate the edit
- explain what will change

During writes:

- write the minimum block range
- show progress
- handle disconnects explicitly
- do not let two tools own the same port

After writes:

- re-read the changed data
- verify bytes or parsed fields
- tell the user if reboot is needed

## Firmware Flashing

Firmware flashing should be a separate, explicit workflow. A good app should:

- require the user to choose a firmware file
- validate the image before opening the radio
- tell the user how to enter bootloader/recovery mode
- avoid mixing firmware flashing with routine settings edits
- never flash as an automatic side effect of another operation
- tell the user to power-cycle the radio after a completed flash

## Disclaimers

This repository is not affiliated with, sponsored by, or endorsed by TIDRADIO or
NicSure unless separately stated by those parties.

These notes are provided without warranty. They may be incomplete or wrong for
some firmware builds.
