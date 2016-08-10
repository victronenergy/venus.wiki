We're comparing different single board computers, the BeagleBone Black and Raspberry Pi 2+, as these are most wide-spread, have the largest communities and offer most features and power for the price. 

**Conclusion so far:**
For the CCGX to run, both the RPI 2+ and the BeagleBone Black could be used.

Both are very similar in cost, for the BBB a USB hub must be added, for the RPI a CAN controller.

The BBB has 3 clear advantages over the RPI for this application:
* The onboard 4GB eMMC flash is as fast as a class 10 SD card. So the BBB is fast out of the box. And better matches the CCGX, which also has onboard flash.
* The BBB has an onboard-PMIC IC, that makes some kind of UPS function not too difficult to implement. 
* 4x UART

Special care must be taken to avoid problems when loosing power and/or LAN. 
The BBB sports 2 PRU's, that are like seperate 32bit µC's that can be used for real-time control.:
[PRU's](http://www.element14.com/community/community/designcenter/single-board-computers/next-gen_beaglebone/blog/2013/05/22/bbb--working-with-the-pru-icssprussv2)

**Comparison table**

|Feature|BeagleBone Black|RPI 2+|ODROID-C2|
|-----|------------------------|-----|-----|
|**USB**|1USB (Hub needed $2.50?)|4USB  (Internal hub, LAN9514)|4USB (Internal hub, GL852)| 
|**Storage**|Onboard storage 4GB flash. eMMC flash is as fast as class 10 SD cards. Also microSD|No, only SD card.|Onboard EMMC and microSD slot (simultaneous use possible)|
|**UART**|4 freely available UARTS and 1 for console. CAN bus on SOC. Performance should be way better that an external SPI CAN. Needs transceiver just as with Rpi.|1 uart Raspbian supports MCP2515 CAN controller ($1.40@ 100pcs)| 2 UART freely available via GPIO header, 1 additional UART for console |
|**LAN**|100Mbit LAN|100Mbit LAN|1000Mbit LAN|
|**GPIO**|65 GPIO|40GPIO|40GPIO|
|**Open-source**|Open source hardware|Proprietary hardware, even the Broadcomm SOC|Schematics/datasheet available|
|**Power consumption**|Lower when idle (300...500mA)|Comparable at load (500mA). Model A only 150mA| ? |
|**Quantity sold**|0.25mln pcs sold| 6mln pcs sold (all models)| ? |
|**RAM**|512MB RAM| 1GB RAM| 2GB RAM|
|**GPIO Expansion**|over 100 “capes” available (DCAN, RS485, USB.) Not all open source.| Only a few pretty useless add-on “Hats”|Please note that pins #37, #38 and #40 are not compatible with Raspberry Pi B+ 40pin header.| 
|**LCD**|(touch) LCD Addon available"| (touch) LCD Addon available"| ? |
|**Price**|$55| $42| $40 |
|**VE.bus**|VE.bus via MKIII (like CCGX) (Needs UART)|VE.bus via MKIII (like CCGX)| ? |
|**PMIC**|Internal PMIC can handle safe shutdown in case of power failure. Prevention of Flash corruption should be done in the file system|Will corrupt SD card in case of power failure. Needs to be solved in File system| Yes |
|**Additional µC**|2 PRU’s (µC's for real time applications)| none| ? |
|**RTC battery**|No|No|Yes|
|**Datasheet**|available|No datasheet for the broadcomm BCM2836 |available|

**Future proof?**
AM3359 EOL?

From the forum:
> 
BeagleBone Black at this point has no processor future due to TI's dead end road map.
We are working on the BeagleBoard-X15 which is the next product to come out. Due to the form factor of the BBB, it cannot support the AM5728 processor. The BBB is just too small, but it does fit in the Altoids box.
Gerald

The AM335x was introduced 2010, so until >2020. Device status is “active”

_It is unclear_ if TI still actively pushes support for the Sitara chips.

**Other issues**

Beaglebone USB hotplugging: didn’t work  in 2013, not 100% if it does now. 
The BeagleBone has a seperate connector (J1) for the debugger console. And UART3 wich is TX only. So UARTS 1,2,4,5 can be used all 4, which is great: 3x VE.Direct and 1x VE.Bus,  

**Any other SBC’s?**

Pandaboard, UDOO, MinnowBoard, BeagleBoard-X15, all too expensive >$75, Or (appear to) lack maturity, such as the Banana Pi,/Pro.

2016-06-10: added some more intesting boards:
  - [vibe](http://www.yantrr.com/products/vibe-iot) and [vibe2](http://www.yantrr.com/vibe2) Indian company making a AM335x Sitara ARM Cortex-A8 processor based board with lots of IO, including 2G /3G (!) etc.
  - [C.H.I.P.](https://getchip.com/pages/chip) -> Allwinned based 9 USD board including Wifi and BLE.
  - http://www.phytec.de/produkte/single-board-computer/standard-sbc/
  - [Orange Pi PC](http://www.orangepi.org/orangepipc/) -> AllWinner based
  - [ODROID-C2](http://www.hardkernel.com/main/products/prdt_info.php) -> Atmel S905 based

