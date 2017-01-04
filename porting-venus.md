Looking for the Beaglebone project instead? See [[project bbb]].

Venus can be run on different hardware. Already it runs on the CCGX (TI / Technexxion TAM), a beaglebone, and also adding the raspberrypi2 is quite far underway.

The intention of below list is to give some starting points on where the metas and recipes need alterations:

- [machine conf files](https://github.com/victronenergy/meta-victronenergy/tree/master/meta-bsp/conf/machine)
- [machine-conf recipe that creates the files in /etc/venus, which are used runtime](https://github.com/victronenergy/meta-victronenergy/tree/master/meta-bsp/recipes-bsp/machine-runtime-conf)
- headless vs non-headless gui script
- [gpio-export](https://github.com/victronenergy/meta-victronenergy/tree/master/meta-venus/recipes-bsp/gpio-export)

- swupdate related:
  - machine specific script of [swupdate-scripts](https://github.com/victronenergy/meta-victronenergy/tree/master/meta-venus/recipes-support/swupdate-scripts/files)
