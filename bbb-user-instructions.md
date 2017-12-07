### Intro
This page used to explain how to install and work with the Venus image on a BeagleBone. Now there is the normal [Venus GX user manual](https://www.victronenergy.com/live/venus-gx:start).

Tested bones are BeagleBone Black and the BeagleBone Enhanced. The latter is also what is in the [Venus GX](https://www.victronenergy.com/panel-systems-remote-monitoring/venus-gx) which is also running the exact same firmware available for download below.

The BeagleBone Venus image can (probably) be used with and without the ve-cape (the other pcb in the Venus GX) installed. Why only probably? Because we only test and develop for the Venus GX.

For any questions or issues, contact us on the [venus dev mailing list](https://groups.google.com/d/forum/victron-dev-venus). Note that doing this is outside normal use and warranty of Victron products: do not contact our service department or sales managers with question about it.

For more background info, see the [[project bbb]] home page.

### Getting started:
1. download the latest installer image from the [feed](https://updates.victronenergy.com/feeds/venus/release/images/beaglebone/).
2. unzip it, or use Etcher: it will unzip it for you.
3. get an sdcard, put it in your computer
4. burn the image file (_something_.img) on an sdcard. On windows, use Etcher or win32diskimager. Note that this will reduce the usable size of the sdcard. Especially on Windows it is not so easy to get it back to its original format and size.
5. insert the sdcard in the beaglebone
6. hold down one of the BOOT buttons while applying power to the device:
  - on the cape it is the only push button there is.
  - on the beaglebone itself it is the one closest to the sdcard slot.
7. release the button once you see blinking LEDs
8. wait until the install progress is completed. This can be seen by the LEDs.

    __Red/green LED on the Cape:__
    - off, no image found
    - red blinking, busy
    - green on, done
    - red on, error

    __Four LEDs on the BBE, not visible from outside the Venus GX enclosure:__

    after a few seconds of random flashing, the four LEDs are a progress bar. A flashing LED means it is running. Continuously lit means that stage is completed. Each LED corresponds to a stage of the installation:
   LED 1: Partition, format /data and /scratch
   LED 2: Install rootfs1
   LED 3: Install rootfs2
   LED 4: Install boot loader

9. After programming is completed, remove the sdcard.
10. Power cycle the device.

Installation is done. Note that the procedure to update to a new version is different than above: above steps do a full (re-)install, wiping everything on the emmc.


To find the device:

1. connect to your local router, using an ethernet cable
2. find the ip address. On a windows pc, go to Network. That will list the Beaglebone in the Other devices section. Double click to open the Remote Console
3. open a browser, and navigate to the ip address, for example http://192.168.52.3. If all went well, you will see the Remote Console page loading, and will be able to browse the menus.

The manual also explains how to use WiFi, but that doesn’t work out of the box when self-installing the image.

### Wiring the cape:
See the images in [this powerpoint](https://www.dropbox.com/s/ob9vio70pmmol8y/beaglebonecontroller%20on%20venus%20wiki.pptx?dl=1) for the different connections. 

No cape? Skip this chapter and read below to learn about connecting via USB.

* make sure to power the cape: powering the beaglebone via its usb connector won't work well.

### Generic:
* The software running on the BeagleBone is the same as what runs on the Color Control GX, see [CCGX User manual](https://www.victronenergy.com/live/ccgx:start)
* [Victron Live open source page - CCGX & Venus](https://www.victronenergy.com/live/open_source:start#color_control_gx_venus)
* For any questions or issues, contact us on the [venus dev mailing list](https://groups.google.com/forum/#!forum/victron-dev-venus). Note that the bbb image is a test release, do not contact our service department or sales managers with question about it.


### Connect via WiFi
See Settings -> Wifi. Note that not all wifi usb sticks are supported. See [CCGX Manual internet section](https://www.victronenergy.com/live/ccgx:start#internet_connectivity) for the two that we do support.

### Connecting to the console (developer feature)
The console on the beaglebone enhanced is available via the three-pin header on the back of the ethernet socket. Its possible to connect to it while the cape is in place. For below picture, we use the [ADA Fruit serial console]cable(https://www.adafruit.com/product/954). Make sure not to connect the red wire.

![image](https://cloud.githubusercontent.com/assets/5200296/24097806/cfe60ce4-0d67-11e7-8955-121abb3cb96d.png)