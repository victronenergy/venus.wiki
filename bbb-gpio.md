TI gpio driver documentation is [here](http://processors.wiki.ti.com/index.php/Linux_PSP_GPIO_Driver_Guide)

io access is implemented in the kernel as sysfs control: /sys/class/gpio

Pinning:

| Name                | Cape Pin | TI AM355x PIN | Linux GPIO | Remark |
|---------------------|----------|---------------|------------|--------|
| Relay 1             | P8.10    | GPIO 2_4      | 68         |        |
| Relay 2             | P8.8     | GPIO 2_3      | 67         |        |
|                     |          |               |            |        |
| Pulse counter 0     | P8.16    | GPIO 1_14     | 46         |        |
| Pulse counter 1     | P8.22    | GPIO 1_5      | 37         |        |
| Pulse counter 2     | P8.24    | GPIO 1_1      | 33         |        |
| Pulse counter 3     | P8.18    | GPIO 2_1      | 65         |        |
| Pulse counter 4     | P8.20    | GPIO 1_31     | 63         |        |
|                     |          |               |            |        |
| MK3_RST             | P8.39    | GPIO 2_12     | 76         |        |
| MK3_PWR             | P8.41    | GPIO 2_10     | 74         |        |
| VE.Bus Standby      | P8.43    | GPIO 2_8      | 72         |        |
| PROV_MK3_BRK        | P8.45    | GPIO 2_6      | 70         |        |
| VE.Bus Panel detect | P8.44    | GPIO 2_9      | 73         |        |
|                     |          |               |            |        |
| Buzzer              | P9.14    | GPIO1_18/PWMA |            |        |

Example of toggling relay 1 from the command line:
```
echo 68 > /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio68/direction
echo 1 > /sys/class/gpio/gpio68/value
echo 0 > /sys/class/gpio/gpio68/value
```

And finally unexport the gpio pin to release it back to driver control in case you'd want that:
```
echo 68 > /sys/class/gpio/unexport
```