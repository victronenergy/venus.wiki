Looking for the Beaglebone project instead? See [[project bbb]].

Venus can be run on different hardware. Already it runs on the CCGX (TI / Technexxion TAM), a beaglebone, and also adding the raspberrypi2 is quite far underway.

The intention of below list is to give some starting points on how to add a new machine.

Note that below step list amazingly over simplifies the work involved. Doing this requires knowledge of Open Embedded, as well as knowing your way around with Linux kernels, u-boot, shell scripting, etc. etc.

In general you'll see in OE that machine specific versions of scripts are in subdirs with the machine names. For example:

```
files
  -> beaglebone    <- in there you'll find the beaglebone specific files
  -> ccgx          <- in there you'll find the ccgx specific files
  -> ccgxhf        <- in there you'll find the ccgx specific files. Note that ccgxhf can also a be a symlink to ccgx
  .                <- and there you'll find the generic scripts.
```

To know the details on how that works, read the Open Embedded or Yocto manuals.

The steps:

1. Add a [machine conf file](https://github.com/victronenergy/meta-victronenergy/tree/master/meta-bsp/conf/machine)

2. u-boot: each machine has its own u-boot, see [here](https://github.com/victronenergy/meta-victronenergy/tree/master/meta-bsp/recipes-bsp/u-boot)

3. kernel: each machine has its own kernel, see [here](https://github.com/victronenergy/meta-victronenergy/tree/master/meta-bsp/recipes-kernel/linux)

    Typically the kernel and u-boot are standard versions, but then with a few hardware specific patches. Which we keep in github, to make clear what was modified. See for example the u-boot for the Beaglebone. Currently they are a total of 9 patches on top of generic u-boot v2015.7:
https://github.com/victronenergy/u-boot/commits/beaglebone

    For Linux there is a similiar list. A mix of some backported fixes as well as modifications to the defconfig & dts files:
https://github.com/victronenergy/linux/commits/bbb-4.1.36

4. Make the install scripts, add to [venus-install-initramfs](https://github.com/victronenergy/meta-victronenergy/tree/master/meta-venus/recipes-images/venus-install-initramfs)

    That initramfs will be included when bitbaking the venus-install-sdcard image. Which then partitions and formats the nand/flash/whichever on your machine. And then installs the dual rootfs setup.

5. Headless vs non-headless gui run script

6. Double check [machine-conf recipe that creates the files in /etc/venus, which are used runtime](https://github.com/victronenergy/meta-victronenergy/tree/master/meta-bsp/recipes-bsp/machine-runtime-conf)

7. [gpio-export](https://github.com/victronenergy/meta-victronenergy/tree/master/meta-venus/recipes-bsp/gpio-export)


And, once all is up and running perfectly fine, make the firmware updater work:

1. Add machine specific scripts for [swupdate-scripts](https://github.com/victronenergy/meta-victronenergy/tree/master/meta-venus/recipes-support/swupdate-scripts/files)

2. Add a the files necessary to make the swu file [recipes-images/venus-swu](https://github.com/victronenergy/meta-victronenergy/tree/master/meta-venus/recipes-images/venus-swu)