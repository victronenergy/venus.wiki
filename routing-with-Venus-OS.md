By default the access point on GX devices is intended to connect to device itself, not to act as a router. That doesn't mean it can't route though, but it is simply not officially supported. So here we go, at your own risk...

# To set it up once

Make the rootfs writable and resize it
`/opt/victronenergy/swupdate-scripts/resize2fs.sh`

### Enable ip forwarding (<b>replace wifi0 with the interface you want to forward to</b>):
```
sysctl net.ipv4.ip_forward=1
iptables -A FORWARD -i ap0 -o wifi0 -j ACCEPT
iptables -A FORWARD -i wlan0 -o ap0 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
iptables -t nat -A POSTROUTING -o wifi0 -j MASQUERADE
```

### Enable DNS request on the access point
`nano /etc/dnsmasq.ap.conf`<BR>
change the no-resolve line to #no-resolve<BR>
add resolv-file=/run/resolv.conf<BR>
Save and then run: `/etc/init.d/dnsmasq.ap restart`

