A list of available D-Bus paths published by the various services. This list is probably not complete, in case you miss something you need, welcome to figure it out (ie. login to a device, and run [dbus -y](https://github.com/victronenergy/venus/wiki/commandline-introduction#working-with-d-bus) ), and then add it here.

And, besides dbus -y, see also the Modbus-TCP excelsheet, available on our website. It also contains lots of details.

Note that not all paths are available for each type of device. For example a PV Inverter: in case its a directly connected Fronius, you'll see status code and Fronius device type on the D-Bus. But in case the PV Inverter is actually a Carlo Gavazzi energy meter, which is configured to be measuring a PV Inverter, there is (obviously) no Fronius Status code.

## Generic paths
```
/ProductName
/CustomName
/Mgmt/Connection
/Mgmt/ProcessName
/Mgmt/ProcessVersion
/Connected
/DeviceInstance
/ProductId
/Serial
```
See [here](https://www.victronenergy.com/live/open_source:ccgx:d-bus#object-paths) for details.

## PV Inverters
```
com.victronenergy.pvinverter

/Ac/Current            <- Total current of all phases
/Ac/Energy/Forward     <- Total produced energy over all phases
/Ac/Power              <- Total power of all phases
/Ac/Voltage            <- A voltage, deprecated.
/Ac/L1/Current         
/Ac/L1/Energy/Forward  
/Ac/L1/Power           
/Ac/L1/Voltage         
/Ac/L2/*               <- same as L1
/Ac/L3/*               <- same as L1

/Ac/MaxPower           <- Max rated power of the inverter
/Ac/PowerLimit         <- Used by the Fronius Zero-feedin feature, see ESS manual

/ErrorCode             <- 0=No Error
/FroniusDeviceType     <- Fronius specific product id list
/Position              <- 0=AC input 1; 1=AC output; 2=AC input 2
/StatusCode            <- 0=Startup 0; 1=Startup 1; 2=Startup 2; 3=Startup 3; 4=Startup 4; 5=Startup 5; 6=Startup 6; 7=Running; 8=Standby; 9=Boot loading; 10=Error
```

## Grid meters
```
com.victronenergy.grid

/Ac/Energy/Forward       <- bought energy
/Ac/Energy/Reverse       <- sold energy
/Ac/Current
/Ac/Power
/Ac/Voltage

/Ac/L1/Current
/Ac/L1/Energy/Forward
/Ac/L1/Energy/Reverse
/Ac/L1/Power
/Ac/L1/Voltage
/Ac/L2/*                 <- same as L1
/Ac/L3/*                 <- same as L1
/DeviceType
/ErrorCode
```

## Tank levels & temperatures
See https://github.com/victronenergy/dbus-adc/blob/master/README.md#dbus-paths