TODO WRITE A FEW LINES WHY YOU'D WANT THIS.

This page describes how you can set up an OpenVPN client on VenusOS. It assumes you are familiar with OpenVPN. There are many articles online describing how to set up OpenVPN servers and clients. OpenVPN documentation can be found [here.](https://openvpn.net/community-resources/) 


TODO: THIS INSTALLATION INSTRUCTION WILL BE DIFFERENT ONCE v2.40~35 IS AVAILABLE: BY THEN YOU CAN INSTALL IT USING opkg update & opkg install openvpn command.

TODO: BELOW INSTRUCTION DOESN'T DO ANYTHING TO MAKE THIS SURVIVE A FIRMWRAE UPDATE: FULL ROOTFS WILL BE WIPED. SEE ROOTFS INSTRUCTION FOR HOW TO MAKE SOMETHING THAT SURVIVES A ROOTFS UPDATE.

1. Create a directory on the persistent data volume: `mkdir /data/openvpn`

2. Download the OpenVPN package `openvpn_2.4.3-r0_cortexa7hf-neon-vfpv4.ipk` and place it in `/data/openvpn`

3. Copy / create your OpenVPN client configuration file and place it in `/data/openvpn`

4. Copy and paste the following text into `/data/openvpn/start.sh`
```
#!/bin/bash

INSTALLED=$(opkg list_installed | grep openvpn | wc -l)
CONFIG=[your OpenVPN client configuration file here]

if [ $INSTALLED -eq 0 ]
then
	opkg install /data/openvpn/openvpn_2.4.3-r0_cortexa7hf-neon-vfpv4.ipk
	mkdir /etc/openvpn
fi

if [ ! -h /etc/openvpn/$CONFIG ]; then ln -s /data/openvpn/$CONFIG	/etc/openvpn/$CONFIG; fi
if [ ! -h /etc/default/openvpn ]; then ln -s /data/openvpn/openvpn	/etc/default/openvpn; fi

/etc/init.d/openvpn start
```
5. Edit the script so the CONFIG variable refers to your VPN configuration file.

6. Copy and paste the following text into `/data/openvpn/openvpn`:

```
AUTOSTART="[your OpenVPN client configuration file here]" # Start a VPN tunnel using this config file
STATUSREFRESH=60                                          # Refresh VPN status in /var/run/openvpn.$NAME.status
OPTARGS=""                                                # No additional arguments required
OMIT_SENDSIGS=0                                           # Set this to 1 if you need OpenVPN running after sendsigs
```
7. Edit this file so the AUTOSTART variable refers to your VPN configuration file.

8. Include the following lines in `/data/rcS.local' so the OpenVPN client will start at boot.

```
# Start OpenVPN tunnel
/data/openvpn/start.sh
```
9. Either reboot or run `/data/openvpn/start.sh` to start the OpenVPN client.
