|UARTS||
|-------| -------|
|Debugging Console|UART0|
|VE.Direct1|UART2|
|VE.Direct2|UART4|
|VE.Bus|UART5 (with MKIII µC)|
|UART3 (=TX only)|conflicts with SPI_1 CS1|

|CAN bus||
|----|---|
|VE.Can|CAN1|
|CAN-BUS| CAN0 (To communicate with the LG Chem battery, using the SMA CAN bus)|
(Bus driver: SN65HVD1050 (MPPT, CCGX...))

|RTC||
|----|---|
|Maxim DS1347| 	SPI_1| 
* (I2C is not available, conflicts with either CAN0, CAN1, or UART2) 
* No ON-chip NVRAM needed.

# USB 
There’s only 1 USB port on the BBB. 
Use an external 3rd party USB hub. Users that need only 1 port don’t need the HUB. Could be powered from out cape, if it our cape’s DC/DC converter is sufficiently powerful. (So e.g.  5V 2.5A)
Power needed for e.g. 3G modem, MKIII, GPS, Wifi, Bluetooth. 



 


