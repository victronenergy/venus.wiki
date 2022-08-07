### Intro & where to get help
This page explains how to install the Victron Energy Venus OS onto a RaspberryPi.

Note that the Raspberry Pi image is a community effort: do not contact our service department or sales managers with questions about it. Also don't make any issues on github. Instead, for any questions or issues, use the [Modifications section on Community](https://community.victronenergy.com/spaces/31/mods.html).

More background on how this project initially started is [here](https://www.victronenergy.com/blog/2017/09/06/raspberry-pi-running-victrons-venus-firmware/).

And for an easy read about all this, make sure to check the [Victron's Venus OS on a RaspberryPi post](https://panbo.com/victrons-venus-os-on-a-raspberry-pi-install-and-configuration/) on the Panbo, the marine electronics blog.

### Supported platforms

* Raspberry Pi Zero: not supported
* Raspberry Pi Zero W & WH: not supported
* Raspberry Pi Zero 2W: Venus OS v2.90~12 or later. Currently (2022-06-13) only available in beta; which means you should use a different download location than linked below! See Venus OS beta test page (Google) for pointers.
* Raspberry Pi 1 A+: not supported
* Raspberry Pi 1 B: not supported
* Raspberry Pi 2: supported
* Raspberry Pi 3 B: supported, including on-board WiFi, and Bluetooth (use v2.70 or newer for bluetooth)
* Raspberry Pi 3 B+: supported. Same notes as the Rpi3 B.
* Raspberry Pi 4 - board rev 1.2 and 1.3: Venus OS version v2.70 or newer.
* Raspberry Pi 4 - board rev 1.4 and 1.5: Venus OS v2.90~12 or later. Currently (2022-06-13) only available in beta; which means you should use a different download location than linked below! See Venus OS beta test page (Google) for pointers.

### Image Support
raspberrypi2 image supports:
* Raspberry Pi 2.
* Raspberry Pi 3 B.
* Raspberry Pi 3 B+.
* Raspberry Pi Zero 2W.

raspberrypi4 image supports:
 * Raspberry Pi 4.

### Getting started:
1. Download the latest image, a .wic.gz file from [here](https://updates.victronenergy.com/feeds/venus/release/images/raspberrypi2/), and for the raspberrypi4, go up one folder and select the raspberrypi4 subfolder.
2. Unzip it.
3. Get an sdcard, put it in your computer.
4. Burn the image file (.wic.gz) on an sdcard. On windows, use win32diskimager or balenaEtcher.
5. Insert the sdcard in the raspberry pi.
6. Connect to your local router, using an ethernet cable.
7. Power it on.
8. In case you have a display connected to the HDMI output port, you'll see the Root console: a terminal prompt where you're logged in as root; see below in case you want to see the GUI on the hdmi output.
9. (optional) setup Wifi: using the VictronConnect App, you're able to join the rpi into a WiFi network
10. Access the UI, aka Remote Console, which requires first to find the IP address.
  - Use VictronConnect App; it will scan you network, and, assuming your phone is in the same lan/wifi network as the Pi, it will find your device.
  - Use VictronConnect App; scan via Bluetooth; to see IP settings for both LAN and WiFi.
  - Type http://venus.local/ in your browser.
  - In case you do have a display and see the terminal prompt, type ifconfig to see its ip configuration.
11. Open a browser, and navigate to the ip address, for example http://192.168.52.3. If all went well, you will see the Remote Console page loading, and will be able to browse the menus.
12. The VRM Portal id is derived from the Ethernet LAN MAC address, stripped from its colons and in lower case. When in doubt, login to Remote Console, then Settings -> VRM Portal. The ID is shown in that menu.

To later update the now installed Venus OS, see last chapter of this document.

### Root console on HDMI

For debugging purposes, a root console is available if you plug in a keyboard and a monitor. You can also obtain the ip address here, by typing:

    ip addr ls dev eth0

To make the gui visible on the hdmi output port, remove the /etc/venus/headless file. Warning, you'll have to do that again after every firmware update - unless you make some script that does it for you. [See here](https://www.victronenergy.com/live/ccgx:root_access).

When keeping the hdmi in Console mode, you might want to get rid of the logo, how to do that is explained here: https://community.victronenergy.com/questions/67072/raspberry-pi-console-banner-how-to-remove.html

### Serial console

A serial console with a root prompt is also provided on [GPIO pins 6, 8 and 10](https://raw.githubusercontent.com/wiki/victronenergy/venus/images/rpi-serial-console-closeup.jpg). The pin out is available [here](http://www.raspberrypi-spy.co.uk/2012/06/simple-guide-to-the-rpi-gpio-header-and-pins). Remember that the serial port is 3.3V TTL and is not 5V tolerant.

You can use the [Victron VE-Direct USB cable](https://raw.githubusercontent.com/wiki/victronenergy/venus/images/rpi-vedirect-serial-console.jpg) for this. Note that the VEDirect USB cable is galvanically isolated and must be powered from both ends. A 3.3V supply is available on pin 1 of the Raspberry Pi.

DO NOT USE THE 5V SUPPLY TO POWER THE VE.DIRECT CABLE!

Alternative to our VE.Direct cable are the adafruit and other common cables.

### Possible annoyances 

  * The library of prebuilt optional to install packages is smaller than what Raspbian offers. To see the packages that are available, see the information about opkg in one of the two Venus OS Commandline manuals. Or simply google on opkg. And, opkg is the package manager. There is no apt-get. More info [here](https://community.victronenergy.com/questions/80598/venusos-other-package-managers-other-than-opkg-pos.html).

### Generic:
* The software provided by this image is the same as what runs on the Color Control GX, see [CCGX User manual](https://www.victronenergy.com/live/ccgx:start)
* [Victron Live open source page - CCGX & Venus](https://www.victronenergy.com/live/open_source:start#color_control_gx_venus)
* For any questions or issues, use the [Modifications section on Community](https://community.victronenergy.com/spaces/31/mods.html). Note that the Raspberry Pi image is not support like our commercial products, do not contact our service department or sales managers with question about it.

### Enabling ssh (developer feature)
Follow instructions [here](https://www.victronenergy.com/live/ccgx:root_access).

### Rooting the image without a network connection
If you don't have a wired network connection available, you will not be able to access the console and set a root password. You can however still set the password manually using the debug console.

1. Attach either a serial connection to the relevant GPIO pins as explained above, or attach a monitor and a keyboard to gain access to the debug console.

2. Now set the password using the `passwd` command:

    passwd

### Connecting to ssh remotely

There are many ways to do that, and one is written up here:

https://community.victronenergy.com/questions/81273/remote-access-to-venusos-zerotier-one-installation.html


### Connect via WiFi
See Settings -> Wifi. Note that not all wifi usb sticks are supported. See [CCGX Manual internet section](https://www.victronenergy.com/live/ccgx:start#internet_connectivity) for the two that we do support.

If you need to enable WiFi but you lack an ethernet connection and cannot access the gui, you can use `connmanctl` to enable it. Follow [these instructions](https://wiki.archlinux.org/index.php/Connman#Wi-Fi).

### Connecting products
Connecting products works similar as Venus devices, besides:

#### Connection to a VE.Direct product

Use our VE.Direct to USB cable for that. We strongly recommend to not make cables yourself. The low cost USB-Serial devices out there in the market prove to cause all sorts of issues; and also the original ones have isolation: really necessary.

There are plenty examples of people for whom their self made non-isolated cable worked, and then some day it didn't anymore, and then went into a long time consuming search. And not only their time, but time from others, including Victron employees as well since they use Community to ask for help with their troubles. Frustrating!

More here: https://community.victronenergy.com/questions/48562/vedirect-diy-cable.html

#### Connecting to a VE.Bus product (Multi, Quattro, etc)

Since there is no onboard MK3 on the Pi, nor is there an expansion board available, a MK3-USB needs to be used. Plugging in the MK3 should work out of the box, no additional configuration is required. The mk2-usb is not supported.

Please note that the AC Input settings in Settings -> System Setup will show _Unknown_ and cannot be set until an MK3-USB has been detected.

#### Connect to a VE.Can product

A number of CAN interface devices have been tested and are detailed here: [RPi CAN Interfaces](https://github.com/victronenergy/venus/wiki/RaspberryPi-CAN-Interfaces)

### Adding/defining more relays

By default, our raspberrypi image defines one GPIO pin as a relay. You can add more. In the rootfs you'll have to modify /etc/venus/gpio_list.

To see what code handles that read here:
https://github.com/victronenergy/meta-victronenergy/blob/master/meta-venus/recipes-bsp/gpio-export/files/gpio_pins.sh

That package populates, at each boot, the `/dev/gpio/relay_*` links. Which are in turn then consumed by systemcalc,
[here](https://github.com/victronenergy/dbus-systemcalc-py/blob/master/delegates/relaystate.py#L37), which puts them on D-Bus.

And that (D-Bus) is how the gui and the other processes in Venus OS interface to the relays.

### Raspberry Pi Touchscreen display

The "Official Raspberry Pi 7" Touchscreen" makes a good local display for Venus. It works more or less out of the box, but if you want the display to dim and blank from Venus, you need to install some things. I've written a script that does the work and even reapplies the changes after a Venus update:

https://github.com/kwindrem/RpiDisplaySetup

### HDMI Display

You can also use an HDMI touch screen. You'll probably need to add display parameters to match your display. For example:

`# custom setup for 1024x600 HDMI touchscreen`

`hdmi_group=2`

`hdmi_mode=87`

`hdmi_cvt=1024 600 60 6 0 0 0`

`hdmi_force_hotplug=1`

`# allow HDMI display to enter low power mode`

`# doesn't appear to work so not enabled`

`#hdmi_blanking 1`

`# no overscan`

`disable_overscan=1`

Keep in mind that there is no mechanism within HDMI to support dimming or blanking (screen saver).

### Digital inputs and relays

The default programming for Raspberry PI GPIO pins is for the first 8 to have pull UPs and the remaining pins to have pull DOWNS. The Venus digital inputs are assigned to GPIOs 5, 6, 13, 19 and 26 so the first two appear high and the rest appear low with nothing attached. There is no way to change pull-up/down with the GPIO file system interface used in Venus.

If you want to make all digital inputs work the same way, I have created an overlay to fix this:

https://github.com/kwindrem/Venus-Gx-Rpi-Gpio-Input-Overlay

This repo also contains definitions for additional relays, however only two relays actually work. Only the first can be controlled by Venus functionality. The second is controllable manually from the GUI. More than two relays causes systemcalc to crash. There is a fix for this but these would still be restricted to manual control and the GUI would need to be modified. So for now, only two relays are set up.

### How to update

Just like normal commercial GX devices, a RaspberryPi running Venus OS can be updated using an online download; either initiated manually as well as automatically.

And it can be updated by providing an update file (.swu) on a USB stick.

User settings (aka the data partition) are retained during an update with a .swu file.

*Re-imaging required now and then*

Now and then, installing a new image is required. There is a technical reason behind that, due to the way a raspberrypi boots. Basically: when we want to add new raspberrypi models to the list of supported models, update linux kernel significantly, or make some other fundamental improvements, then re-imaging is required.

And pi's running a prior installation will then not updated, and show "No update found" instead.

To do re-image, you need to reflash the sdcard, using a .wic.gz image: which means starting from scratch. Download that file from the link provided above, in the installation chapter. Note that (both ofcourse as well as unfortunately) all settings will be lost by doing that. There are ways to retain them, see Community Modifications section. Do know that it can be just as fast to just start fresh and reconfigure it afterwards.

An (inclusive) list of versions where re-imaging was required:
- RaspberryPi3 updates from before to v2.70 to after v2.70 (due to fixes in wifi and bluetooth and more)
- All pi models, running v2.86 or up to v2.90~10 to later: also requires reimaging, as noted in v2.90 (beta) release notes. Currently on in beta.
