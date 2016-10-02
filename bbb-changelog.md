### BBB Changelog 

See the [[bbb user instructions]] to use these images.

Progress of the project is also available in the [venus-dev mailing list](https://groups.google.com/forum/#!forum/victron-dev-venus) and the [[project bbb]] page.

For remaining issues, see [the issues](https://github.com/victronenergy/venus/issues).

### v1.80~9 or higher
(in progress)

Note: due to some bootloader changes, it is not recommend to just update to this version: use an sdcard and do a full re-install. The changes are:
  * mount rootfs rw from the beginning (implemented)
  * write used installer version to the data partition (still do be done)

### v1.80~4-bbb-1 20160912191000
Feeds: develop

Change log:
- All changes in v1.80~4 in master (see venus-dev mailinglist for details)
- Fix sdcards and usbsticks not being automounted on boot
- Make the VE.Can port on the cape work
- Add i2c-tools
- Fix "vrmlogger will use cards/sticks that contain a venus-*.swu file for its backlog".

### v1.80~3-bbb-9 20160906205211
Feeds: develop, testing, candidate

Change log:
- improve gui around the updates:
  - add builddatetime to Online & offline update menus (needs superuser access level)
  - fix update status mixing up between Online & Offline
- fix sdcards and usb-sticks are not automounted when inserted issue. vrmlogger will now  use them as a buffer again

Known issues:
- vrmlogger will use cards/sticks that contain a venus-*.swu file for its backlog
- sdcards and usb-sticks are not automounted on a reboot

### v1.80~3-bbb-7 20160905185056
Feeds: develop, testing

Change log:
- fix kernel deadlock when canbus is enabled ([issue 24](https://github.com/victronenergy/venus/issues/24))
- add offline updating [more info](https://github.com/victronenergy/venus/wiki/swupdate-project#offline-updating)
- improve gui around the updates:
  - show the “rebooting” toast when the firmware update is installed, and device starts to reboot.
  - show “Updating to..." on the online firmware update page even when update was automatically triggered.
  - add offline updating submenu

Known issues:
- sdcards and usb-sticks are not automounted: vrmlogger won't be able to use them as a buffer.

### v1.80~3-bbb-6 20160905135440
Feeds: develop, testing

Same version as previous. Only change is version number. To test the online update function

### v1.80~3-bbb-5 20160905133643
[venus-install-sdcard-beaglebone-20160905133643.img.zip](https://www.dropbox.com/s/zgagl2pnnq1lblo/venus-install-sdcard-beaglebone-20160905133643.img.zip?dl=1)

based on v1.80~3 and WIP-bbb8 branches (meta-ccgx and meta-victronenergy)

Change log:
- fix activating previous version not working (set-feed.sh)
- run installer only if boot button is pressed. Fixes unwanted reinstalls when sdcard is left inserted.
- indicate progress with LEDs on beaglebone during installation from sdcard
- change rootfs1 and 2 partition sizes to 320MB.
- add partition (/scratch) to experiment with better resuming new firmware downloads as well as downloading binary deltas of them instead of full new version everytime.
- add status code 3 - rebooting
- create bootable installer image (venus-install-sdcard-beaglebone.img)

Changes without noticeable changes:
- dbus-adc, as well as some other things are now in master. Only applications still not in master are:
  - mk3 (WIP-mk3-bbb)
  - gui (WIP-swupdate3)
  - swupdate for the bbb

Change to user instructions:

Hold down the BOOT button while applying power to the BBB. The BOOT button is the one close to the sdcard slot. 
Release the button once you see blinking LEDs.
Wait until the install progress is completed. After a few seconds of blinking, the four LEDs are a progress bar. Each LED corresponds to a stage of the installation:

1. Partition, format /data and /scratch
2. Install rootfs1
3. Install rootfs2
4. Install boot loader

Flashing LED means it is running, on indicates completion. The installation is completed when all four LEDs are lit continously.
The sdcard can be taken out. And power cycle the device.

### v1.80~2-bbb3 20160828141225
available in the develop feed, use /opt/victronenergy/swupdate/set-feed.sh to enable that feed

based on WIP-bbb7 branches

Change log:
- swupdate-scripts: add feed to log output of check-updates.sh

### v1.80~2-bbb2 20160828134933
[venus-install-sdcard-beaglebone-20160828134933.img.zip](https://www.dropbox.com/s/5g4rqdwps0nu61a/venus-install-sdcard-beaglebone-20160828134933.img.zip?dl=1)

Notes:
- That file is not a live image, but an installer: meaning that it will install Venus onto the emmc on the beaglebone, overwriting whatever is on there.
- The image will be 8 GB after extracting. Meaning it does not fit on a 4 GB, or even some 8 GB sdcards. But that is no problem, it doesn't need to fit: only the first few 100 MBs are important. I'll look into making a smaller image later: this was the fastest way to make one.
- This is still a test release, and not final yet.

To use:

1. unzip the file
2. write to an sdcard
3. boot beaglebone while holding the BOOT button (that is the button which is closest to the sdcard slot)

based on WIP-bbb7 branches

Change log:
- add swupdate ([[swupdate project]])
  - add venus-install-sdcard image: zip file which contains a bootable image that needs to be written on a sdcard. when 
  booting it, it will partition the onboard emmc, losing whatever is on there!, into the double kernel + double rootfs system
  and a data partition. 
  - add firmware updating: check & download & install new firmware when available on
  https://updates.victronenergy.com/feeds/venus/swu/
  - and all that while retaining the data partition.
  - look around in the Settings -> Firmware menu in the gui for more details. And also [this section](https://github.com/victronenergy/venus/wiki/swupdate-project#new-features-for-in-the-change-log) of the swupdate project page.

### v1.80~2 bbb-1 20160825151525
[venus-image-beaglebone-20160825151525.rootfs.wic.zip](https://www.dropbox.com/s/5fuz5x5fgknn25g/venus-image-beaglebone-20160825151525.rootfs.wic.zip?dl=0)

Based on v1.80~2. Details [here](https://groups.google.com/d/msg/victron-dev-venus/0mRtVxRMSk0/NWzy_IcYCAAJ)

bbb specifics:
- dbus-adc (v1.11)
  - Change product name and id to a new one (the one used was the same as the existing VE.Can tanksender adapter)
  - Remove / FirmwareVersion from the D-Bus
  - Updated all D-Bus paths to be compliant to standards
  - Allow GUI to enable/disable each sensor. When disabled, service will disappear from the D-Bus
- fix settings not being persistent (localsettings v1.05, & v1.06)
- mk2-dbus: add support for mk3 (note: using tag WIP-mk3-bbb, as not in master yet)
- initialize gpio: relay now works fine!
- swap relay one and two, so nr 1 is the left connector on the cape, and 2 the right one. 
- add dbus-mqtt and mosquitto
- gui: add tank levels and temp sense inputs (note: using branch analog_inputs_and_temp, as not in master yet)

Known issues:
- tanklevels and temperatures are not yet communicated, nor visible, on the VRM Portal
- all the open issues in the venus repo

### v1.70 - 20160809090802
[venus-image-beaglebone-20160809090802.rootfs.wic.zip](https://www.dropbox.com/s/4bauvgtl105gfub/venus-image-beaglebone-20160809090802.rootfs.wic.zip?dl=0)

- Used branches are all master branches, except for meta-victronenergy/WIP-bbb6 and meta-victronenergy/private/WIP-bbb6.
- See the [v1.70 blogpost](https://www.victronenergy.com/blog/2016/08/08/color-control-gx-v1-70/) for the main changes.
- Removed gui patch (which disabled use of the hardcoded ccgx gpio pins). And therewith removed the related WIP-bbb6 branch, now using meta-ccgx/master!
- Add dbus-adc v1.01: reads the tanksender and temperature inputs which are on the VE-cape. Compatible with cape hw version 3. Note that it still has a few issues as well as related work which needs to be done:
  - add an option to disable the tank and temperature inputs in case you don't use them.
  - add temp sense inputs to gui (tanklevels are already visible!)
  - add tank levels and temp sense inputs to vrm
  - change default device instances
  - change some d-bus paths
  - fix temp sense
- permanent-storage and initscripts.bbappend: update /data/* handling

Known issues:
- mk3 support (/service/vecan-mk2/) does not run out of the box. To make it run, remove the --settings .... instruction from its run script. Once done, it will work out of the box when using our cape. Additional manual changes are still necessary to make it work with an MK3-USB.
- dbus-adc uses settings paths that cause localsettings to crash. To fix this, disable dbus-adc, and reset settings to default:
```
touch /service/dbus-adc/down
rm /data/conf/settings.xml
reboot
```
- dbus-mqtt and mosquitto are missing in the image
- gpio is not configured, therefore the relays on the cape don't work
- and all the open issues in the venus repo

### v1.70~8
[venus-image-beaglebone-20160713220313.rootfs.wic.zip](https://www.dropbox.com/s/5an25bbn8gzqwmd/venus-image-beaglebone-20160713220313.rootfs.wic.zip?dl=0)
- Rebased on latest master branches: v1.70~8. For changelog, see [this email](https://groups.google.com/d/msg/victron-dev-venus/sNojb4ROiOo/ZfgCk1uDBQAJ), and related earlier emails
- Moved to WIP-bbb6 branches, leaving out all that has already been fixed in master. 
- Remove Ofono, since not in use
- Removed avr-dude recipe, since didn't work and wasn't even being built

### v-.-- (never released intermediate version)
- Moved to WIP-bbb4 branches
- Add relays gpio pins to /etc/venus (not used yet! Gui is still hardcoded)
- Add ofono and gdbserver to image
- Add buildessential to opkg installable packages. [list of packages](https://github.com/victronenergy/openembedded-core/blob/jethro_venus/meta/recipes-core/packagegroups/packagegroup-core-buildessential.bb)
- Use empty QWS_KEYBOARD (fixes [issue 32](https://github.com/victronenergy/venus/issues/32))
- Rebased on Venus v1.51
- Disabled develop, testing and candidate update feeds. release was already disabled. Reason: there is no update feed yet. And updating to the (existing) ccgx update feed can mess things up.
- Add driver for rtc on the cape (PCF8523)

```
meta-ccgx           = "WIP-bbb4:5d2e51a6948891bc0f61815c9c03b1c26b4c8724"
meta-openembedded   = "jethro_venus:c305ac5d2f5285d5eec8952a4ca7f3b4f89aed96"
meta-qt5            = "jehtro_venus:76eea1857a0797bea838b3e716e0156c983eb081"
meta-swupdate       = "master:58066092720eb7d55e797bd8e9a54bba56d9ef16"
meta-victronenergy  = "WIP-bbb4:9486e69a24afd57d9a61dfcb0afdcbc4d0f208a9"
meta-victronenergy-private = "WIP-bbb3:4b13de620eb6a1e5fdc6e0d903ade0e96c96d0cf"
openembedded-core   = "jethro_venus:97901c0460d61088f4906955bb5fb4f91c568f0b"
```

### v1.40 - 20160526173423 - 2016-05-26
[venus-image-beaglebone-20160526173423.rootfs.wic.zip](https://www.dropbox.com/s/7d4c9titby7fqv7/venus-image-beaglebone-20160526173423.rootfs.wic.zip?dl=0)

- Rebase everything on v1.40: in plain English this means that this version is based on the official release of Venus v1.40 [see blogpost here](https://www.victronenergy.com/blog/2016/05/26/color-control-gx-v1-40-released/). 
- Add redis, python-pip, minicom and python-paho-mqtt as opkg install-able packages
- All beaglebone branches have been squashed and cleaned up. Now working on the WIP-bbb3 branches. No functional changes.
- Messed around with the package groups again: no longer uses the color-control-old group. No functional changes. One thing to check or test is that nothing has gone missing in the build output.
- Revert renaming vecan-mk2 to mk2-dbus: even though mk2-dbus is a better name, it is for now better to resist renaming lots of things. No functional changes.

### v1.40~12 - 20160523200828 - 2016-05-23
[venus-image-beaglebone-20160523200828.rootfs.wic.zip](https://www.dropbox.com/s/zbon9xocd61l2nv/venus-image-beaglebone-20160523200828.rootfs.wic.zip?dl=0)

- Fix wpa_supplicant not starting, by [changing dbus system.conf](https://github.com/victronenergy/meta-victronenergy/commit/f67970c2ea59815fbf3932709c5e96fd17a1f332)
- Change gui run scripts to keep one run script both for headless and head full devices. No functional changes.
- Add crda package. Removes the annoying repeated calling crda messages after powerup. Crda provides a Central Regulatory Domain Agent (CRDA) to be used by the Linux kernel cf80211 wireless subsystem to query and apply the regulatory domain settings wireless devices may operate within for a given location. 
- Put all tty port numbers in /etc/venus, and make serialstarter and vecan-dbus use them instead of hardcoding. No functional changes
- Add data partition and mount as /data
- Link /var/log to /data/log, instead of the -default- /var/volatile
- Change hiawatha and php log location from /var/log/ to /var/volatile/log. Less work than adding logrotation for those, and not really interesting anyway.
- Use venus syslog conf file, make it log to /var/log/messages, and keep 6 log files instead of 3. No functional changes.

Build Configuration:
```
BB_VERSION        = "1.28.0"
BUILD_SYS         = "i686-linux"
NATIVELSBSTRING   = "Ubuntu-14.04"
TARGET_SYS        = "arm-ve-linux-gnueabi"
MACHINE           = "beaglebone"
DISTRO            = "venus"
DISTRO_VERSION    = "v1.40~12"
TUNE_FEATURES     = "arm armv7a vfp neon callconvention-hard cortexa8"
TARGET_FPU        = "vfp-neon"
meta-ccgx         = "WIP-bbb2:fff25b29a43cf759b23ea4b3a60bfb53bbfb6476"
meta-multimedia   
meta-networking   
meta-oe           
meta-python       
meta-webserver    = "jethro_venus:c305ac5d2f5285d5eec8952a4ca7f3b4f89aed96"
meta-qt5          = "jehtro_venus:76eea1857a0797bea838b3e716e0156c983eb081"
meta-swupdate     = "master:58066092720eb7d55e797bd8e9a54bba56d9ef16"
meta-alternatives 
meta-backports    
meta-bsp          
meta-third-party  
meta-venus        
meta-ve-software  = "WIP-bbb2:f3a3033f432a0cb8f93a73db41ca637930ee7601"
meta-victronenergy-private = "WIP-bbb2:b7752b7b9cff082d02f69e2c27b3a3e6864886ee"
meta              = "jethro_venus_mountall:6ab84e66a0c4a066f12c23fa02202b07044e9281"
```

### v1.40~12 - 20160519232319 - 2016-05-20
[venus-image-beaglebone-20160519232319.rootfs.wic.img](https://www.dropbox.com/s/yjwrdp1pzfh12xq/venus-image-beaglebone-20160519232319.rootfs.wic.img?dl=0)

- based on Venus v1.40~12
- adds all kernel modules. Fixes VE.Direct USB not working, and probably a whole lot of other things too that I haven't tested yet. Such as ADC support, wlan drivers and more. 