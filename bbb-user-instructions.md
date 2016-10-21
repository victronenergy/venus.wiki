### Intro
This page explains how to install and work with the Venus image on a BeagleBone. Tested bones are BeagleBone Black and the BeagleBone Enhanced.

The Venus image can be used on BeagleBones with the ve-cape installed, but also without the cape.

For any questions or issues, contact us on the [venus dev mailing list](https://groups.google.com/d/forum/victron-dev-venus). Note that the bbb image is a under test: do not contact our service department or sales managers with question about it.

For more background info, see the [[project bbb]] home page.

### Getting started:
1. download the latest installer image from the [feed](https://updates.victronenergy.com/feeds/venus/testing/images/beaglebone/).
2. unzip it, or use Etcher: it will unzip it for you.
3. get an sdcard, put it in your computer
4. burn the image file (_something_.img) on an sdcard. On windows, use Etcher or win32diskimager. Note that this will reduce the usable size. Especially on Windows it is not so easy to get it back to its original format and size.
5. insert the sdcard in the beaglebone
6. hold down the BOOT button while applying power to the device. The BOOT button is the one closest to the sdcard slot.
7. release the button once you see blinking LEDs
8. wait until the install progress is completed: after a few seconds of random flashing, the four LEDs are a progress bar. A flashing LED means it is running. Continuously lit means that stage is completed. Each LED corresponds to a stage of the installation:
  - Partition, format /data and /scratch
  - Install rootfs1
  - Install rootfs2
  - Install boot loader

9. once all four LEDs are lit continously, the can sdcard be taken out.
10. Power cycle the device.

Installation is done. Note that the procedure to update to a new version is different than above: above steps do a full (re-)install, wiping everything on the emmc.


To find the device:

1. connect to your local router, using an ethernet cable
2. find the ip address. On a windows pc, go to Network. That will list the Beaglebone in the Other devices section. Rightclick to find the ip address.
3. open a browser, and navigate to the ip address, for example http://192.168.52.3. If all went well, you will see the Remote Console page loading, and will be able to browse the menus.

### Wiring the cape:
See the images in [this powerpoint](https://www.dropbox.com/s/ob9vio70pmmol8y/beaglebonecontroller%20on%20venus%20wiki.pptx?dl=1) for the different connections. 

No cape? Skip this chapter and read below to learn about connecting via USB.

Some notes:
* make sure to power the cape: powering the beaglebone via its usb connector won't work
* relays don't work yet. [details](https://github.com/victronenergy/venus/issues/43). The connections are on the two black 3-pin connectors. Relay 1 is the left one. Relay 2 is the right one. On the three pin connectors, pin 1 is on the left when holding the product in front of you and looking at the connectors. Pin layout:
  * Pin 1 = Normally closed
  * Pin 2 = Common
  * Pin 3 = Normally open
* tank levels work. See [[bbb changelog]] for some remaining details. The inputs are on the green 14 pin connector on the cape:
  * Tank level 1 goes between pin 9 and 10
  * Tank level 2 goes between pin 11 and 12
  * Tank level 3 goes between pin 13 and 14
* temperature senders don't work yet, is being worked on, only remaining part is the gui and vrmlogger. dbus driver is finished (adc-dbus). Use the temp sensors that come with our Multis. Connect them to the green 14 pin connector on the cape:
  * Temperature sensor 1 goes between pin 1 and 2. Pin 1 is positive, pin 2 is Ground
  * Temperature sensor 2 goes between pin 3 and 4. Pin 3 is positive, pin 4 is Ground
* vecan and also the other canbus port don't work out of the box yet. [details](https://github.com/victronenergy/venus/issues/24)
* pulse counters don't work yet, also no yet being worked on.

### Generic:
* The software running on the BBB is the same as what runs on the Color Control GX, see [CCGX User manual](https://www.victronenergy.com/live/ccgx:start)
* [Victron Live open source page - CCGX & Venus](https://www.victronenergy.com/live/open_source:start#color_control_gx_venus)
* For any questions or issues, contact us on the [venus dev mailing list](https://groups.google.com/forum/#!forum/victron-dev-venus). Note that the bbb image is a test release, do not contact our service department or sales managers with question about it.
* Updating the BBB software via the automatic update mechanism does not work yet.


### Enabling ssh (developer feature)
To get access to the bbb via ssh, enable the Remote support function. Find it under Settings -> General. The current test versions don't have a root password yet, just login with username root. To set a root password, follow instructions [here](https://www.victronenergy.com/live/ccgx:root_access).

### Connect via WiFi
See Settings -> Wifi. Note that not all wifi usb sticks are supported. See [CCGX Manual internet section](https://www.victronenergy.com/live/ccgx:start#internet_connectivity) for the two that we do support.

### Connecting products
#### Connecting to a VE.Bus product (Multi, Quattro, etc)
When connected via the Cape or via an MK3-USB, a new (not yet released) VE.Bus firmware version is necessary. With the current versions the Multi/Quattro will switch back on after disconnecting the bbb power.

Since the Victron add-on pcb to the bbb (cape) is not available yet, an MK2-USB needs to be used. This will require some handwork on the commandline. Insert the MK2-USB and lookup what tty port it is. Then stop the serial starter, to prevent it executing vedirect-dus and other executables against the mk2 /dev/ttyUSBx port. And then start mk2-dbus with the right commandline parameters. See the `running` section in the [[mk2-dbus readme]]. 

Tested and works.

#### Connecting to a VE.Direct product (BMV, VE.Direct Solar Charger, etc)

Connected on ve-cape: works

Connected via USB: tested and works. One system running has 8 MPPTs and one BMV connected via USB and works fine: more capacity than the CCGX.

#### Connect to a VE.Can product
Doesn't work out of the box yet. Can perhaps be made to work by doing a few changes in the image. Note that you need a either a USB-CAN interface, or wire a can transceiver IC to the can controller pins on the bbb, as the ve-cape is not available yet.

#### Connect to a product via Ethernet (Energy meter, Fronius Inverter, etc)
Works.