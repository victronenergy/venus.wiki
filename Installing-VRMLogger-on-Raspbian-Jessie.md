# How to install vrmlogger on Raspbian Jessie

These are the steps I used to install vrmlogger on a Raspberry Pi running Rasbian Jessie.

## Preliminary preparation

All the steps below assume that you are `root`. If not, you need to use sudo to become root:

    sudo -i

First you have to install an add-on for apt so it can handle https urls:

    apt-get install apt-transport-https

Then configure apt by adding a stub in sources.list.d. Note that this URL will change as new builds are made. To find the most recent version, either browse the [build feeds](https://build-feeds.victronenergy.com/mirrors/venus.git/master) to find the latest version, or ask on the [mailing list](https://groups.google.com/forum/m/#!forum/victron-dev-venus).

    echo "deb https://build-feeds.victronenergy.com/mirrors/venus.git/master/5271d4b7/build-raspbian-jessie/deploy/raspbian-jessie/reprepro jessie main" > /etc/apt/sources.list.d/victronenergy.list

Install some Debian packages that's required. vrmlogger depends on these anyway, but I installed them separately.

    apt-get install python python-dbus python-requests python-gobject libpython2.7-stdlib daemontools-run

## Installing and configuring vrmlogger

Now install vrmlogger and dbus-systemcalc-py. This will also bring in other dependencies:

    apt-get install dbus-systemcalc-py vrmlogger

The next step is to install vedirect-interface or the corresponding mk2 package. The mk2 package is not yet available for download. I have not tested vedirect yet, but in theory:

    apt-get install vedirect-interface

Next, you have to figure out the name of your vedirect device (BMV or MPPT). Debian, Ubuntu and Raspbian have udev set up to symlink the device as `/dev/serial/by-id/usb-VICTRONENERGY_(etc etc)`.

Then edit `/etc/service/vedirect-interface/run` and replace `TTY_DEV` with the value determined in the previous step.

Finally, start it up. First check that daemontools is in fact aware of the service and that it is down:

    svstat /etc/service/vedirect-interface

This should indicate that the service is down. Bring it up and repeat the previous command to ensure it comes up.

    svc -u /etc/service/vedirect-interface
    svstat /etc/service/vedirect-interface

Finally, register on the [VRM site](https://vrm.victronenergy.com/), and then [Add a site](https://vrm.victronenergy.com/site/add). The VRM Portal ID for your Raspberry Pi is the hardware address of the ethernet interface, which you may obtain by running this command:

    ip link ls dev eth0 | grep ether
    
The address following after `link/ether`, with the colons stripped, is the VRM Portal ID. This will be a 12-digit hexadecimal number that looks like this b827eb010101.

## Further steps and debugging

For ease of use, and because this is what the CCGX documentation recommends, you may want to install dbus-cli. This will hopefully be incorporated into the main repo at some stage, but in the interim I made a binary package to make this simple.

    apt-get install python-lxml libxslt1.1
    wget https://github.com/izak/dbus-tools/releases/download/v0.1/dbus-cli_0.1_all.deb
    dpkg -i dbus-cli_0.1_all.deb

This should allow you to communicate with dbus and query the settings. It is also useful for testing that things are working. For example, to list all Victron Energy services:

    dbus -y | grep com.victronenergy

For more details on dbus, refer to the [CCGX documentation](https://www.victronenergy.com/live/open_source:ccgx:commandline).

If you have any trouble, contact [me](https://github.com/izak), or send email to the [venus mailing list](https://groups.google.com/forum/m/#!forum/victron-dev-venus).