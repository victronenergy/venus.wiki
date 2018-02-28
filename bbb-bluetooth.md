Some tips & tricks when working on ble.

bluez5 & hci tools are all installed on Venus since a while. As is dbus-ble-networking.

## Command-line
```
# start the driver & make it recognize some device that is not pre-listed
modprobe -v btusb
echo "0b05 17cb" >> /sys/bus/usb/drivers/btusb/new_id

# see list of devices
hciconfig 
hci0:	Type: BR/EDR  Bus: USB
	BD Address: 5C:F3:70:75:03:8B  ACL MTU: 1021:8  SCO MTU: 64:1
	DOWN 
	RX bytes:467 acl:0 sco:0 events:18 errors:0

# enable the device
hciconfig hci0 up

# show list of available devices (only works after hciconfig hciX up)
hcitool dev

# show ble scan output - continuously
hcitool -i hci0 lescan --duplicates
```

## dbus-ble-networking

See https://github.com/victronenergy/dbus-ble-networking.