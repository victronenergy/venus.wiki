Slowly but surely, ideas of making the CCGX functionality available for lower cost and readily available hardware, such as a raspberrypi2 or beaglebone black, are becoming more serious.

As a first step, the [openembedded branches](https://wiki.yoctoproject.org/wiki/Releases) used are updated from Danny to the far more recent Fido. Still work in progress, see commits in the different fido_venus branches: [meta-victronenergy](https://github.com/victronenergy/meta-victronenergy/tree/fido_venus), [meta-victronenergy-overlay](https://github.com/victronenergy/meta-victronenergy-overlay/tree/fido_venus) and [openembedded-core](https://github.com/victronenergy/openembedded-core/tree/fido_venus).

Help is welcome, in case interested send an email, mvader@victronenergy.com.

### Thing you will encounter while building Venus for other hardware
1. System expects /data. on CCGX this is partion which is auto created when it can't find it. See meta-ccgx/recipes-bpp3/recipes-core/initscripts/ubiattach.sh.
2. System expects svscan from daemontools to monitor /service


### Changes to Venus which would make this easier and/or better
1. Make the CCGX just mount the data partition (and the build system should then take care of creating it), instead of making it. To make it less machine specific

