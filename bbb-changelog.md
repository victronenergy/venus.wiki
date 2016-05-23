How to use these images? See the [[bbb user instructions]].

### v1.40~12 - 20160523200828 - 2016-05-23
[venus-image-beaglebone-20160523200828.rootfs.wic.zip](https://www.dropbox.com/s/zbon9xocd61l2nv/venus-image-beaglebone-20160523200828.rootfs.wic.zip?dl=0)

- Fix wpa_supplicant not starting, by [changing dbus system.conf](https://github.com/victronenergy/meta-victronenergy/commit/f67970c2ea59815fbf3932709c5e96fd17a1f332)
- Changed gui run scripts to keep one run script both for headless and head full devices. No functional changes.
- Add crda package. Removes the annoying repeated calling crda messages after powerup. Crda provides a Central Regulatory Domain Agent (CRDA) to be used by the Linux kernel cf80211 wireless subsystem to query and apply the regulatory domain settings wireless devices may operate within for a given location. 
- Put all tty port numbers in /etc/venus, and make serialstarter and vecan-dbus use them instead of hardcoding. No functional changes
- Add data partition and mount as /data
- Link /var/log to /data/log, instead of the -default- /var/volatile
- Change hiawatha and php log location from /var/log/ to /var/volatile/log. Less work than adding logrotation for those, and not really interesting anyway.
- Use venus syslog conf file, and make it log to /var/log/messages. No functional changes.

### v1.40~12 - 20160519232319 - 2016-05-20
[venus-image-beaglebone-20160519232319.rootfs.wic.img](https://www.dropbox.com/s/yjwrdp1pzfh12xq/venus-image-beaglebone-20160519232319.rootfs.wic.img?dl=0)

- based on Venus v1.40~12
- adds all kernel modules. Fixes VE.Direct USB not working, and probably a whole lot of other things too that I haven't tested yet. Such as ADC support, wlan drivers and more. 