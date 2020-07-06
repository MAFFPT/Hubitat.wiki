# Using Nuki Smart Lock 2.0 Integration

Although I have tried my best to make the app & drivers operation clear at theirs' interfaces, some notes are necessary. Here we go.

## Nuki Smart Lock 2.0 Integration app

### Options

- **Enable app and drivers debug logging**

   This option, when set, instructs this app and all drivers in use (devices) to generate debug information, written in the system log.

   Note that the volume of debug information is *huge* - a testimony of my struggle in developing this integration package, my first ever at the HE environment. It was a truly painful chore that, without the help of Hubitat community would not be possible to accomplish.

## Nuki Smart Lock 2.0 driver

### Options

- **Unlock & unlatch the door when the UNLOCK command is received**

   This option, when set, instructs the driver to perform an UNLATCH operation when an UNLOCK command is received.

   Thank you [@alexdelprete](https://community.hubitat.com/u/alexdelprete/summary) user of [Hubitat community](https://community.hubitat.com) for this suggestion. Grazie mille!

- **Ignores LOCK command when the door is open/ajar**

   This option, when set, instructs the driver to ignore the **LOCK** command when the door is open or ajar.

   Again, my thank you [@alexdelprete](https://community.hubitat.com/u/alexdelprete/summary) user of [Hubitat community](https://community.hubitat.com) for this suggestion. Grazie mille ancora!

   **NOTES:**
   - The correct operation of this option depends on how well the door open sensor is configured. It is recommended that you periodically check if the door open/close status is properly recognised.
   - To make it possible to a RM rule to detect when the LOCK command has been ignored, a custom attribute (***commandRejectionReason***) was created and will contain the value ***doorOpened*** when it happens. Also, a log entry (type 'info') will be generated.
   - If the door sensor is not installed and/or is not detected, this option will be ineffective and a log entry (type 'info') will be generated to record it.

