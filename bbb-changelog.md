### next build
- Fix wpa_supplicant not starting, by [changing dbus system.conf](https://github.com/victronenergy/meta-victronenergy/commit/f67970c2ea59815fbf3932709c5e96fd17a1f332)
- Changed gui run scripts to keep one run script both for headless and head full devices. No functional changes.

### 20160519232319 - 2016-05-20
[venus-image-beaglebone-20160519232319.rootfs.wic.img](https://www.dropbox.com/s/yjwrdp1pzfh12xq/venus-image-beaglebone-20160519232319.rootfs.wic.img?dl=0)

- based on Venus v1.40~12
- adds all kernel modules. Fixes VE.Direct USB not working, and probably a whole lot of other things too that I haven't tested yet. Such as ADC support, wlan drivers and more. 