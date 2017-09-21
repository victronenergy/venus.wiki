A list of available D-Bus paths published by the various services. This list is probably not complete, in case you miss something you need, welcome to figure it out (ie. login to a device, and run [dbus -y](https://github.com/victronenergy/venus/wiki/commandline-introduction#working-with-d-bus) ), and then add it here.

And, besides dbus -y, see also the Modbus-TCP excelsheet, available on our website. It also contains lots of details.

Notes
- not all paths are available for each type of device. For example a PV Inverter: in case the data on the D-Bus comes from an ethernet connected Fronius, there will be a Fronius device type on the D-Bus. But in case the PV Inverter is actually a Carlo Gavazzi energy meter configured to be measuring a PV Inverter, there is no Fronius Status code (of course).
- SI units are used for all measurements, with these exceptions: Energy is in kWh and temperature is in degrees Celsius.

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
See [here](https://www.victronenergy.com/live/open_source:ccgx:d-bus#object-paths) for details of the generic paths, as well as general specification of Venus D-Bus usage.

## PV Inverters
```
com.victronenergy.pvinverter

/Ac/Energy/Forward     <- kWh  - Total produced energy over all phases
/Ac/Current            <- A AC - Total current of all phases
/Ac/Power              <- W    - Total power of all phases, preferably real power
/Ac/Voltage            <- V AC - Deprecated.
/Ac/L1/Current         <- A AC
/Ac/L1/Energy/Forward  <- kWh
/Ac/L1/Power           <- W
/Ac/L1/Voltage         <- V AC
/Ac/L2/*               <- same as L1
/Ac/L3/*               <- same as L1

/Ac/MaxPower           <- Max rated power (in Watts) of the inverter
/Ac/PowerLimit         <- Used by the Fronius Zero-feedin feature, see ESS manual. Unit is in Watts.

/ErrorCode             <- 0=No Error
/FroniusDeviceType     <- Fronius specific product id list
/Position              <- 0=AC input 1; 1=AC output; 2=AC input 2
/StatusCode            <- 0=Startup 0; 1=Startup 1; 2=Startup 2; 3=Startup 3; 4=Startup 4; 5=Startup 5; 6=Startup 6; 7=Running; 8=Standby; 9=Boot loading; 10=Error
```

## Grid meters
```
com.victronenergy.grid

/Ac/Energy/Forward     <- kWh  - bought energy (total of all phases)
/Ac/Energy/Reverse     <- kWh  - sold energy (total of all phases)
/Ac/Current            <- A AC - total of all phases
/Ac/Power              <- W    - total of all phases, preferably real power
/Ac/Voltage            <- V AC - Deprecated.

/Ac/L1/Current         <- A AC
/Ac/L1/Energy/Forward  <- kWh  - bought
/Ac/L1/Energy/Reverse  <- kWh  - sold
/Ac/L1/Power           <- W
/Ac/L1/Voltage         <- V AC
/Ac/L2/*               <- same as L1
/Ac/L3/*               <- same as L1
/DeviceType
/ErrorCode
```

## Tank levels & temperatures
See https://github.com/victronenergy/dbus-adc/blob/master/README.md#dbus-paths