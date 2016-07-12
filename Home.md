#### Introduction
Venus is a the Victron Energy Unix like distro with a linux kernel. Make sure to read the main [readme](https://github.com/victronenergy/venus/blob/master/README).

There is also a [mailing list](https://groups.google.com/forum/#!forum/victron-dev-venus). And more CCGX / Venus information as well as general Victron Energy open source information on the [Open source page on Victron Live](http://www.victronenergy.com/live/open_source:start).

#### Machines
Venus can be built for multiple different hardware. The different machines conf files are in [meta-victronenergy/meta-bsp/conf/machine](https://github.com/victronenergy/meta-victronenergy/tree/master/meta-bsp/conf/machine). They are:

| machine    | status           | notes |
|------------|------------------|-------|
| achilles   | work_in_progress | iMX based, and custom Victron board. Work in progress. |
| beaglebone | work_in_progress | Beagleboneblack -or other compatible board such as beaglebone green- with the VE BBB Cape. See below.
| bpp3       | in use           | machine conf file currently used to build for the Color Control GX. As still being sold and installed by many customers. Info on its CPU hardware [here].(https://www.victronenergy.com/live/open_source:ccgx:start) |
| ccgx       | work_in_progress | a conf file also meant for the Color Control GX. Uses the same tune file as the beaglebone.  |

Besides building a full images, we also build Debian and Raspbian packages out of the recipes in Venus.

#### Yocto version (Danny/Jethro), branches and repos

See here: [[ repos and their branches ]]

#### Color Control GX
* [[ ccgx booting and buttons ]]
* [[ ccgx serial console ]]
* [[ ccgx boot log ]]
* [[ mounting an ubi image ]]
* [[ swupdate project ]]

And there is more [CCGX Information on Victron Live](http://www.victronenergy.com/live/open_source:start#color_control_gx) .

#### BeagleBone Black
* [[ porting venus ]]  <- includes project status
* [[ bbb hardware spec ]]
* [[ bbb change log ]]
* [[ bbb user instructions ]]
* details of the different peripherals:
  * [[ bbb adc ]]
  * [[ bbb gpio ]]
  * [[ bbb canbus ]]
  * [[ bbb i2c and rtc ]]
* [[ bbb boot process overview ]]
* [[ bbb boot log ]]

* and many more pages, see pages on the right