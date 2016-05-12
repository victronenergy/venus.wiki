http://beagleboard.org/blog/2014-08-27-device-tree-overlay-support-lands-upstream/

Post about different metas
https://lists.yoctoproject.org/pipermail/yocto/2014-October/021819.html


Current bbb development is being done in the WIP-bbb2 branches in venus, meta-victronenergy, meta-victronenergy-private and meta-ccgx.

```
git clone that-venus-repo
git checkout WIP-bbb2
make CONFIG=jethro
make fetch-open     (<- fetches the opensource part, should be enough to work on RTC and ADC)
```

Now all used metas will be in ./sources/

Used machine is: 
https://github.com/victronenergy/meta-victronenergy/blob/WIP-bbb2/meta-bsp/conf/machine/beaglebone.conf

Used kernel is:
https://github.com/victronenergy/meta-victronenergy/blob/WIP-bbb2/meta-bsp/recipes-kernel/linux/linux-stable_4.1.bb

And the latest working live image is:
https://www.dropbox.com/s/pgmikxqnkoyr627/venus-full-image-beaglebone-20160510203654.rootfs.wic.img?dl=0


