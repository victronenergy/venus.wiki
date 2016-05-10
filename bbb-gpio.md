TI gpio driver documentation is [here](http://processors.wiki.ti.com/index.php/Linux_PSP_GPIO_Driver_Guide)

io access is implemented in the kernel as sysfs control: /sys/class/gpio

Pinning:

| Name            | Cape Pin | TI AM355x PIN |
|-----------------|----------|---------------|
| Relay 1         | P8.10    | GPIO 2_4      |
| Relay 2         | P8.8     | GPIO 2_3      |
| Pulse counter 0 | P8.16    | GPIO 1_14     |
| Pulse counter 1 | P8.22    | GPIO 1_5      |
| Pulse counter 2 | P8.24    | GPIO 1_1      |
| Pulse counter 3 | P8.18    | GPIO 2_1      |
| Pulse counter 4 | P8.20    | GPIO 1_31     |

