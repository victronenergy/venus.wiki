# How to install vrmlogger on Raspbian Jessie

These are the steps I used to install vrmlogger on a Raspberry Pi running Rasbian Jessie.

First you have to install an add-on for apt so it can handle https urls:

    apt-get install apt-transport-https

Then configure apt by adding this to a stub in sources.list.d:

    echo "deb https://build-feeds.victronenergy.com/mvader/venus.git/WIP-bbb5/5da33a60/build-debian-jessie/deploy/debian-jessie/reprepro jessie main" > /etc/apt/sources.list.d/victronenergy.list

Install some Debian packages that's required. vrmlogger depends on these anyway, but this is how I did it.

    apt-get install python python-dbus python-requests python-gobject libpython2.7-stdlib daemontools-run

For ease of use, and because this is what the CCGX documentation recommends, install dbus-cli. This will hopefully be incorporated into the main repo at some stage:

    apt-get install python-lxml libxslt1.1
    wget https://github.com/izak/dbus-tools/releases/download/v0.1/dbus-cli_0.1_all.deb
    dpkg -i dbus-cli_0.1_all.deb

Now install vrmlogger and dbus-systemcalc-py:

    apt-get install dbus-systemcalc-py vrmlogger

At this point you should be able to communicate with dbus and query the settings:

    dbus -y com.victronenergy.settings /Settings/Vrmlogger/LogInterval GetValue

This should respond with the default value of 900.

The next step is to install vedirect-interface or the corresponding mk2 package. The mk2 package is not yet available for download. I have not tested vedirect yet, but in theory:

    apt-get install vedirect-interface

Next, you have to figure out the name of your vedirect device (mk2 or mppt). Debian, Ubuntu and Raspbian have udev set up to symlink the device as `/dev/serial/by-id/usb-VICTRONENERGY_(etc etc)`.

Then edit `/etc/service/vedirect-interface/run` and replace `TTY_DEV` with the value determined in the previous step.

Finally, start it up.

    svstat /etc/service/vedirect-interface

This should indicate that the service is down. Bring it up and repeat the previous command to ensure it comes up.

    svc -u /etc/service/vedirect-interface

Once it's all up, you should see the com.victronenergy.battery.* service on dbus.

If you have any trouble, contact [me](https://github.com/izak), or send email to the [venus mailing list](https://groups.google.com/forum/m/#!forum/victron-dev-venus).