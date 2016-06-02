#### Intro
The currently available image is a live image, meaning that it runs from the sdcard, and doesn't touch any data installed on the embedded emmc storage on the beagle bone. 

For any questions or issues, contact us on the venus dev mailing list. Note that the bbb image is a test release, do not contact our service department or sales managers with question about it.

#### Getting started:
1. download the latest image from the [[bbb changelog]]
2. unzip it
3. get an sdcard, put it in your computer
4. burn the image file on an sdcard. On windows, use win32diskimager for that
5. insert the sdcard in the bbb
6. hold down the BOOT button while powering the bbb, to force it to boot from the sdcard. See [here](https://johnroach.info/wp-content/uploads/2014/05/718754168_762.jpg) for locations of all the buttons.
7. connect to your local router, using an ethernet cable
8. find the ip address. On a windows pc, go to Network. That will list the Beaglebone in the Other devices section. Rightclick to find the ip address.
9. open a browser, and navigate to the ip address, for example http://192.168.52.3. If all went well, you will see the Remote Console page loading, and will be able to browse the menus.

#### Enabling ssh (developer feature)
To get access to the bbb via ssh, enable the Remote support function. Find it under Settings -> General. The current test versions don't have a root password yet, just login with username root. To set a root password, follow instructions [here](https://www.victronenergy.com/live/ccgx:root_access).

#### Connect via WiFi
See Settings -> Wifi. Note that not all wifi usb sticks are supported. See [CCGX Manual internet section](https://www.victronenergy.com/live/ccgx:start#internet_connectivity) for the two that we do support.

#### Connecting to a VE.Bus product (Multi, Quattro, etc)
Since the Victron add-on pcb to the bbb (cape) is not available yet, an MK2-USB needs to be used. This will require some handwork on the commandline. Insert the MK2-USB and lookup what tty port it is. Then stop the serial starter, to prevent it executing vedirect-dus and other executables against the mk2 /dev/ttyUSBx port. And then start the mk2-dbus driver with the right commandline parameters. See the `running` section in the [[mk2-dbus readme]]. Note that this hasn't been tested yet! If you do get it to work, please send a brief note on the venus-dev mailing list, thank you.

#### Connecting to a VE.Direct product (BMV, VE.Direct Solar Charger, etc)
Use a VE.Direct USB cable. Should just work, without fiddling on the command line. Hasn't been tested yet though, in case you do get it to work, please send a brief note on the venus-dev mailing list, thank you.

#### Connect to a VE.Can product
Not quite sure if this would work, since canbus doesn't seem to be configured properly yet.

#### Connect to a product via Ethernet (Energy meter, Fronius Inverter, etc)
Should just work. In case it does, please send a brief note on the venus-dev mailinglist.

#### More info:
* The software running on the BBB is the same as what runs on the Color Control GX, see [CCGX User manual](https://www.victronenergy.com/live/ccgx:start)
* [Victron Live open source page - CCGX & Venus](https://www.victronenergy.com/live/open_source:start#color_control_gx_venus)
* For any questions or issues, contact us on the [venus dev mailing list](https://groups.google.com/forum/#!forum/victron-dev-venus). Note that the bbb image is a test release, do not contact our service department or sales managers with question about it.