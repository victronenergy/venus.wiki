TI gpio driver is [here](http://processors.wiki.ti.com/index.php/Linux_PSP_GPIO_Driver_Guide)

io access is implemented in the kernel as sysfs control: /sys/class/gpio

Pinning:

| Name    | Cape Pin | TI AM355x PIN |
|---------|----------|---------------|
| Relay 1 | P8.10    | GPIO 2_4      |
| Relay 2 | P8.8     | GPIO 2_3      |

