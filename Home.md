#### Introduction
Venus OS is the Victron Energy Unix open source software distribution with a linux kernel. Read the [[ sales pitch ]] for its features. Go to the [main readme](https://github.com/victronenergy/venus/blob/master/README.md) for building.

There is also a [developers mailing list](https://groups.google.com/forum/#!forum/victron-dev-venus). Besides on this wiki, there is more developers information available on the [Open source page on Victron Live](http://www.victronenergy.com/live/open_source:start).

Venus is used in two of our commercial products: 
* [Color Control GX](https://www.victronenergy.com/panel-systems-remote-monitoring/color-control)
* [Venus GX](https://www.victronenergy.com/panel-systems-remote-monitoring/venus-gx)

And it also runs on micro PCs such as:
* [RaspberryPi](https://github.com/victronenergy/venus/wiki/raspberrypi-install-venus-image)
* [Beaglebone Black](https://github.com/victronenergy/venus/wiki/bbb-user-instructions) / Enhanced

#### Machines
Venus can be built for multiple different hardware. The different machines conf files are in [meta-victronenergy/meta-bsp/conf/machine](https://github.com/victronenergy/meta-victronenergy/tree/master/meta-bsp/conf/machine). They are:

| machine      | oe version | status   | notes |
|--------------|------------|----------|-------|
| ccgx         | jethro     | in use   | CCGX  |
| beaglebone   | jethro     | in use   | Venus GX  |
| raspberrypi2 | jethro     | in use      | [instructions](https://github.com/victronenergy/venus/wiki/raspberrypi-install-venus-image) |
| nanopi neo   | jethro     | in progress | onboard emmc |

More info in [[ machines ]].

Besides building a full images for the machines above, we also build some Debian and Raspbian packages out of the recipes in Venus. See [[raspberrypi-install-venus-packages]].


#### Generic info
* [[ commandline introduction ]]
* [[ swupdate project ]]
* [root access](https://www.victronenergy.com/live/ccgx:root_access)
* [[ howto add a driver to Venus ]]
* [[ howto add a new machine to venus ]]
* [[ release cycle ]]
* [[ watchdog ]]
* [[ data partition ]]

#### Open embedded version (Rocko), branches and repos

See here: [[ repos and their branches ]]

#### Color Control GX
* [[ ccgx booting and buttons ]]
* [[ ccgx serial console ]]
* [[ ccgx boot log ]]
* [[ mounting an ubi image ]]


And there is more [CCGX Information on Victron Live](http://www.victronenergy.com/live/open_source:start#color_control_gx).

#### Venus GX (BeagleBone)
* [[ project bbb ]] page <- includes project status
* [[ bbb hardware spec ]]
* [[ bbb user instructions ]]
* details of the different peripherals:
  * [[ bbb adc ]]
  * [[ bbb gpio ]]
  * [[ bbb canbus ]]
* [[ bbb boot process overview ]]
* [[ bbb boot log ]]
* and many more pages, see pages on the right