It would be awesome to have a lower cost [Color Control GX](http://www.victronenergy.com/panel-systems-remote-monitoring/color-control). And one way to do it is work on low cost, readily available hardware such as the raspberrypi2 or beagle bone black. With the new Remote Console function coming in CCGX v1.30, the onboard LCD and buttons are no longer necessary. Leaving them out seriously drops the cost as well. 

Slowly but surely, ideas of making all the CCGX functionality available on such hardware are becoming more serious. From a hardware perspective, the raspberrypi2 and the beagle bone black (bbb) were in the shortlist, and the bbb was selected. [[Read the comparison|bbb vs raspberrypi2]] for more information. A cape (= base pcb) will be made that has a power supply, mk3 ic (for VE.Bus ports), VE.Can port and a few VE.Direct ports. And plenty IO, since the bbb simply has all that io available!

#### Help is welcome!
Just downloading and running a test image for the bbb/bbg, and letting us know what issues you see is already very valuable help. Find the latest test image on the [mailing list](https://groups.google.com/forum/#!forum/victron-dev-venus). That list is also the place to post your findings. 

More active help is welcome too ofcourse, contact us on that same mailing list, or send an email to mvader@victronenergy.com.

#### Status 26 May 2016
- Sw -> making Venus work on a CCGX is getting shaped up, see status in the [[bbb changelog]]. 
- Hw-cape -> checking the first version of the VE cape is almost finished. We plan to order the next (final?) version early June.
- Hw-bbb -> Sancloud quoted a custom BBB with 2 USB ports instead of one, and Wifi + Bluetooth 4.0. Samples being made.

#### Status 14 April 2016
First proto boards of the cape have been ordered and expected to arrive in a few weeks.

#### Status 11 Mar 2016
Hardware design is well underway, schematics are done and pcb layout has started. See the mailinglist: 
https://groups.google.com/forum/#!forum/victron-dev-venus. 

#### Status 2 Dec 2015
Hardware spec is well underway, see [[bbb hardware spec]]. And even lower cost can be achieved than thought previously: BeagleBone Green, USD 39 instead of 55.

#### Status 8 Nov 2015
Development is now focused on BBB, no longer on raspberrypi2. New mailinglist was created, see here: https://groups.google.com/forum/#!forum/victron-dev-venus. 

#### Status 16 Oct 2015
Download the latest image for the rpi2 [here](https://www.dropbox.com/s/yxju0bvu917d86i/venus-full-image-raspberrypi2-20151026203521.rootfs.rpi-sdimg?dl=0).

Install it on an sdcard with win32 disk imager or a similar tool (dd for linux).

Details:
- it boots
- gui works
- remote console (= VNC over websockets) is enabled, without password: navigate to the ip address in your webbrowser
- ssh is by default disabled: enable remote support in Settings -> General to start sshd
- root password is empty
- packages that work: vrmlogger, dbus_systemcalc, localsettings, dbus-vebus-to-pvinverter, websockify-c, 
- dbus_fronius probably works, but not tested yet 
- dbus-qwacs (wireless ac sensors) seems to work as well
- inserting the ve.direct to usb interface into one of the usb slots does not result in a ttyUSB being added in /dev.
- all other packages has not been looked at yet

#### Compiling for raspberry pi2
Note, this needs access to several private repos at Victron Energy

1. checkout venus from github.com/victronenergy
2. fetch all the repos, see make fetch-all or similar in Makefile
3. checkout the fido_venus branch on all repos

And then:

    export MACHINE=raspberrypi2
    make bb
    bitbake -k venus-full-image

(the -k is there to make it continue with other packages when one package fails to build)

#### Initial software / platform investigations
As a first step, the [openembedded branches](https://wiki.yoctoproject.org/wiki/Releases) used are updated from Danny (still used for ccgx) to the more recent Jethro. Work in progress, see commits in the different jethro_venus branches: [meta-victronenergy](https://github.com/victronenergy/meta-victronenergy/tree/jethro_venus), [meta-victronenergy-overlay](https://github.com/victronenergy/meta-victronenergy-overlay/tree/jethro_venus) and [openembedded-core](https://github.com/victronenergy/openembedded-core/tree/jethro_venus). Full list of software requirements are here: [[bbb sw system requirements]].

Finding the (probably) right meta for the raspberrypi2 was easy, as the only active repo I could find is this one: <https://github.com/agherzan/meta-raspberrypi>. For the bbb there are more options to be considered:

1. <http://git.yoctoproject.org/cgit/cgit.cgi/meta-yocto/?h=jethro> (more info [here](https://www.yoctoproject.org/downloads/bsps/fido18/beaglebone)
2. <https://github.com/jumpnow/meta-bbb> 
3. <http://git.yoctoproject.org/cgit/cgit.cgi/meta-ti/>

And there are many more lingering around on the web.

#### Todos / don't forgets
* Look at all the different busybox mods we did in danny_venus, and reuse them. https://github.com/victronenergy/openembedded-core/commit/6790f4a12d73fd3386222102291dbb08228ed4d6#diff-f3568accacb50d72974104ac105617c6
* Carefully comb through the rest of all commits in the danny_venus branches of openembedded-core and meta-openembedded* Create data partition, instead of just creating the /data tree in the rootfs
* Come up with a policy to auto enable VNC Local (?) since there will be no display on raspberrypi2 and/or other singleboard computers
* Look into keyboard error with GUI

    QVNCServer created on port 5900
    Cannot open keyboard input device '/dev/input/by-path/platform-gpio-keys-event': No such file or directory
    GUI v2.6.4 started (v2.6.4-dirty)

#### Issues while building Venus for other hardware
1. System expects /data. On the CCGX, this partition is auto created when can't be mounted. See meta-ccgx/recipes-bpp3/recipes-core/initscripts/ubiattach.sh.
2. System expects svscan from daemontools to monitor /service

And obviously there is a lot more todo.

#### Changes to Venus to better support different hardware
1. Make the CCGX just mount the data partition (and the build system should then take care of creating it), instead of making it. To make it less machine specific