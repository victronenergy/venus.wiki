The following CAN interface devices have been tested on RPi Venus:

### [Canberry](http://www.industrialberry.com/canberrydual-v2-1/)

This is a RPi HAT board that connects to the SPI bus via the GPIO header. The RPi Venus image includes kernel drivers for the MCP2515 chip used by the Canberry, as well as a device tree overlay to configure it.

To activate this device, the file /u-boot/configure.txt should have the following lines added at the end:

    [all]
    dtparam=spi=on
    dtoverlay=mcp2515-can0,oscillator=16000000,interrupt=22

Also a file /data/rcS.local should be created that includes the following line:

    ip link set can0 up type can bitrate 250000

### SLCAN

### Peak PCAN-USB (Also Victron CANUSB Interface)