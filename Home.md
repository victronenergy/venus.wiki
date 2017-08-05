#### Introduction
Venus is a the Victron Energy Unix like distro with a linux kernel. Read the [[ sales pitch ]] for its features. Go to the [main readme](https://github.com/victronenergy/venus/blob/master/README) for building.

There is also a developers [mailing list](https://groups.google.com/forum/#!forum/victron-dev-venus). Besides on this wiki, there is more developers information available on the [Open source page on Victron Live](http://www.victronenergy.com/live/open_source:start).

Venus is used in two of our commercial products: 
* [Color Control GX](https://www.victronenergy.com/panel-systems-remote-monitoring/color-control)
* [Venus GX](https://www.victronenergy.com/panel-systems-remote-monitoring/venus-gx)

And you can also run it on a:
* [RaspberryPi](https://github.com/victronenergy/venus/wiki/raspberrypi-install-venus-image)

#### Machines
Venus can be built for multiple different hardware. The different machines conf files are in [meta-victronenergy/meta-bsp/conf/machine](https://github.com/victronenergy/meta-victronenergy/tree/master/meta-bsp/conf/machine). They are:

| machine      | oe version | statu    | notes |
|--------------|------------|----------|-------|
| bpp3         | danny      | EOL      | CCGX - opkg. Info on its CPU hardware [here](https://www.victronenergy.com/live/open_source:ccgx:start) |
| ccgx         | danny      | EOL   | CCGX - swupdate, same hardware as bpp3 |
| ccgx         | jethro     | in use   | CCGX - swupdate, same hardware as bpp3 |
| beaglebone   | jethro     | in use   | Venus GX - swupdate. bbb, bbe, bbg (?), bbw (?) |
| raspberrypi2 | jethro     | wip      | more info [here](https://github.com/victronenergy/venus/wiki/raspberrypi-install-venus-image) |
| achilles     | jethro     | wip      | iMX based, and custom Victron board. Work in progress. |

Besides building a full images for the machines above, we also build Debian and Raspbian packages out of the recipes in Venus. See [[raspberrypi-install-venus-packages]].

#### Yocto version (Danny/Jethro), branches and repos

See here: [[ repos and their branches ]]

#### Color Control GX
* [[ ccgx booting and buttons ]]
* [[ ccgx serial console ]]
* [[ ccgx boot log ]]
* [[ mounting an ubi image ]]
* [[ swupdate project ]]

And there is more [CCGX Information on Victron Live](http://www.victronenergy.com/live/open_source:start#color_control_gx) .

#### Venus GX (BeagleBone)
* [[ project bbb ]] page <- includes project status
* [[ bbb hardware spec ]]
* [[ bbb changelog ]]
* [[ bbb user instructions ]]
* details of the different peripherals:
  * [[ bbb adc ]]
  * [[ bbb gpio ]]
  * [[ bbb canbus ]]
* [[ bbb boot process overview ]]
* [[ bbb boot log ]]
* and many more pages, see pages on the right