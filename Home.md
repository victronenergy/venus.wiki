#### Introduction
Venus OS is the Victron Energy Unix open source software distribution with a linux kernel. Read the [[ sales pitch ]] for its features. Go to the [main readme](https://github.com/victronenergy/venus/blob/master/README.md) for building.

There is also a [developers mailing list](https://groups.google.com/forum/#!forum/victron-dev-venus) and communicate with other developers and users on [Community/Modifications](https://community.victronenergy.com/spaces/31/index.html).

Besides there and on this wiki, there is more general Victron information for developers on the [Open source page on Victron Live](http://www.victronenergy.com/live/open_source:start).

Venus OS is the software on our [GX Product family](https://www.victronenergy.com/live/venus-os:start).

And we also make it available to install on micro PCs such as:
* [RaspberryPi](https://github.com/victronenergy/venus/wiki/raspberrypi-install-venus-image)
* [Beaglebone Black](https://github.com/victronenergy/venus/wiki/bbb-user-instructions) / Enhanced

#### Open source / want to contribute?

Some parts of Venus OS are open source, in that case available on our github account. Some parts are not.

Before starting to write code, we recommend to outline what you want to do and why on a post on community, see above link.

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
* [commandline - operational](https://www.victronenergy.com/live/open_source:ccgx:commandline)
* [commandline - for software development](https://github.com/victronenergy/venus/wiki/commandline-introduction)
* [root access](https://www.victronenergy.com/live/ccgx:root_access)
* [[ howto add a driver to Venus ]]
* [[ howto add a new machine to venus ]]
* [[ howto install and use the sdk ]]
* [[ release cycle ]]
* [[ watchdog ]]
* [[ data partition ]]
* [[ swupdate project ]]

#### D-Bus
* [[ dbus-api]] - the interface specification
* [[ dbus ]] - description of data available on the Venus OS D-Bus

#### Open embedded version (Rocko), branches and repos

See here: [[ repos and their branches ]]

#### Color Control GX
* [[ ccgx booting and buttons ]]
* [[ ccgx serial console ]]
* [[ ccgx boot log ]]
* [[ mounting an ubi image ]]
* [Introduction to the CCGX Hardware](https://www.victronenergy.com/live/open_source:ccgx:start)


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