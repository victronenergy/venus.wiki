We're comparing different single board computers, the BeagleBone Black and Raspberry Pi 2+, as these are most wide-spread, have the largest communities and offer most features and power for the price. 

**Conclusion so far:**
For the CCGX to run, both the RPI 2+ and the BeagleBone Black could be used.

Both are very similar in cost, for the BBB a USB hub must be added, for the RPI a CAN controller.

The BBB has 3 clear advantages over the RPI for this application:
* The onboard 4GB eMMC flash is as fast as a class 10 SD card. So the BBB is fast out of the box.
* The BBB has an onboard-PMIC IC, that makes some kind of UPS function not too difficult to implement. 
* 4x UART

Both boards are clearly not intended for industrial and/of 24/7 use. Special care must be taken to avoid problems when loosing power and/or LAN. 
The BBB sports 2 PRU's, that are like seperate 32bit µC's that can be used for real-time control.:
[PRU's](http://www.element14.com/community/community/designcenter/single-board-computers/next-gen_beaglebone/blog/2013/05/22/bbb--working-with-the-pru-icssprussv2)

**Comparison table**

|BeagleBone Black|RPI 2+|
|------------------------|-----|
|1USB (Hub needed $2.50?)|4USB  (Internal hub, LAN9514)|
|Onboard storage 4GB flash. eMMC flash is as fast as class 10 SD cards. Also microSD|No, only SD card.|
|Onboard CAN bus, 4 UARTS|1 uart Raspbian supports MCP2515 ($1.40@ 100pcs)100Mbit LAN| 
|CAN needs transceiver just as with Rpi.|1 uart Raspbian supports MCP2515 CAN controller ($1.40@ 100pcs) 100Mbit LAN| 
|100Mbit LAN|100Mbit LAN|
|65 GPIO|
|Open source hardware|
|Lower when idle (300...500mA)
|0.25mln pcs sold
|512MB RAM
|100 “capes” available (DCAN, RS485, USB.) Not all open source.
|(touch) LCD Addon available
|$55.00
|VE.bus via MKIII (like CCGX)
|Internal PMIC can handle safe shutdown in case of power failure. Battery or cap needed. (lithium coin cell?) Boot from RAMdisk?|
|2 PRU’s 
