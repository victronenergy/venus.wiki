# RTC for BBB
To enable the use of the NXP PCF8523 rtc chip with BBB on i2c1 (can be referred to as i2c2 depending on the first i2c channel number... u-boot starts at 1, kernel overlay starts at 0).

## i2c-tools
For debugging enable i2c-tools package in the build to allow scanning of i2c buses.

There are two places where the pinmux for the chip need to be initialised
1. u-boot
2. kernel device tree

## u-boot
Configuring of the i2c channel is done in the board.h file.   

The following patch needs to be applied:


## kernel device tree

Enable desired i2c channel in dts overlay:
The kernel uses a device tree binary blob to configure the desired i/o and makes it easier to make configuration changes during development.  For the AM335x the dts files are stored in arch/arm/boot/dts folder.

bbb-venus.dts needs patching with:

`--- git/board/ti/beagle/beagle_orig.h	2016-05-27 11:32:32.857965031 -0700`

`+++ git/board/ti/beagle/beagle.h	2016-05-24 14:18:57.223463477 -0700`

`@@ -246,8 +246,8 @@`

`MUX_VAL(CP(HSUSB0_DATA7),	(IEN  | PTD | DIS | M0)) /*HSUSB0_DATA7*/\`

`MUX_VAL(CP(I2C1_SCL),		(IEN  | PTU | EN  | M0)) /*I2C1_SCL*/\`

`MUX_VAL(CP(I2C1_SDA),		(IEN  | PTU | EN  | M0)) /*I2C1_SDA*/\`

`-	MUX_VAL(CP(I2C2_SCL),		(IEN  | PTU | EN  | M0)) /*I2C2_SCL*/\`

`-	MUX_VAL(CP(I2C2_SDA),		(IEN  | PTU | EN  | M0)) /*I2C2_SDA*/\`

`+	MUX_VAL(CP(I2C2_SCL),		(IEN  | PTU | EN  | M2)) /*I2C2_SCL*/\`

`+	MUX_VAL(CP(I2C2_SDA),		(IEN  | PTU | EN  | M2)) /*I2C2_SDA*/\`

`MUX_VAL(CP(I2C3_SCL),		(IEN  | PTU | EN  | M0)) /*I2C3_SCL*/\`

`MUX_VAL(CP(I2C3_SDA),		(IEN  | PTU | EN  | M0)) /*I2C3_SDA*/\`

`MUX_VAL(CP('I2C4_SCL),		(IEN  | PTU | EN  | M0)) /*I2C4_SCL*/\`


## Testing the i2c bus
