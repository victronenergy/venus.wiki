# Purpose

A subset of the Venus software is available for direct installation on Raspbian Wheezy, Jessie and Debian Jessie. This allows support for the following products:

 * Fronius Inverters (connecting via Ethernet or WiFi)
 * Quby AC Sensors
 * Redflow Zinc Bromide batteries
 * USB/Serial GPS
 * VEDirect MPPTs
 * BMV 700/702 battery monitors

# Installation

These steps document the process for Rasbian Jessie. The process for Wheezy or Debian (armhf) is similar.

## Preliminary preparation

All the steps below assume that you are `root`. If not, you need to use sudo to become root:

    sudo -i

First you have to install an add-on for apt so it can handle https urls:

    apt-get update
    apt-get install apt-transport-https

Then configure apt by adding a stub in sources.list.d. Note that this URL will change as new builds are made. To find the most recent version, either browse the [build feeds](https://build-feeds.victronenergy.com/mirrors/venus.git/master) to find the latest version, or ask on the [mailing list](https://groups.google.com/forum/m/#!forum/victron-dev-venus).

    echo "deb https://updates.victronenergy.com/feeds/venus/develop/packages/raspbian-jessie jessie main" > /etc/apt/sources.list.d/victronenergy.list
    apt-get update

## Installing and configuring vrmlogger

Install vrmlogger and its dependencies:

    apt-get install vrmlogger

## Configure vedirect-interface (optional)

If you have equipment that use the VE.Direct serial protocol -- such as a BMV or MPPT charge controller -- you need to configure an instance of vedirect_interface for each one.

First, do a listing of the files in `/dev/serial/by-id`, eg:

    # ls -l /dev/serial/by-id/
    total 0
    lrwxrwxrwx 1 root root 13 Jul 14 14:36 usb-VictronEnergy_BV_VE_Direct_cable_VE9MRFG-if00-port0 -> ../../ttyUSB0


Then edit `/etc/service/vedirect-interface/run` and replace `TTY_DEV` with the value determined in the previous step. It will look something like this:

    #!/bin/sh

    exec 2>&1
    exec /opt/victronenergy/vedirect-interface/start-vedirect.sh /dev/ttyUSB0

The vedirect-interface package currently contains a small bug in the start-vedirect.sh script that you need to fix before continuing. Open `/opt/victronenergy/vedirect-interface/start-vedirect.sh` in your favourite editor and look for this line:

    /opt/color-control/vedirect-interface/vedirect-dbus $verbose -t 3 --banner -s $tty_dev &

Replace `color-control` with `victronenergy`:

    /opt/victronenergy/vedirect-interface/vedirect-dbus $verbose -t 3 --banner -s $tty_dev &

Finally, start it up. First check that daemontools is in fact aware of the service and that it is down:

    svstat /etc/service/vedirect-interface

This should indicate that the service is down. Bring it up and repeat the previous command to ensure it comes up.

    rm /etc/service/vedirect-interface/down
    svc -u /etc/service/vedirect-interface
    svstat /etc/service/vedirect-interface

Do the same for the logging process:

    rm /etc/service/vedirect-interface/log/down
    svc -u /etc/service/vedirect-interface/log
    svstat /etc/service/vedirect-interface/log

If you have more than one vedirect device, make a copy of /etc/service/vedirect-interface and edit the `run` file, then set the correct serial port.

## Configure vebus-interface (optional)

This is the data producer that reads from the vebus, using the mk2 usb. It is not yet generally available, there is no support for this, and the naming might change. If you want it now, send an email to the [venus mailing list](https://groups.google.com/forum/m/#!forum/victron-dev-venus) and we'll send you the latest version.

    apt-get install libevent-pthreads-2.0-5 libevent-2.0-5
    dpkg -i vebus-interface_2.30-r1.0_armhf.deb

Once again, do a listing of the files in `/dev/serial/by-id`, eg:

    # ls -l /dev/serial/by-id/
    total 0
    lrwxrwxrwx 1 root root 13 Jul 14 15:07 usb-VICTRONENERGY_MK2USB_COM_Interface_FTWADOJM-if00-port0 -> ../../ttyUSB1

Then edit `/etc/service/vebus-interface/run` and replace `TTY_DEV` with the symlink (no readlink required here):

    #!/bin/sh
    exec 2>&1
    exec /opt/victronenergy/vebus-interface/start-vebus.sh /dev/ttyUSB1

Bring it up and check that it came up:

    rm /etc/service/vebus-interface/down
    svc -u /etc/service/vebus-interface
    svstat /etc/service/vebus-interface
    rm /etc/service/vebus-interface/log/down
    svc -u /etc/service/vebus-interface/log
    svstat /etc/service/vebus-interface/log

## Register on the VRM site

Finally, register on the [VRM site](https://vrm.victronenergy.com/), and then [Add a site](https://vrm.victronenergy.com/site/add). The VRM Portal ID for your Raspberry Pi is the hardware address of the ethernet interface, which you may obtain by running this command:

    ip link ls dev eth0 | grep ether
    
The address following after `link/ether`, with the colons stripped, is the VRM Portal ID. This will be a 12-digit hexadecimal number that looks like this b827eb010101.

## Further steps and debugging

### Install dbus-cli

For ease of use, and because this is what the CCGX documentation recommends, you may want to install dbus-cli. This will hopefully be incorporated into the main repo at some stage, but in the interim I made a binary package to make this simple.

    apt-get install python-lxml libxslt1.1
    wget https://github.com/izak/dbus-tools/releases/download/v0.1/dbus-cli_0.1_all.deb
    dpkg -i dbus-cli_0.1_all.deb

This should allow you to communicate with dbus and query the settings. It is also useful for testing that things are working. For example, to list all Victron Energy services:

    dbus -y | grep com.victronenergy

For more details on dbus, refer to the [CCGX documentation](https://www.victronenergy.com/live/open_source:ccgx:commandline).

### Hardware detection order

The instructions above assume that hardware will always be detected in the same order. In our experience this is usually the case, but if you experience different behaviour, please contact us on the mailing list.

## Contact

If you have any trouble, contact [me](https://github.com/izak), or send email to the [venus mailing list](https://groups.google.com/forum/m/#!forum/victron-dev-venus).