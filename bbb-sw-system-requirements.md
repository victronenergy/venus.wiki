Status: Draft

CCGX: Color Control GX

BBB: Beagle Bone Black

### Introduction ###
The goal is to run the CCGX applications on the BBB, so we will have two targets: CCGX and BBB. The complete CCGX image is built using Open embedded. More info on the [porting venus] page.

In an ideal world, this is a one time effort: creating fido_venus or jethro_venus layers, making it all work on BBB, use same layer for CCGX builds (instead of current danny_venus layer).

And from that moment onwards we can continue to develop all applications with zero extra effort need to make it work on both systems.

### Requirements ###
* At least one of the canbusses should be working. Both working is even better. Preferably using the same driver on the CCGX (socketcan?)
* (after installation during production) run from BBB internal eMMC
* have a data partition for all user settings. 30MB is sufficient. Current partition layout on CCGX is:
````
root@ccgx:~# df -h
Filesystem                Size      Used Available Use% Mounted on
ubi0:rootfs             267.9M     84.4M    183.5M  31% /
none                    120.3M     72.0K    120.2M   0% /dev
tmpfs                   120.3M    264.0K    120.0M   0% /var/volatile
tmpfs                   120.3M         0    120.3M   0% /media/ram
/dev/ubi1_0             173.4M      8.1M    160.5M   5% /data
````
* Four UARTS working. One of them (uart0?) will probably be the console, and thus also reserved as console and not used to connect to a Victron product?
* Inserting a (our?) USB to serial converter results in /dev/ttyUSBxx creation
* Inserting a USB stick / sdcard results in it being auto-mounted, plus notification on the dbus
* The two USB wifi dongles sold by Victron work: `ModMyPi USB 11N nano` and `Startech USB300WN2X2D`
* Applications as defined in the Victron metas compile and work
* There are no 3D or other advanced graphics related requirements. Would be nice if the onboard hdmi connector works. And would also be nice if (at least one) of the available capes with an LCD screen works.
* GPIO working and available to application software
* All hardware on the Victron cape works. Exact specs to be defined, and development yet to be started. Besides a power supply, uarts, a canbus transceiver and needing some gpio to reset a microprocessor on that cape, it will probably have:
  * extra usb ports (to be used by users for gps dongles, more serial ports, etc)
  * rtc

Nice to have:
* ADC working and available to application software

Related notes:
* CCGX-es in the field auto update themselves using opkg. This will soon be changed into a image based updating system. They can also be updated using a USB-stick and or sdcard. See www.victronenergy.com/live -> updating ccgx
* While working on this, CCGX development continues too. Best is to do and finish above work as soon as possible, to avoid having two sets of everything.