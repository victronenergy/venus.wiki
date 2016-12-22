#### Introduction
Venus is a the Victron Energy Unix like distro with a linux kernel. Read the [[ sales pitch ]] for its features. Go to the [main readme](https://github.com/victronenergy/venus/blob/master/README) for building.

There is also a [mailing list](https://groups.google.com/forum/#!forum/victron-dev-venus). And more CCGX / Venus information as well as general Victron Energy open source information on the [Open source page on Victron Live](http://www.victronenergy.com/live/open_source:start).

#### Machines
Venus can be built for multiple different hardware. The different machines conf files are in [meta-victronenergy/meta-bsp/conf/machine](https://github.com/victronenergy/meta-victronenergy/tree/master/meta-bsp/conf/machine). They are:

| machine    | oe version | status            | notes |
|------------|------------|-------------------|-------|
| achilles   | ?          | wip               | iMX based, and custom Victron board. Work in progress. |
| beaglebone | jethro     | wip               | bbb, bbe, bbg (?), bbw (?) |
| bpp3       | danny      | almost EOL            | CCGX - opkg. Info on its CPU hardware [here](https://www.victronenergy.com/live/open_source:ccgx:start) |
| ccgx       | danny      | in use            | CCGX - swupdate, same hardware as bpp3 |
| ccgx       | jethro     | wip               | same |
| ccgxhf     | jethro?    | wip               | same |
| raspberrypi2 | jethro   | wip               | more info in [email from Izak on dev-venus ml](https://groups.google.com/d/msg/victron-dev-venus/9Z6yJzWK1gI/qYUQy0WDBQAJ) |
Besides building a full images for the machines above, we also build Debian and Raspbian packages out of the recipes in Venus. See [install instructions](https://github.com/victronenergy/venus/wiki/Installing-Venus-packages-on-a-Raspberry-Pi).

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