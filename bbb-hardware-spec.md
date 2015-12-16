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
|CAN-BUS| CAN0 (To communicate with the LG Chem battery for example)|
(Bus driver: SN65HVD1050 (recommend a 3.3V driver instead) (MPPT, CCGX...))

VE.Can bus must/will be isolated, including the power supply for the transceiver. 
An alternative to the ADµM isolators must be found because they are $5,32 each 
Using the ISO1050 with a separate dc/dc will probably be most economic.
BBB will not power any other nodes, other than its own transceiver


### VE.Bus / MKIII
Galvanic isolation.
VE.Bus Panel detect connected to VE.Bus GND
VE.Bus standby/wake_up driven by BBB through optocoupler
MKIII PIC microcontroller powered from BBB cape
MKIII RST driven by BBB
MKIII BRK driven by BBB (Provisional, expected not to be needed in future)


|RTC||
|----|---|
|Microchip MCP79510| 	SPI_1| 
* (I2C is not available, conflicts with either CAN0, CAN1, or UART2) 
* No ON-chip NVRAM needed.

### USB 
There’s only 1 USB port on the BBB. 
Use an external 3rd party USB hub. Users that need only 1 port don’t need the HUB. Could be powered from out cape, if it our cape’s DC/DC converter is sufficiently powerful. (So e.g.  5V 2.5A)
Power needed for e.g. 3G modem, MKIII, GPS, Wifi, Bluetooth. 

### Pulse counters
* 5 pulse counting GPIO inputs. 
* Pump counter For e.g. solar water pumps in Africa
* S0 counter: for kWh, Heating, gas and water metering. 
* S0 is standardized acc. EN 62053-31
* Minimum pulse/pause length is 30ms, so the maximum pulse frequency at 50% duty is about 17Hz


### Tank monitor inputs
* an input for 1 to 3 tank level sensors, e.g. fresh water, waste water, fuel.

### PSU
8-70V power input. Output 5V 1500mA up to 2500mA, depending on posibilities
The BBB needs 1A for the board only + 500mA for the USB port.
To power an external HUB + USB devices an extra 500mA...1A is required. 

The BBB needs a 4.3...5.8V supply on the barrel connector. (=VDD_5V on the expansion headers). 
Rise time from 100mV to 4.3V needs to be <50ms.
The power input is 20V tolerant, but the BBB is not powered outside the VDD range.


### Relay
* 1 user programmable relay, like in the CCGX. 
* Maybe (space for) a second relay.
* Must maintain position during reboot (For example when updating), but must drop when power fails (to avoid unwanted generator starts when power returns)

### LCD
An LCD will not be inluded: the system will only run headless.

### Analog Inputs
Power supply voltage (to be able to monitor the BBB's PSU)
Tank sensors (3x, fresh water, waste water, fuel)
Universal 0..10V sensor input
Temperature (3x, using external LM35 sensors)

--> battery voltages and currents cannot be measured with the BBB. If needed, a BMV can be connected using VE. Direct.

Input protection: the ADC full scale is at 1.8V. The µP ESD diodes will clamp the inputs to the ADC power supply, max 2.1V. Maximum clamping current must be <25mA. 

### Buzzer
Depending on cost and space, a buzzer may be included.

### Cape size
The board would ideally be the same size as the BBB. 

## Enclosure
The BBB control will be housed in a plastic box with sufficient room for cabling.
Housing style will be like our current plastic housings, but with a junction-box base. See picture below. Sizes will match requirements off course.
Connections will be made on the bottom side only through cable gland holes. This will provide at least IP64.   

###Buttons on cape
Not needed, except for reset which doesn’t take up a GPIO.

### BBB hardware variants
Seeedsudio's BeagleBone Green has no HDMI, and is therefore about $10 cheaper
The BB Green has 2 Grove connectors: one is on UART2, so takes out a VE.Direct port if wanted. 
The other Grove connector uses I2C2, so it can be used instead of the secondary CAN bus.


