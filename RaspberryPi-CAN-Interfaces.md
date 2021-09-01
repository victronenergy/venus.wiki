This document is part of the instruction on running Venus OS on a RaspberryPi.

Main document is [here](https://github.com/victronenergy/venus/wiki/raspberrypi-install-venus-image).

To make the canbus work, there are two things to do:

1. First, get the linux driver up & running.
2. Configure Venus OS such that it knows there is a canbus available.

The RPi Venus image comes with a number of drivers and utilities that enable several different types of CAN interface to be connected. The included package `can-utils` can be used to test any CAN device by running `candump can0`, which will display the raw frames read from an active CAN/NMEA2k bus.

For Venus OS v2.80 and beyond, all CANbus services are already configured and in place in /opt/victronenergy/service which is then mounted as a file system overlay to /service.

For Venus OS versions prior to v2.80, the templates are located in the processes directory, e.g., /opt/victronenergy/can-bus-bms/service.
For Venus OS v2.80 and beyond, all (most) CANbus services are already configured and in place in /opt/victronenergy/service which is then mounted as a file system overlay to /service. As of v2.80~14, some services are missing, but templates are located in /opt/victronenergy/service-templates/

do the following to connect `can0` to the Venus system the following should be added:
1. Create a file `/etc/venus/canbus_ports` that contains the entry `can0`
2. Copy the template (location above) to `/service/can-bus-bms.can0`
Repeat 2 for vecan-dbus.can0, and mqtt-n2k.can0
3. In all three of those `/service/*.can0` directories change `DEV` to`can0` in the `run` and `log/run` files.

Repeat for can1 if appropriate.

Here's a script that automates the tasks described above as well as installing the shell scripts, udev rules and overlays for each interface. The script supports multiple VeCan (aka CANbus) interfaces if needed. Currently VenusOS supports at most 2 can interfaces (can0 and can1).

https://github.com/kwindrem/VeCanSetup

The following CAN interface devices have been tested on RPi Venus:

### [Canberry](https://www.industrialberry.com/canberrydual-v2-1/)

This is a RPi HAT board that connects to the SPI bus via the GPIO header. The RPi Venus image includes kernel drivers for the MCP2515 chip used by the Canberry, as well as a device tree overlay to configure it.

To activate this device, the file /u-boot/config.txt should have the following lines at the end:

    [all]
    dtparam=spi=on
    dtoverlay=mcp2515-can0,oscillator=16000000,interrupt=22

To bring it up for testing prior to configuring the services, type the command:

    ip link set can0 up type can bitrate 250000

### [SLCAN](https://www.can232.com/?page_id=16)

There are a number of SLCAN devices on the market, most of which are clones of the Lawicel CANUSB. This device requires the utility `slcand` which is part of the can-utils package included in the RPi Venus image. The device presents a normal USB serial interface and will appear as /dev/ttyUSBx. To activate, `slcand` is run with the following arguments (NB: These examples assume 250kb/s CAN bus. Change the -s value for other speeds):

    slcand -o -c -f -s5 /dev/ttyUSBx can0

The can0 interface is then brought up with:

    ip link set can0 up

This process can be automated using udev. Create a file /etc/udev/rules.d/slcan.rules:

    # Lawicel CANUSB module
    ACTION=="add", ENV{ID_MODEL}=="CANUSB", ENV{ID_BUS}=="usb", SYMLINK+="ttycan0", RUN+="/usr/bin/logger [udev] Lawicel CANUSB detected - running canusb_add.sh!", RUN+="/usr/local/bin/canusb_add.sh $kernel", ENV{VE_SERVICE}="ignore"
    ACTION=="remove", ENV{ID_MODEL}=="CANUSB", ENV{ID_BUS}=="usb", RUN+="/usr/bin/logger [udev] Lawicel CANUSB removed - running slcan_remove.sh!", RUN+="/usr/local/bin/slcan_remove.sh"

and the two shell files:

In /usr/local/bin/canusb_add.sh:

    #!/bin/sh
    # Bind the USBCAN device
    slcand -o -c -f -s5 /dev/$1 can0

and in /usr/local/bin/slcan_remove.sh:

    #!/bin/sh
    # Remove the USBCAN device
    killall slcand

### [CANable](https://www.canable.io) and [CANtact](https://linklayer.github.io/cantact/)

These devices are very similar to SLCAN devices and use the above shell commands & files, but require the following udev rules:

    # CANtact/CANable USB module

    ACTION=="add", ENV{ID_BUS}=="usb", ENV{ID_VENDOR_ID}=="ad50", ENV{ID_MODEL_ID}=="60c4", SYMLINK+="ttycan0", RUN+="/usr/bin/logger [udev] CANtact detected - running canusb_add.sh!", RUN+="/usr/local/bin/canusb_add.sh $kernel", ENV{VE_SERVICE}="ignore"
    ACTION=="remove", ENV{ID_BUS}=="usb", ENV{ID_VENDOR_ID}=="ad50", ENV{ID_MODEL_ID}=="60c4", RUN+="/usr/bin/logger [udev] CANtact removed - running slcan_remove.sh!", RUN+="/usr/local/bin/slcan_remove.sh"


CANable has two different firmware: SLCAN and Candelight. Candelight has the advantage of supporting multiple CANbus links, say operating at different baud rates.

More about flashing firmware CANable here: https://www.canable.io/updater/

Avoid powered USB hubs with CANable! Raspberry Pi powers down the USB ports at boot. CANable resets when plugged into a Pi port or a passive hub. But a powered hub doesn't seem to pass this power down to CANable and CANable hangs. 

### [VScom USB-CAN+](https://www.vscom.de/usb-can-plus.html)

This device runs with `slcand`, but requires different arguments:

    slcand -o -s5 -t hw -S 3000000 /dev/ttyUSBx can0

VScom udev rules:

    # VScom USB-CAN+ module
    ACTION=="add", ENV{ID_BUS}=="usb", ENV{ID_MODEL}=="VScom_USB-CAN_Plus", SYMLINK+="ttycan0", RUN+="/usr/bin/logger [udev] VScom USB-CAN Plus detected - running vscan_add.sh!", RUN+="/usr/local/bin/vscan_add.sh $kernel", ENV{VE_SERVICE}="ignore"
    ACTION=="remove", ENV{ID_BUS}=="usb", ENV{ID_MODEL}=="VScom_USB-CAN_Plus", RUN+="/usr/bin/logger [udev] VScom USB-CAN Plus removed - running slcan_remove.sh!", RUN+="/usr/local/bin/slcan_remove.sh"

The startup scripts (/usr/local/bin/vscan_add.sh):

    #!/bin/sh
    # Bind the VScom CAN device
    slcand -o -s5 -t hw -S 3000000 /dev/$1 can0


### [Peak PCAN-USB](https://www.peak-system.com/PCAN-USB.199.0.html?&L=1) (Also [Victron CANUSB Interface](https://www.victronenergy.com/accessories/canusb-interface))

The Peak driver is included in the RPi Venus image. To bring it up for testing prior to configuring the services, type the command:

    ip link set can0 up type can bitrate 250000

### [WAVESHARE](https://www.waveshare.com/rs485-can-hat.htm)

This is a RPi HAT board that connects to the SPI bus via the GPIO header. The RPi Venus image includes kernel drivers for the MCP2515 chip used by the WaveShare, as well as a device tree overlay to configure it.

To activate this device, the file /u-boot/config.txt should have the following lines at the end:

    [all]
    dtparam=spi=on
    dtoverlay=mcp2515-can0,oscillator=12000000,interrupt=25,spimaxfrequency=2000000

if the crystal on the board is the old 8MHz and not the 12MHz, the dtoverlay should be:
	
	dtoverlay=mcp2515-can0,oscillator=8000000,interrupt=25,spimaxfrequency=1000000

	
To bring it up for testing prior to configuring the services, type the command:

    ip link set can0 up type can bitrate 250000


### [PiCAN HATs](https://skpang.co.uk/catalog/raspberry-pi-model-2-b-pi3-c-240_262.html)

The PiCANs are a series of RPi HATs available in single and dual port versions, some with isolation that connects to the SPI bus via the GPIO header.  It is available from a number of resellers.  Reference this dual port example:  http://skpang.co.uk/catalog/pican2-duo-canbus-board-for-raspberry-pi-23-p-1480.html or https://copperhilltech.com/raspberry-pi/

The RPi Venus image includes kernel drivers for the MCP2515 chip used by the PiCANs, as well as a device tree overlay to configure it.

To activate edit the file /u-boot/config.txt and add the following lines at the end:

    [all]
    dtparam=spi=on

    # Bring up the PiCAN controllers.
    dtoverlay=mcp2515-can0-overlay,oscillator=16000000,interrupt=25
    dtoverlay=mcp2515-can1-overlay,oscillator=16000000,interrupt=24
    dtoverlay=spi-bcm2835-overlay

(Omit "...can1..."  line if single port HAT is begin used)

To bring it up for testing prior to configuring the services, type the command:

    ip link set can0 up type can bitrate 250000`

Likewise can1 may also be brought up with:

    ip link set can1 up type can bitrate 250000`


Note that, oddly, CAN Port 'B' will be configured as can0, while 'A' will become can1

To automatically bring up the subsystems at boot time, the following may be added to /etc/network/interfaces ,   but note that might be overwritten with a firmware refresh.


    #CAN 0
    auto can0
    iface can0 inet manual
       pre-up /sbin/ip link set can0 type can bitrate 250000 triple-sampling on restart-ms 100
       up /sbin/ifconfig can0 up
       down /sbin/ifconfig can0 down

    #CAN 1
    auto can1
    iface can1 inet manual
       pre-up /sbin/ip link set can0 type can bitrate 250000 triple-sampling on restart-ms 100
       up /sbin/ifconfig can1 up
       down /sbin/ifconfig can1 down






