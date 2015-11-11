### Utility Scripts

The `meta-victronenergy/scripts` directory has some utility scripts for installing the BeagleBone Black system onto an SD card or the eMMC.

Here are the scripts

    mk2parts.sh
    mk4parts.sh
    copy_boot.sh
    copy_rootfs.sh
    uEnv.txt
    uEnv.txt-example
    copy_emmc_install.sh
    emmc_copy_boot.sh
    emmc_copy_rootfs.sh
    emmc_install.sh
    emmc_mk2parts.sh
    emmc_mk4parts.sh
    emmc-uEnv.txt

Scripts prefixed with *emmc* are intended to be run on the BBB.

The files needed from the bitbake build in the deploy directory are

    MLO-beaglebone
    u-boot-beaglebone.img
    minimal-image-beaglebone.tar.xz

### SD Card Installation

The mkXparts.sh scripts are for partitioning an SD card. They have to be run as root and need the /dev location of the SD card as an argument. 

You can use *lsblk* to find the SD card once it's inserted

    NAME    MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
    sda       8:0    0 931.5G  0 disk
    ├─sda1    8:1    0  93.1G  0 part /
    ├─sda2    8:2    0  93.1G  0 part /home
    ├─sda3    8:3    0  29.8G  0 part [SWAP]
    ├─sda4    8:4    0     1K  0 part
    ├─sda5    8:5    0   100G  0 part /oe5
    ├─sda6    8:6    0   100G  0 part /oe6
    ├─sda7    8:7    0   100G  0 part /oe7
    ├─sda8    8:8    0   100G  0 part /oe8
    ├─sda9    8:9    0   100G  0 part /oe9
    └─sda10   8:10   0 215.5G  0 part /oe10
    sdb       8:16   1  14.9G  0 disk
    ├─sdb1    8:17   1    64M  0 part
    └─sdb2    8:18   1  14.8G  0 part


On this system, you'd run `mk2parts.sh` this way

    $ sudo ./mk2parts.sh sdb

`mk2parts.sh` creates 64MB FAT partition and a second Linux partition of the remaining space. There is no swap.

`mk4parts.sh` creates a FAT partition and 3 Linux partitions to be used as *rootf_1*, *rootfs_2* and a *data* partition. 

The mk4parts partitioning is a potential layout to support field upgrades.

You can use `mk2parts.sh` for now.

You only need to partition an SD card once.

The two *copy_* scripts need a default location to temporarily mount the SD card partitions. The scripts expect it to be called `/media/card`.

    $ sudo mkdir -p /media/card
  
This only has to be run once on the build machine.

The *copy_* scripts also need an environment variable called **OETMP** that points to the directory where the OE deploy/ can be found. By default, this is just the OE **TMPDIR** from `local.conf`. But if you specify another **DEPLOY_DIR** in `local.conf` (which the default venus local.conf does) it could be somewhere else.

For the default venus local.conf, **OETMP** would be set to <some-path>/venus/

Example

    $ export OETMP=/home/scott/victron/venus


`copy_boot.sh` handles formatting the first partition as a **FAT** filesystem and copying the following files

    MLO-beaglebone as MLO
    u-boot-beaglebone.img as u-boot.img
    uEnv.txt as uEnv.txt

 
Run copy_boot.sh like this after you have exported an **OETMP**

    $ ./copy_boot.sh sdb


The `copy_rootfs.sh` script formats the second partition on the card as **ext4** and then extracts the image onto it. The kernel (zImage) and the dts files specified in the kernel recipe are already a part of the rootfs image file, located under `/boot`. This is where *u-boot* will look for them.

The `copy_rootfs.sh` script takes two mandatory arguments and a third optional. The first is the SD card dev location (sdb), the second is the image name without the `-image` (minimal). The third optional argument is the hostname you want to give the system. It defaults to *beaglebone*.

Run `copy_rootfs.sh` like this (again after an **OETMP** has been exported)

    $ ./copy_rootfs.sh sdb minimal venus

So for a concrete example, with this in local.conf

    ...
    TMPDIR = "/oe10/venus/tmp-jethro-build"
    DEPLOY_DIR = "${TMPDIR}/deploy"
    ...

(that **DEPLOY_DIR** line was not needed since it is the default)


    $ export OETMP=/oe10/venus/temp-jethro-build
    $ sudo ./mk2parts.sh sdb
    $ ./copy_boot.sh sdb
    $ ./copy_root.sh sdb minimal venus

### Copying the eMMC Install Files

The eMMC is not accessible except through a running system. Well, maybe with some extra hardware, but not conveniently accessible otherwise.

So to install onto the eMMC requires first booting a system. For the current scripts, you have to be booting from an SD card. (This will change for later 'upgrade' scripts.)

The eMMC install requires the same three files from the OE build

    MLO-beaglebone
    u-boot-beaglebone.img
    minimal-image-beaglebone.tar.xz

And all of the *emmc* prefixed files from the scripts directory.

The eMMC looks like an SD card to the running system so the same scripts used for the SD card installation can be reused for the eMMC. The *emmc* prefixed scripts are those same scripts slightly modified for use on the BBB.

The `copy_emmc_install.sh` script copies the required files from the workstation to the SD card under `/home/root/emmc`.

The `copy_emmc_install.sh` script takes two arguments, the SD card location and the image name.

    $ ./copy_emmc_install.sh sdb minimal

Typically you would run this script right after the `copy_rootfs.sh` script.

### eMMC Install

To boot the BBB from the SD card, hold the **S2** button down and apply power. Hold **S2** at least until the MLO has loaded which happens pretty fast.

After booting from the SD card, install the system on the eMMC by running the `emmc_install.sh` script. The one argument it needs is the image name.

    # cd emmc
    # ./emmc_install.sh minimal

`emmc_install.sh` is a simple wrapper for  `emmc_mkXparts.sh`, `emmc_copy_boot.sh` and `emmc_copy_rootfs.sh`.

The `emmc_install.sh` should run quickly, less then 30 seconds with the minimal-image.

Note

U-boot always sees the SD card as the MMC0 device and the eMMC as the MMC1 device which is how they are physically attached.

Linux sees the first present MMC device as `/dev/mmcblk0` and the second as `/dev/mmcblk1`.

So if there is an SD card in the BBB, the eMMC is `/dev/mmcblk1` otherwise it will be `/dev/mmcblk0`.

The SD card if present will always be `/dev/mmcblk0`.

Just something to remember when writing scripts or passing the root location to the kernel in u-boot.
