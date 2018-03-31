The following CAN interface devices have been tested on RPi Venus:

### [Canberry](http://www.industrialberry.com/canberrydual-v2-1/)

This is a RPi HAT board that connects to the SPI bus via the GPIO header. The RPi Venus image includes kernel drivers for the MCP2515 chip used by the Canberry, as well as a device tree overlay to configure it.

To activate this device, the file /u-boot/config.txt should have the following lines at the end:

    [all]
    dtparam=spi=on
    dtoverlay=mcp2515-can0,oscillator=16000000,interrupt=22

Also a file /data/rcS.local should be created that includes the following line:

    ip link set can0 up type can bitrate 250000

### SLCAN

### [Peak PCAN-USB](https://www.peak-system.com/PCAN-USB.199.0.html?&L=1) (Also [Victron CANUSB Interface](https://www.victronenergy.com/accessories/canusb-interface))

The Peak driver is included in the RPi Venus image. To bring it up, a file /data/rcS.local should be created that includes the following line:

    ip link set can0 up type can bitrate 250000
