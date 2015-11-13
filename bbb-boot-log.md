	U-Boot SPL 2015.07-venus (Nov 08 2015 - 11:45:51)
	reading u-boot.img
	reading u-boot.img


	U-Boot 2015.07-venus (Nov 08 2015 - 11:45:51 -0500)

		   Watchdog enabled
	I2C:   ready
	DRAM:  512 MiB
	MMC:   OMAP SD/MMC: 0, OMAP SD/MMC: 1
	*** Warning - bad CRC, using default environment

	Net:   <ethaddr> not set. Validating first E-fuse MAC
	cpsw, usb_ether
	Hit any key to stop autoboot:  0
	Card did not respond to voltage select!
	Card did not respond to voltage select!
	switch to partitions #0, OK
	mmc1(part 0) is current device
	SD/MMC found on device 1
	reading boot.scr
	** Unable to read file boot.scr **
	reading uEnv.txt
	909 bytes read in 4 ms (221.7 KiB/s)
	Loaded environment from uEnv.txt
	Importing environment from mmc ...
	Running uenvcmd ...
	30372 bytes read in 52 ms (570.3 KiB/s)
	Loaded bbb-venus.dtb
	3595416 bytes read in 358 ms (9.6 MiB/s)
	Kernel image @ 0x82000000 [ 0x000000 - 0x36dc98 ]
	## Flattened Device Tree blob at 88000000
	   Booting using the fdt blob at 0x88000000
	   Loading Device Tree to 8fff5000, end 8ffff6a3 ... OK

	Starting kernel ...

	[    0.000000] Booting Linux on physical CPU 0x0
	[    0.000000] Linux version 4.1.13-venus (scott@octo) (gcc version 5.2.0 (GCC) ) #1 Fri Nov 13 12:55:16 EST 2015
	[    0.000000] CPU: ARMv7 Processor [413fc082] revision 2 (ARMv7), cr=10c5387d
	[    0.000000] CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache
	[    0.000000] Machine model: TI AM335x BeagleBone Black
	[    0.000000] cma: Reserved 16 MiB at 0x9f000000
	[    0.000000] Memory policy: Data cache writeback
	[    0.000000] CPU: All CPU(s) started in SVC mode.
	[    0.000000] AM335X ES2.1 (sgx neon )
	[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 130048
	[    0.000000] Kernel command line: console=ttyO0,115200n8 consoleblank=0 root=/dev/mmcblk0p2 ro rootfstype=ext4 rootwait
	[    0.000000] PID hash table entries: 2048 (order: 1, 8192 bytes)
	[    0.000000] Dentry cache hash table entries: 65536 (order: 6, 262144 bytes)
	[    0.000000] Inode-cache hash table entries: 32768 (order: 5, 131072 bytes)
	[    0.000000] Memory: 487772K/524288K available (4886K kernel code, 339K rwdata, 1744K rodata, 264K init, 8124K bss, 20132K reserved, 16384K cma-reserved, 0K highmem)
	[    0.000000] Virtual kernel memory layout:
	[    0.000000]     vector  : 0xffff0000 - 0xffff1000   (   4 kB)
	[    0.000000]     fixmap  : 0xffc00000 - 0xfff00000   (3072 kB)
	[    0.000000]     vmalloc : 0xe0800000 - 0xff000000   ( 488 MB)
	[    0.000000]     lowmem  : 0xc0000000 - 0xe0000000   ( 512 MB)
	[    0.000000]     pkmap   : 0xbfe00000 - 0xc0000000   (   2 MB)
	[    0.000000]     modules : 0xbf000000 - 0xbfe00000   (  14 MB)
	[    0.000000]       .text : 0xc0008000 - 0xc0681dc0   (6632 kB)
	[    0.000000]       .init : 0xc0682000 - 0xc06c4000   ( 264 kB)
	[    0.000000]       .data : 0xc06c4000 - 0xc0718fd8   ( 340 kB)
	[    0.000000]        .bss : 0xc0718fd8 - 0xc0f080a8   (8125 kB)
	[    0.000000] Running RCU self tests
	[    0.000000] NR_IRQS:16 nr_irqs:16 16
	[    0.000000] IRQ: Found an INTC at 0xfa200000 (revision 5.0) with 128 interrupts
	[    0.000000] OMAP clockevent source: timer2 at 24000000 Hz
	[    0.000014] sched_clock: 32 bits at 24MHz, resolution 41ns, wraps every 89478484971ns
	[    0.000035] clocksource timer1: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 79635851949 ns
	[    0.000076] OMAP clocksource: timer1 at 24000000 Hz
	[    0.000736] Console: colour dummy device 80x30
	[    0.000788] Lock dependency validator: Copyright (c) 2006 Red Hat, Inc., Ingo Molnar
	[    0.000795] ... MAX_LOCKDEP_SUBCLASSES:  8
	[    0.000802] ... MAX_LOCK_DEPTH:          48
	[    0.000807] ... MAX_LOCKDEP_KEYS:        8191
	[    0.000813] ... CLASSHASH_SIZE:          4096
	[    0.000819] ... MAX_LOCKDEP_ENTRIES:     32768
	[    0.000825] ... MAX_LOCKDEP_CHAINS:      65536
	[    0.000830] ... CHAINHASH_SIZE:          32768
	[    0.000836]  memory used by lock dependency info: 5167 kB
	[    0.000843]  per task-struct memory footprint: 1152 bytes
	[    0.000863] Calibrating delay loop... 996.14 BogoMIPS (lpj=4980736)
	[    0.078949] pid_max: default: 32768 minimum: 301
	[    0.079153] Mount-cache hash table entries: 1024 (order: 0, 4096 bytes)
	[    0.079165] Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes)
	[    0.081397] CPU: Testing write buffer coherency: ok
	[    0.082586] Setting up static identity map for 0x80008200 - 0x80008258
	[    0.086599] devtmpfs: initialized
	[    0.111585] VFP support v0.3: implementor 41 architecture 3 part 30 variant c rev 3
	[    0.148669] omap_hwmod: tptc0 using broken dt data from edma
	[    0.149123] omap_hwmod: tptc1 using broken dt data from edma
	[    0.149532] omap_hwmod: tptc2 using broken dt data from edma
	[    0.157490] omap_hwmod: debugss: _wait_target_disable failed
	[    0.212522] clocksource jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
	[    0.215002] pinctrl core: initialized pinctrl subsystem
	[    0.219728] NET: Registered protocol family 16
	[    0.226806] DMA: preallocated 256 KiB pool for atomic coherent allocations
	[    0.229689] cpuidle: using governor ladder
	[    0.229726] cpuidle: using governor menu
	[    0.237116] OMAP GPIO hardware version 0.1
	[    0.254269] No ATAGs?
	[    0.254299] hw-breakpoint: debug architecture 0x4 unsupported.
	[    0.324959] edma-dma-engine edma-dma-engine.0: TI EDMA DMA engine driver
	[    0.329504] usbcore: registered new interface driver usbfs
	[    0.329669] usbcore: registered new interface driver hub
	[    0.329820] usbcore: registered new device driver usb
	[    0.330718] omap_i2c 44e0b000.i2c: could not find pctldev for node /ocp/l4_wkup@44c00000/scm@210000/pinmux@800/pinmux_i2c0_pins, deferring probe
	[    0.334097] Switched to clocksource timer1
	[    0.472711] NET: Registered protocol family 2
	[    0.474506] TCP established hash table entries: 4096 (order: 2, 16384 bytes)
	[    0.474672] TCP bind hash table entries: 4096 (order: 5, 147456 bytes)
	[    0.475868] TCP: Hash tables configured (established 4096 bind 4096)
	[    0.476046] UDP hash table entries: 256 (order: 2, 20480 bytes)
	[    0.476218] UDP-Lite hash table entries: 256 (order: 2, 20480 bytes)
	[    0.476970] NET: Registered protocol family 1
	[    0.478373] CPU PMU: Failed to parse /pmu/interrupt-affinity[0]
	[    0.478442] hw perfevents: enabled with armv7_cortex_a8 PMU driver, 5 counters available
	[    0.482124] futex hash table entries: 256 (order: 1, 11264 bytes)
	[    0.491023] VFS: Disk quotas dquot_6.6.0
	[    0.491126] VFS: Dquot-cache hash table entries: 1024 (order 0, 4096 bytes)
	[    0.496983] io scheduler noop registered
	[    0.497013] io scheduler deadline registered
	[    0.497050] io scheduler cfq registered (default)
	[    0.500227] pinctrl-single 44e10800.pinmux: 142 pins at pa f9e10800 size 568
	[    0.503691] Serial: 8250/16550 driver, 4 ports, IRQ sharing enabled
	[    0.510322] omap_uart 44e09000.serial: no wakeirq for uart0
	[    0.510898] 44e09000.serial: ttyO0 at MMIO 0x44e09000 (irq = 154, base_baud = 3000000) is a OMAP UART0
	[    1.067920] console [ttyO0] enabled
	[    1.074780] omap_uart 48024000.serial: no wakeirq for uart2
	[    1.080922] 48024000.serial: ttyO2 at MMIO 0x48024000 (irq = 155, base_baud = 3000000) is a OMAP UART2
	[    1.092305] omap_uart 481a8000.serial: no wakeirq for uart4
	[    1.098477] 481a8000.serial: ttyO4 at MMIO 0x481a8000 (irq = 156, base_baud = 3000000) is a OMAP UART4
	[    1.109776] omap_uart 481aa000.serial: no wakeirq for uart5
	[    1.115932] 481aa000.serial: ttyO5 at MMIO 0x481aa000 (irq = 157, base_baud = 3000000) is a OMAP UART5
	[    1.128817] omap_rng 48310000.rng: OMAP Random Number Generator ver. 20
	[    1.168208] brd: module loaded
	[    1.189538] loop: module loaded
	[    1.194558] mtdoops: mtd device (mtddev=name/number) must be supplied
	[    1.203942] usbcore: registered new interface driver asix
	[    1.209803] usbcore: registered new interface driver ax88179_178a
	[    1.216336] usbcore: registered new interface driver cdc_ether
	[    1.222603] usbcore: registered new interface driver smsc95xx
	[    1.228765] usbcore: registered new interface driver net1080
	[    1.234824] usbcore: registered new interface driver cdc_subset
	[    1.241133] usbcore: registered new interface driver zaurus
	[    1.247186] usbcore: registered new interface driver cdc_ncm
	[    1.262857] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
	[    1.269804] ehci-omap: OMAP-EHCI Host Controller driver
	[    1.275645] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
	[    1.282354] usbcore: registered new interface driver cdc_wdm
	[    1.288485] usbcore: registered new interface driver usbtest
	[    1.297081] 47401300.usb-phy supply vcc not found, using dummy regulator
	[    1.313408] 47401b00.usb-phy supply vcc not found, using dummy regulator
	[    1.325616] musb-hdrc musb-hdrc.1.auto: MUSB HDRC host driver
	[    1.334860] musb-hdrc musb-hdrc.1.auto: new USB bus registered, assigned bus number 1
	[    1.344934] usb usb1: New USB device found, idVendor=1d6b, idProduct=0002
	[    1.352067] usb usb1: New USB device strings: Mfr=3, Product=2, SerialNumber=1
	[    1.359678] usb usb1: Product: MUSB HDRC host driver
	[    1.364900] usb usb1: Manufacturer: Linux 4.1.13-venus musb-hcd
	[    1.371106] usb usb1: SerialNumber: musb-hdrc.1.auto
	[    1.380426] hub 1-0:1.0: USB hub found
	[    1.385291] hub 1-0:1.0: 1 port detected
	[    1.396108] mousedev: PS/2 mouse device common for all mice
	[    1.405103] i2c /dev entries driver
	[    1.408875] Driver for 1-wire Dallas network protocol.
	[    1.419236] omap_wdt: OMAP Watchdog Timer Rev 0x01: initial timeout 60 sec
	[    1.428745] omap_hsmmc 48060000.mmc: Got CD GPIO
	[    1.517398] ledtrig-cpu: registered to indicate activity on CPUs
	[    1.524316] usbcore: registered new interface driver usbhid
	[    1.530164] usbhid: USB HID core driver
	[    1.535201] oprofile: using arm/armv7
	[    1.539651] Initializing XFRM netlink socket
	[    1.544354] NET: Registered protocol family 17
	[    1.549225] NET: Registered protocol family 15
	[    1.554379] Key type dns_resolver registered
	[    1.559062] omap_voltage_late_init: Voltage driver support not added
	[    1.566715] ThumbEE CPU extension supported.
	[    1.630232] tps65217 0-0024: TPS65217 ID 0xe version 1.2
	[    1.636052] omap_i2c 44e0b000.i2c: bus 0 rev0.11 at 400 kHz
	[    1.642232] mmc1: MAN_BKOPS_EN bit is not set
	[    1.667071] mmc1: new high speed MMC card at address 0001
	[    1.675505] mmcblk0: mmc1:0001 MMC04G 3.65 GiB
	[    1.680751] mmcblk0boot0: mmc1:0001 MMC04G partition 1 1.00 MiB
	[    1.687358] mmcblk0boot1: mmc1:0001 MMC04G partition 2 1.00 MiB
	[    1.698237]  mmcblk0: p1 p2 p3 p4
	[    1.704243] davinci_mdio 4a101000.mdio: davinci mdio revision 1.6
	[    1.710649] davinci_mdio 4a101000.mdio: detected phy mask fffffffe
	[    1.727459] libphy: 4a101000.mdio: probed
	[    1.731682] davinci_mdio 4a101000.mdio: phy[0]: device 4a101000.mdio:00, driver SMSC LAN8710/LAN8720
	[    1.742425] cpsw 4a100000.ethernet: Detected MACID = d0:39:72:18:27:37
	[    1.752167] hctosys: unable to open rtc device (rtc0)
	[    1.818953] EXT4-fs (mmcblk0p2): mounted filesystem with ordered data mode. Opts: (null)
	[    1.827692] VFS: Mounted root (ext4 filesystem) readonly on device 179:2.
	[    1.843229] devtmpfs: mounted
	[    1.846886] Freeing unused kernel memory: 264K (c0682000 - c06c4000)
	INIT: version 2.88 booting
	Starting udev
	[    2.465885] udevd[653]: starting version 182
	[    2.916553] CAN device driver interface
	[    2.948298] c_can_platform 481cc000.can: c_can_platform device registered (regs=fa1cc000, irq=162)
	[    2.959759] c_can_platform 481d0000.can: c_can_platform device registered (regs=fa1d0000, irq=163)
	[    2.987237] can: controller area network core (rev 20120528 abi 9)
	[    2.993887] NET: Registered protocol family 29
	[    3.045954] can: raw protocol (rev 20120528)
	[    3.260700] EXT4-fs (mmcblk0p2): re-mounted. Opts: (null)
	[    3.762070] random: dd urandom read with 25 bits of entropy available
	hwclock: can't open '/dev/misc/rtc': No such file or directory
	Fri Nov 13 18:36:32 UTC 2015
	hwclock: can't open '/dev/misc/rtc': No such file or directory
	INIT: Entering runlevel: 5
	Configuring network interfaces... [    4.681448] net eth0: initializing cpsw version 1.12 (0)
	[    4.689525] net eth0: phy found : id is : 0x7c0f1
	[    4.694611] libphy: PHY 4a101000.mdio:01 not found
	[    4.699639] net eth0: phy 4a101000.mdio:01 not found on slave 1
	udhcpc (v1.23.2) started
	Sending discover...
	[    7.764877] cpsw 4a100000.ethernet eth0: Link is Up - 100Mbps/Full - flow control rx/tx
	Sending discover...
	Sending select for 192.168.10.111...
	Lease of 192.168.10.111 obtained, lease time 43200
	/etc/udhcpc.d/50default: Adding DNS 192.168.10.2
	done.
	Starting OpenBSD Secure Shell server: sshd
	done.
	hwclock: can't open '/dev/misc/rtc': No such file or directory
	Starting syslogd/klogd: done

	Victron Energy v1.30~19 venus /dev/ttyO0

	venus login: root

	root@venus:~# uname -a
	Linux venus 4.1.13-venus #1 Fri Nov 13 12:55:16 EST 2015 armv7l GNU/Linux

	root@venus:~# free
				 total         used         free       shared      buffers
	Mem:        504420        19212       485208          260         1568
	-/+ buffers:              17644       486776
	Swap:            0            0            0

	root@venus:~# lsmod
		Not tainted
	can_raw 6332 0 - Live 0xbf02e000
	can 32105 1 can_raw, Live 0xbf021000
	c_can_platform 6851 0 - Live 0xbf015000
	c_can 9555 1 c_can_platform, Live 0xbf00e000
	can_dev 12145 1 c_can, Live 0xbf000000

	root@venus:~# ifconfig -a
	can0      Link encap:UNSPEC  HWaddr 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00
			  NOARP  MTU:16  Metric:1
			  RX packets:0 errors:0 dropped:0 overruns:0 frame:0
			  TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
			  collisions:0 txqueuelen:10
			  RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
			  Interrupt:162

	can1      Link encap:UNSPEC  HWaddr 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00
			  NOARP  MTU:16  Metric:1
			  RX packets:0 errors:0 dropped:0 overruns:0 frame:0
			  TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
			  collisions:0 txqueuelen:10
			  RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
			  Interrupt:163

	eth0      Link encap:Ethernet  HWaddr D0:39:72:18:27:37
			  inet addr:192.168.10.111  Bcast:192.168.10.255  Mask:255.255.255.0
			  UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
			  RX packets:82 errors:0 dropped:0 overruns:0 frame:0
			  TX packets:2 errors:0 dropped:0 overruns:0 carrier:0
			  collisions:0 txqueuelen:1000
			  RX bytes:16780 (16.3 KiB)  TX bytes:684 (684.0 B)
			  Interrupt:173

	lo        Link encap:Local Loopback
			  inet addr:127.0.0.1  Mask:255.0.0.0
			  UP LOOPBACK RUNNING  MTU:65536  Metric:1
			  RX packets:0 errors:0 dropped:0 overruns:0 frame:0
			  TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
			  collisions:0 txqueuelen:0
			  RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)


	root@venus:~# ls -l /dev/i2c*
	crw-------    1 root     root       89,   0 Jan  1  1970 /dev/i2c-0

	root@venus:~# ls -l /dev/ttyO*
	crw-------    1 root     tty       252,   0 Nov 13 18:40 /dev/ttyO0
	crw-rw----    1 root     dialout   252,   2 Jan  1  1970 /dev/ttyO2
	crw-rw----    1 root     dialout   252,   4 Jan  1  1970 /dev/ttyO4
	crw-rw----    1 root     dialout   252,   5 Jan  1  1970 /dev/ttyO5

    root@venus:~# df -h
    Filesystem                Size      Used Available Use% Mounted on
    /dev/root               487.9M     26.2M    425.9M   6% /
    devtmpfs                238.2M         0    238.2M   0% /dev
    tmpfs                   246.3M    160.0K    246.1M   0% /run
    tmpfs                   246.3M    100.0K    246.2M   0% /var/volatile

    root@venus:~# fdisk -l /dev/mmcblk0
    Disk /dev/mmcblk0: 3.7 GiB, 3925868544 bytes, 7667712 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: dos
    Disk identifier: 0xe3ca9561

    Device         Boot   Start     End Sectors  Size Id Type
    /dev/mmcblk0p1 *        128  131071  130944   64M  c W95 FAT32 (LBA)
    /dev/mmcblk0p2       131072 1179647 1048576  512M 83 Linux
    /dev/mmcblk0p3      1179648 2228223 1048576  512M 83 Linux
    /dev/mmcblk0p4      2228224 7667711 5439488  2.6G 83 Linux
