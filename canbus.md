## Introduction

The main canbus driver in the Linux world is Socketcan. Which is the one we use in Venus. Userland applications such as our VE.Can driver (`vecan-dbus`) as well as firmware update commandline executables all connect to the socketcan driver. For details on socketcan, read [here](https://www.kernel.org/doc/Documentation/networking/can.txt).

For our GX devices, we use two types of canbus hardware: controllers native in the System on Chip (SoC), and external can controllers, connected to the SoC over serial port, on a real uart or over USB; and then we use [the slcan driver](https://github.com/torvalds/linux/commits/master/drivers/net/can/slcan.c).

On the userland side, there are various services & commandline executables used:

- vecan_dbus: the VE.Can driver; used for NMEA2000 & VE.Can.
- canbms-bms: the driver for canbus-bms-es like BYD, Pylon & Freedomwon.
- vup: commandline firmware updating; its used by the VRM Remote Firmware feature.

All of it is managed by the gui: depending on what baudrate & profile chosen by the user, the gui executable will start the right driver against the right can-interface(s); as well as set the proper baudrate on that interface.

Setting the baudrate is done by calling the [can-set-rate script](https://github.com/victronenergy/meta-victronenergy/blob/master/meta-venus/recipes-connectivity/can-utils/files/can-set-rate).

For slcan, there is some further magic in udev. And then there are the /etc/venus/canbus_ports* configuration files.

## Debugging

Here is a few examples for how to see details on available interfaces (look for can0 and can1):
```
$ ip link show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: eth0: <BROADCAST,MULTICAST,DYNAMIC,UP,LOWER_UP> mtu 1450 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 02:81:48:ff:08:12 brd ff:ff:ff:ff:ff:ff
3: wifi0: <NO-CARRIER,BROADCAST,MULTICAST,DYNAMIC,UP> mtu 1450 qdisc mq state DOWN mode DORMANT group default qlen 1000
    link/ether 0c:9a:42:3b:d2:45 brd ff:ff:ff:ff:ff:ff
4: ap0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 0e:9a:42:3b:d2:45 brd ff:ff:ff:ff:ff:ff
5: can0: <NOARP,UP,LOWER_UP,ECHO> mtu 16 qdisc pfifo_fast state UNKNOWN mode DEFAULT group default qlen 10
    link/can 
6: ll-eth0@eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether ae:6e:c2:3e:a3:0b brd ff:ff:ff:ff:ff:ff
7: can1: <NOARP,UP,LOWER_UP> mtu 16 qdisc pfifo_fast state UNKNOWN mode DEFAULT group default qlen 10
    link/can 
```


This command shows the details of a canbus. Note that not all info might be meaningfull: not all drivers perse support or fields:
```
$ ip -details -statistics link show can0
5: can0: <NOARP,UP,LOWER_UP,ECHO> mtu 16 qdisc pfifo_fast state UNKNOWN mode DEFAULT group default qlen 10
    link/can  promiscuity 0 
    can state ERROR-ACTIVE restart-ms 100 
	  bitrate 250000 sample-point 0.875 
	  tq 250 prop-seg 6 phase-seg1 7 phase-seg2 2 sjw 1
	  kvaser_usb: tseg1 1..16 tseg2 1..8 sjw 1..4 brp 1..64 brp-inc 1
	  clock 8000000
	  re-started bus-errors arbit-lost error-warn error-pass bus-off
	  1          0          0          0          0          0         numtxqueues 1 numrxqueues 1 gso_max_size 65536 gso_max_segs 65535 
    RX: bytes  packets  errors  dropped overrun mcast   
    1021893    127741   0       7       0       0       
    TX: bytes  packets  errors  dropped carrier collsns 
    117056     16067    0       0       0       0       
```

```
root@nanopi:/sys/class/net/can1# grep '.*' ./statistics/*
./statistics/collisions:0
./statistics/multicast:0
./statistics/rx_bytes:861984
./statistics/rx_compressed:0
./statistics/rx_crc_errors:0
./statistics/rx_dropped:0
./statistics/rx_errors:0
./statistics/rx_fifo_errors:0
./statistics/rx_frame_errors:0
./statistics/rx_length_errors:0
./statistics/rx_missed_errors:0
./statistics/rx_nohandler:0
./statistics/rx_over_errors:0
./statistics/rx_packets:109058
./statistics/tx_aborted_errors:0
./statistics/tx_bytes:351
./statistics/tx_carrier_errors:0
./statistics/tx_compressed:0
./statistics/tx_dropped:0
./statistics/tx_errors:0
./statistics/tx_fifo_errors:0
./statistics/tx_heartbeat_errors:0
./statistics/tx_packets:62
./statistics/tx_window_errors:0
```