## Intro
Every once and a while I get a question similar to 'Hi, I have the idea to read data from sensors such and such (for example tank senders) and I want to show that information on a CCGX, how can I do that?', or 'Hi, how can I make the CCGX read data from my ModbusTCP enabled generator?'.

On this page I'll give points on where to start with that.

Please feel welcome improve this text to make it easier to understand for a newcomer! Writing these types of explanations while head deep inside is not so easy.

For questions, use the [mailing list](https://groups.google.com/forum/#!forum/victron-dev-venus).

Note that this page refers to Venus devices in General, not only the CCGX or Venus GX.

- [Whats involved](#whats-involved)
- Details of step 2, the bridge
- [Claiming tty or usbtty ports](#claiming-tty-or-usbtty-ports)
- [Stability - exceptions handling](#stability---exceptions-handling)

## Whats involved
To show the data on the gui, it first needs to be made available on the D-Bus. D-Bus is the internal databus within Venus. The drivers publish their information on it, and the gui, and also the ModbusTCP bridge for example, take the data from it. Or send messages back on it when you for example change a setting in the device. A schematic overview is given [here](https://www.victronenergy.com/live/open_source:ccgx:start), the specs of how we use D-Bus are [here](https://www.victronenergy.com/live/open_source:ccgx:d-bus), and a list of parameters on D-Bus is here: [[dbus]].

So, with that in mind, adding a new sensor (for example a tank sender) or reading a new device (for example a generator) involves the following steps:

1. Choose a protocol: uart (the VE.Direct ports), tcp/ip, canbus, bluetooth, rs485 (requires a usb-rs485 converter) or any other use of usb.
2. Implement a process that interfaces between the comm port and publishes the data on the D-Bus: the bridge
3. Modify the GUI, adding pages for the new data
4. Modify vrmlogger & the vrmportal, to make the new data available on the [VRM Portal](https://vrm.victronenergy.com)
5. Modify dbus-modbustcp, to make the new data available on ModbusTCP. See github.com/victronenergy/dbus-modbustcp project, especially attributes.csv.

If you use a protocol/message set that is already supported by one of the many existing bridges, then steps 2 and beyond won't be necessary.

Similarly, if you do need to implement a bridge, but its for data set that is already supported by the gui, then steps 3 and beyond won't be necessary. And example for this would be a tank sensor that sends its data via the VE.Direct ports (effectively they are galvanically isolated uarts): we already have tank sensor data within Venus. Its data coming from the built-in ports in the Venus GX, see dbus-adc bridge process](https://github.com/victronenergy/dbus-adc) for sources. And also we have tank sensor data coming in via canbus, which is in NMEA2000 format. The sources for that bridge are not publicly available.

## Details of step 2, the bridge

tbd  ..

- different languages can be used (ie c, cpp, python), and we have D-Bus drivers for them available.
- A trick to do this with a minimal software effort is to use the dbus-dummy service Python scripts: make a dbus-dummyservice containing the dbus service name as well as paths you need, make all paths writable from the outside. Then from your external device, which could be a PLC in this case, write to the Venus device with ModbusTCP. For existing data sets, no changes to the pmodbus mapping list](https://github.com/victronenergy/dbus_modbustcp/blob/master/attributes.csv) in Venus would be necessary.
- look at existing bridges. For existing data (ie tanks, solar chargers, generators, etc), make sure that the paths exported to D-Bus by your bridge exactly replicate the existing ones. To go back to the tank sensor example, see the [readme of dbus-adc](https://github.com/victronenergy/dbus-adc#dbus-paths) for how that should be.
- for something new, stick to the [Venus D-Bus API definition](https://www.victronenergy.com/live/open_source:ccgx:d-bus), and also discuss the names of D-Bus paths etcetera with us.
- in case there are settings that cannot be stored on the sensor itself, see [localsettings](https://github.com/victronenergy/localsettings) for storing them in Venus.
- for automatically running your new software at startup & not losing it after an update of Venus, see [here](https://www.victronenergy.com/live/ccgx:root_access) and [here](https://github.com/victronenergy/venus/issues/169).

## Claiming tty or usbtty ports

The service that's messing up your port is the so-called `serial-starter`. To fix it, you either need to make the serial-starter skip that port, or, add your service to it:

1. determine the device Id of your serial cable: `udevadm info --query=property --name="/dev/ttyUSBx" | sed -n "s/^ID_MODEL=//p"`
2. add/modify a line in `/etc/udev/rules.d/serial-starter.rules` that maps the Id to a device class. You can reuse an existing id and/or device class, or create new ones.
3. add/modify a line in `/etc/venus/serial-starter.conf` that maps your device class to your driver (name of driver directory in `/service`). If you want serial starter to ignore that port, use `ignore` as driver name.

More info here:
https://github.com/victronenergy/venus/wiki/commandline-introduction#serial-port--serial-starter

## Stability - exceptions handling

Once officially implemented and added to Venus, the process will be managed by [daemontools](https://cr.yp.to/daemontools.html). And in some cases (when it involves a tty) also under the serial-starter.

Which means: don't code too defensively. Don't try to recover from an unrecoverable error situation. Instead, keep the code clean, make sure it exists and let the baby-sitters (daemontools & serial-starter) take care of you.

Do make sure the code does not hang in a weird state.

In more detail:
- when the tty disappears: just exit. serial-start restart the driver in case the tty comes back.
- when whatever strange thing happens: just exit. daemontools will fix that, and provide for a clean start.
- when the dbus disappears: doesn't matter what will happen: Venus will reboot anyway in such case. No need to add code to properly exit in such case; and most probably your code will crash anyway. Disappearing dbus-es is not an use case.

#### Notes for Python

- without proper precautions, a thread can crash without taking down the full process with it: not good, a complete crash is better. See `daemon=True`, for Python.
- when you use `gobject.timeout_add`, then the callback you specify must return `True` if it wants to be rescheduled. But if there is an exception in that callback that is not handled, the callback is not rescheduled. The main thread continues running though; leaving the program hanging. We have [exit_on_error()](https://github.com/victronenergy/velib_python/blob/master/ve_utils.py) for that.