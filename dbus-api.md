### Spec for main & paths interface:

This is documented on Victron Live:
https://www.victronenergy.com/live/open_source:ccgx:d-bus

And needs to be moved here.


### The VregLink Interface

Purpose of this D-Bus Interface  is to make settings on devices (BMVs, Solar Chargers, and-so-forth) available via Venus; in a transparent way: get and set VREGs, ie.

For a definition of the VREGs available per device, see whitepapers on our website.

Implementation in progress, it’s first being added to the vedirect-interface driver; later to the canbus driver and possibly also the vebus-interface driver to allow changing VE.Bus device settings remotely from within VictronConnect.

Also it’s implemented in [mqtt-rpc](https://github.com/victronenergy/mqtt-rpc/blob/master/README.md#vreg-device-list), which exposes the VregLink interface on MQTT.

At the same time, VictronConnect is being modified to use these features, for remotely changing settings. See [this VictronConnect issue](https://github.com/victronenergy/victronconnect/issues/3), and the [mqtt-rpc-client-qt repo](https://github.com/victronenergy/mqtt-rpc-client-qt).

Some notes:
- Will mqtt-rpc actively keep informing whoever is on the other side (VictronConnect) that a device as found or a device is gone? Probably not.
- How to handle VREGs that have multiple responses: don't support those (?)
- Can D-Bus, (and its implementations!) handle a delayed response, which can also be out of sync? Ie we need to check (for example) the python-dbus implementation to see if it can handle D-Bus method calls that don't instantaneously reply with a result.

#### Scanning:

Iterate over all dbus service and list all devices under /Devices for each of them. Returns a list:

```
com.victronenergy.vecan.can1     /Devices/x/ProductId
                                 /Devices/x/FirmwareVersion
                                 /Devices/x/Instance
                                 ..
                                 /Devices/y/ProductId
                                 etc.
                                 
com.victronenergy.battery.ttyO1  /Devices/0/ProductId
                                 /Devices/0/FirmwareVersion
                                 /Devices/0/Instance
                                 /Devices/0/VregLink
                                         
When requested over MQTT, the JSON result will be:
[
  {
     "id": "com.victronenergy.vecan.can1/Devices/x",     <- for VictronConnect this is
                                                            one string. No parsing!
     "data": {"/ProductId": xxx, "/FirmwareVersion": xxx, ... }
  }
]
```

#### Setting and getting
```
Send a VREG:
dbus -y com.victronenergy.vecan.can1 /Devices/x/VregLink SetVreg [VREG] [DATA]

Request a VREG:
dbus -y com.victronenergy.vecan.can1 /Devices/x/VregLink GetVreg [VREG] [DATA]

VREG: UInt16
DATA: Byte array

When requested over MQTT, the JSON format wil be:
[
   {
      id: "com.victronenergy.vecan.can1/Devices/x"
      vregs: [{
                  vregid: [vregid],
                  action: [get/set],
                  data: [byte array]
              }, ... ]
   },
   {
       next device
   }
]

Replies per VREG:
[
   {
      id: "com.victronenergy.vecan.can1/Devices/x"
      vregs: [{
                  "result": [error code, 0 = OK],
                  "vreg": [vregid]
                  "data": [byte array]
              }, ... ]
    },
    {
        next device
    }
]

If there is a problem half way, return the result of executed commands.

Error codes:
0 = OK
...    <- existing VE.Interface list and/or VE.Can, includes:
          x = Device is gone, can't talk to it.
0x8000
...    <- device specific list of error codes
0xFFFF
```