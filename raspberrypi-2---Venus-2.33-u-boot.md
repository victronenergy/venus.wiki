```
U-Boot 2017.09-venus (Jul 14 2019 - 21:11:42 +0000)

DRAM:  948 MiB
RPI 3 Model B (0xa02082)
MMC:   sdhci@7e300000: 0
reading uboot.env
In:    serial
Out:   serial
Err:   serial
Net:   No ethernet found.
starting USB...
USB0:   Core Release: 2.80a
scanning bus 0 for devices... 3 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot:  0
U-Boot> printenv
board_name=3 Model B
board_rev=0x8
board_rev_scheme=1
board_revision=0xA02082
bootcmd=run setroot; if run loadimage; then run mmcargs; bootz ${kernel_addr_r} - ${fdt_addr_r}; fi;
bootdelay=3
bootfile=/boot/zImage
bootpart=0:2
console=ttyAMA0,115200n8
ethaddr=b8:27:eb:43:6d:af
fdt_addr=100
fdt_addr_r=0x00000100
fdtcontroladdr=3b3af8b0
fdtfile=bcm2837-rpi-3-b.dtb
kernel_addr_r=0x01000000
loadimage=ext2load mmc ${bootpart} ${kernel_addr_r} ${bootfile}
mmcargs=fdt addr $fdt_addr_r; fdt get value origbootargs /chosen bootargs; setenv bootargs "${origbootargs} console=${console} ${optargs} root=${mmcroot} ro rootfstype=${mmcrootfstype} quiet"
mmcroot=/dev/mmcblk0p2
mmcrootfstype=ext4 rootwait
optargs=consoleblank=0 dwc_otg.lpm_enable=0 elevator=deadline
preboot=usb start
serial#=0000000050436daf
setroot=if test "${version}" = 2; then setenv bootpart 0:3; setenv mmcroot /dev/mmcblk0p3; fi
stderr=serial,lcd
stdin=serial,usbkbd
stdout=serial,lcd
usbethaddr=b8:27:eb:43:6d:af

Environment size: 1035/16380 bytes
```

```
Kernel image @ 0x1000000 [ 0x000000 - 0x4668f0 ]
## Flattened Device Tree blob at 00000100
   Booting using the fdt blob at 0x000100
   reserving fdt memory region: addr=0 size=1000
   Loading Device Tree to 3af55000, end 3af5ca15 ... OK
```
Note that it relocates the device tree...

This boots fine:
```  setenv fdt_high 3000000```