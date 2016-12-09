### Intro
Note that the Raspberry Pi image is a test release, do not contact our service department or sales managers with question about it. For any questions or issues, contact us on the venus dev mailing list.

### Supported platforms
The Raspberry Pi 2 is supported. The Pi 3 is also supported, but bluetooth is turned off and WiFi doesn't work (yet).

### Getting started:
1. Download the latest image from the [[rpi changelog]] (TODO: changelog doesn't exist yet, get the latest image [here](http://45.55.253.39/venus/images/raspberrypi2/))
2. Unzip it
3. Get an sdcard, put it in your computer
4. Burn the image file (.rpi-sdimg) on an sdcard. On windows, use win32diskimager.
5. Insert the sdcard in the raspberry pi.
6. Connect to your local router, using an ethernet cable.
7. Power it on.
8. find the ip address. On a windows pc, go to Network. That will list the Raspberry Pi in the Other devices section. Right click to find the ip address.
9. Open a browser, and navigate to the ip address, for example http://192.168.52.3. If all went well, you will see the Remote Console page loading, and will be able to browse the menus.

### Serial console

A serial console is provided on GPIO pins 6, 8 and 10. The pin out is available [here](http://www.raspberrypi-spy.co.uk/2012/06/simple-guide-to-the-rpi-gpio-header-and-pins). Remember that the serial port is 3.3V TTL and is not 5V tolerant.

You can use the Victron VE-Direct USB cable for this. Note that the VEDirect USB cable is galvanically isolated and must be powered from both ends. A 3.3V supply is available on pin 1 of the Raspberry Pi.

DO NOT USE THE 5V SUPPLY!

### Possible annoyances 

 * The u-boot console is not available on the serial console on the Raspberry Pi 3.
 * On Pi-3 Bluetooth is disabled an the onboard WiFi doesn't work.

### Generic:
* The software provided by this image is the same as what runs on the Color Control GX, see [CCGX User manual](https://www.victronenergy.com/live/ccgx:start)
* [Victron Live open source page - CCGX & Venus](https://www.victronenergy.com/live/open_source:start#color_control_gx_venus)
* For any questions or issues, contact us on the [venus dev mailing list](https://groups.google.com/forum/#!forum/victron-dev-venus). Note that the Raspberry Pi image is a test release, do not contact our service department or sales managers with question about it.
* Updating the software via the automatic update mechanism does not work yet.

### Enabling ssh (developer feature)
To get access to the raspberry pi via ssh, enable the Remote support function. Find it under Settings -> General. The current test versions don't have a root password yet, just login with username root. To set a root password, follow instructions [here](https://www.victronenergy.com/live/ccgx:root_access).

Alternatively you can also log in via the serial port console and set it there with the `passwd` command.

### Connect via WiFi
See Settings -> Wifi. Note that not all wifi usb sticks are supported. See [CCGX Manual internet section](https://www.victronenergy.com/live/ccgx:start#internet_connectivity) for the two that we do support.

If you need to enable WiFi but you lack an ethernet connection and cannot access the gui, you can use `connmanctl` to enable it. Follow [these instructions](https://wiki.archlinux.org/index.php/Connman#Wi-Fi).

### Connecting products
#### Connecting to a VE.Bus product (Multi, Quattro, etc)

Since there is no onboard MK2 on the Pi, nor is there an expansion board available, an MK2-USB needs to be used. This will require work on the commandline. First stop serial-starter to prevent it trying to use other protocols against it, then insert the MK2-USB and lookup what tty port it is. Start the mk2-dbus driver with the right commandline parameters. See the `running` section in the [[mk2-dbus readme]]. 

#### Connecting to a VE.Direct product (BMV, VE.Direct Solar Charger, etc)

Tested with a single MPPT via USB. Works.

#### Connect to a VE.Can product

Not tested at all, does not work out of the box. Should work in theory if you add a usb-can interface, or an SPI can interface. Note that SPI-CAN interfaces might be too slow and is probably not a good idea.

#### Connect to a product via Ethernet (Energy meter, Fronius Inverter, etc)

Untested, but should work.