### Intro
Note that the Raspberry Pi image is a community effort: do not contact our service department or sales managers with questions about it. For any questions or issues, contact us on the venus-dev mailing list.

More background about the project [here](https://www.victronenergy.com/blog/2017/09/06/raspberry-pi-running-victrons-venus-firmware/).

### Supported platforms
The Raspberry Pi 2 is supported. The Pi 3 is also supported and the on-board WiFi is supported, but bluetooth is disabled by default.

### Getting started:
1. Download the latest image from [here](https://updates.victronenergy.com/feeds/venus/release/images/raspberrypi2/)
2. Unzip it.
3. Get an sdcard, put it in your computer.
4. Burn the image file (.rpi-sdimg) on an sdcard. On windows, use win32diskimager or Etcher.
5. Insert the sdcard in the raspberry pi.
6. Connect to your local router, using an ethernet cable.
7. Power it on.
8. Find the ip address. On a windows pc, go to Network. That will list the Raspberry Pi in the Other devices section. Right click to find the ip address.
9. Open a browser, and navigate to the ip address, for example http://192.168.52.3. If all went well, you will see the Remote Console page loading, and will be able to browse the menus.

### Root console

For debugging purposes, a root console is available if you plug in a keyboard and a monitor. You can also obtain the ip address here, by typing:

    ip addr ls dev eth0

### Serial console

A serial console with a root prompt is also provided on [GPIO pins 6, 8 and 10](https://raw.githubusercontent.com/wiki/victronenergy/venus/images/rpi-serial-console-closeup.jpg). The pin out is available [here](http://www.raspberrypi-spy.co.uk/2012/06/simple-guide-to-the-rpi-gpio-header-and-pins). Remember that the serial port is 3.3V TTL and is not 5V tolerant.

You can use the [Victron VE-Direct USB cable](https://raw.githubusercontent.com/wiki/victronenergy/venus/images/rpi-vedirect-serial-console.jpg) for this. Note that the VEDirect USB cable is galvanically isolated and must be powered from both ends. A 3.3V supply is available on pin 1 of the Raspberry Pi.

DO NOT USE THE 5V SUPPLY!

### Possible annoyances 

 * On the Pi-3 Bluetooth is disabled.

### Generic:
* The software provided by this image is the same as what runs on the Color Control GX, see [CCGX User manual](https://www.victronenergy.com/live/ccgx:start)
* [Victron Live open source page - CCGX & Venus](https://www.victronenergy.com/live/open_source:start#color_control_gx_venus)
* For any questions or issues, contact us on the [venus dev mailing list](https://groups.google.com/forum/#!forum/victron-dev-venus). Note that the Raspberry Pi image is a test release, do not contact our service department or sales managers with question about it.

### Enabling ssh (developer feature)
To get access to the raspberry pi via ssh, enable the Remote support function. Find it under Settings -> General. The current test versions don't have a root password set, root login is effectively disabled for security reasons. To set a root password, follow instructions [here](https://www.victronenergy.com/live/ccgx:root_access).

### Rooting the image without a network connection
If you don't have a wired network connection available, you will not be able to access the console and set a root password. You can however still set the password manually using the debug console.

1. Attach either a serial connection to the relevant GPIO pins as explained above, or attach a monitor and a keyboard to gain access to the debug console.

2. Now set the password using the `passwd` command:

    passwd

### Connect via WiFi
See Settings -> Wifi. Note that not all wifi usb sticks are supported. See [CCGX Manual internet section](https://www.victronenergy.com/live/ccgx:start#internet_connectivity) for the two that we do support.

If you need to enable WiFi but you lack an ethernet connection and cannot access the gui, you can use `connmanctl` to enable it. Follow [these instructions](https://wiki.archlinux.org/index.php/Connman#Wi-Fi).

### Connecting products
#### Connecting to a VE.Bus product (Multi, Quattro, etc)

Since there is no onboard MK3 on the Pi, nor is there an expansion board available, an MK3-USB needs to be used. Plugging in the MK3 should work out of the box, no additional configuration is required.

The mk2-usb is not supported. A firmware update is required for the mk2, and the mk2-usb lacks some required features to successfully complete a firmware update.

#### Connecting to a VE.Direct product (BMV, VE.Direct Solar Charger, etc)

Tested with a single MPPT via USB. Works.

#### Connect to a VE.Can product

Not tested at all, does not work out of the box. Should work in theory if you add a usb-can interface, or an SPI can interface. The [Canberry](http://www.industrialberry.com/canberrydual-v2-1/) as well as certain USB devices are [reported to work](https://groups.google.com/forum/#!msg/victron-dev-venus/YvvZ1HC9lAI/cCYu_MZTEAAJ), though there is no guarantee that it will keep up with a very busy CAN-bus. The image includes kernel drivers for the MCP2515 chip used by the Canberry, as well as a device tree overlay to configure it.

#### Connect to a product via Ethernet (Energy meter, Fronius Inverter, etc)

Untested, but should work.