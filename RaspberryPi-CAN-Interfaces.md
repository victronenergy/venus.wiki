The RPi Venus image comes with a number of drivers and utilities that enable several different types of CAN interface to be connected. The included package `can-utils` can be used to test any CAN device by running `candump can0`, which will display the raw frames read from an active CAN/NMEA2k bus.

The following CAN interface devices have been tested on RPi Venus:

### [Canberry](http://www.industrialberry.com/canberrydual-v2-1/)

This is a RPi HAT board that connects to the SPI bus via the GPIO header. The RPi Venus image includes kernel drivers for the MCP2515 chip used by the Canberry, as well as a device tree overlay to configure it.

To activate this device, the file /u-boot/config.txt should have the following lines at the end:

    [all]
    dtparam=spi=on
    dtoverlay=mcp2515-can0,oscillator=16000000,interrupt=22

Also a file /data/rcS.local should be created that includes the following line:

    ip link set can0 up type can bitrate 250000

### [SLCAN](http://www.can232.com/?page_id=16)

There are a number of SLCAN devices on the market, most of which are clones of the Lawicel CANUSB. This device requires the utility `slcand` which is part of the can-utils package included in the RPi Venus image. The device presents a normal USB serial interface and will appear as /dev/ttyUSBx. To activate, `slcand` is run with the following arguments:

    slcand -o -c -f -s5 /dev/ttyUSBx can0

The can0 interface is then brought up with:

    ip link set can0 up

This process can be automated using udev. Create a file /etc/udev/rules.d/slcan.rules:

    # Lawicel CANUSB module
    ACTION=="add", ENV{ID_MODEL}=="CANUSB", ENV{SUBSYSTEM}=="tty", RUN+="/usr/bin/logger [udev] Lawicel CANUSB detected - running slcan_add.sh!", RUN+="/usr/local/bin/slcan_add.sh $kernel"
    ACTION=="remove", ENV{ID_MODEL}=="CANUSB", ENV{SUBSYSTEM}=="usb", RUN+="/usr/bin/logger [udev] Lawicel CANUSB removed - running slcan_remove.sh!", RUN+="/usr/local/bin/slcan_remove.sh"

and the two shell files:

In /usr/local/bin/slcan_add.sh:

    #!/bin/sh
    # Bind the USBCAN device
    slcand -o -c -f -s5 /dev/$1 can0
    sleep 5
    ip link set can0 up

and in /usr/local/bin/slcan_remove.sh:

    #!/bin/sh
    # Remove the USBCAN device
    pkill slcand

### [Peak PCAN-USB](https://www.peak-system.com/PCAN-USB.199.0.html?&L=1) (Also [Victron CANUSB Interface](https://www.victronenergy.com/accessories/canusb-interface))

The Peak driver is included in the RPi Venus image. To bring it up, a file /data/rcS.local should be created that includes the following line:

    ip link set can0 up type can bitrate 250000
