(note that this page is out-dated!)

BeagleBone Black support has been added to the `[jethro_venus]` branch of `venus`.

The Linux kernel version is `4.1.13` and the u-boot version is `2015.07`.

The port to the `[jethro]` branch of `openembedded-core` is ongoing and `meta-victronenergy` and `meta-victronenergy-overlay` work is not complete.

A temporary recipe for testing the BBB has been added to `meta-victronenergy` called `bbb-test-image.bb`.

The normal venus `bblayers.conf` and `local.conf` need some modifications to avoid the porting issues.
 
Modify `build/conf/bblayers.conf` to remove the `meta-fsl-arm` and `meta-victronenergy-overlay` layers so that it looks like this

    LCONF_VERSION = "6"
    BBPATH = "${TOPDIR}"
    BBFILES ?= ""

    BBLAYERS = " \
    /home/scott/victron/venus/sources/meta-openembedded/meta-multimedia \
    /home/scott/victron/venus/sources/meta-openembedded/meta-networking \
    /home/scott/victron/venus/sources/meta-openembedded/meta-oe \
    /home/scott/victron/venus/sources/meta-openembedded/meta-python \
    /home/scott/victron/venus/sources/meta-openembedded/meta-webserver \
    /home/scott/victron/venus/sources/meta-victronenergy \
    /home/scott/victron/venus/sources/openembedded-core/meta \
    "

Add this line to `build/conf/local.conf` to skip over a problem with the *initscripts* recipe.

    BBMASK = "meta-victronenergy/recipes-core/initscripts"

With those changes the `bbb-test-image` should build using the command

    $ make bbb-test-image
