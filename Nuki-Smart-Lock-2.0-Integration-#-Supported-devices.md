## Supported devices

So far, the following Nuki products are supported by the app/drivers:

* Nuki Bridge (firmware version ??? and above)
* Nuki Opener (firmware version ??? and above)
* Nuki Smart Lock 2.0 (firmware version ??? and above)

**NOTES**

No plan to support Google devices: after a lot of frustating contacts with Google regarding support for various device configurations issues I simply gave up.

However, if the community express a desire to see these app/drivers working with Google devices, please let me know. I still have a Google mini and a Google Home display, so I can give a try ... hoping not to need Google´s support, I should say.

## Nuki setup

### Requisites

The integration of the Nuki Smart Lock into your Hubitat Elevation requires that you have previously installed and configured at least the following Nuki's products:

- Nuki Smart Lock 2.0
- Nuki Bridge

The Nuki bridge is the component of Nuki's solution that will talk to Hubitat Elevation (HE) hub. So, if you do not have one yet and still wants to control your Nuki Smart Lock with your HE hub, please purchase one.

### Configuration

Follow the Nuki's instructions on how to properly install and configure all your Nuki products. 

These instructions can be found here:

- [Nuki Brige setup](https://nuki.io/en/support/bridge/)
- [Nuki Smart Lock 2.0 setup](https://nuki.io/en/support/smart-lock/#sl-features)
- [Nuki Opener setup](https://nuki.io/en/support/opener/#op-mounting-configuration)
- [Nuki Keypad setup](https://nuki.io/en/support/keypad/#keypad-mounting)
- [Nuki Fob](https://nuki.io/en/support/fob/#fob-setup)

### Enabling bridge control over your LAN

In order to connect your Nuki Lock to your HE hub, it is necessary to configure your Nuki bridge following these [instructions](https://nuki.io/en/support/bridge/bridge-setup/initial-bridge-setup/).

Please note that:

- Using fixed IP addresses

  The app & drivers does not support dynamic IP addresses. So, you must dedicate a fixed IP address for your Nuki bridge either at your Nuki Bridge or at your Wi-Fi router.
  
- Enabling Nuki Bridge "developer mode" (API)

  Your Nuki Bridge must have the API (developer mode) enabled, otherwise it will not be possible to integrate it to your HE hub.

###
Next: [App & drivers installation](https://github.com/MAFFPT/Hubitat/wiki/Nuki-Smart-Lock-2.0-Integration-%23-App-&-drivers-installation)