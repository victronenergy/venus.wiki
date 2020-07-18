This page is mostly about customizing the GUI, at least until someone takes it further. 
The following was written for CCGX Firmware version 2.42.

### # Theme manager
Images on a Venus device are delivered by a theme manager, which will look for svg / png in:
  + /data/themes/overlay
  + /opt/victronenergy/theme/ccgx/images
  + /opt/victronenergy/theme/ccgx/icons

The extension of the image is irrelevant, it can be either png or or svg (note those should have ccgx viewport, as in 480x272 and will be scaled according to the actual screen). The only exception is splash.png, since the theme manager is not yet available that early.


+ [Customize the logo on the Boat & Motorhome page](https://github.com/victronenergy/venus)
+ [Changing the splash screen](https://community.victronenergy.com/questions/2814/changing-the-splash-screen.html)
  + There is an mtd link defined as /dev/mtd/splash which links to /dev/mtd/mtd9. Don't know what that's for. Maybe set up by [this command in u-boot](https://github.com/victronenergy/meta-victronenergy/blob/master/meta-bsp/recipes-bsp/u-boot/u-boot-ccgx/live.cmds): "setenv mtdparts 'mtdparts=omap2-nand.0:128k(spl1),128k(spl2),128k(spl3),128k(spl4),1m(u-boot),256k(env1),256k(env2),1m(u-boot2),256k(bootparms),768k(splash),6m(kernel1),6m(kernel2),-(ubisystem)'" 
+ GUI images are in /opt/victronenergy/themse/ccgx/images/, mostly. You can store your own images in the /data folder (which won't be touched by an update) and overwrite the stock images (after every update). This is also an alternate way to customize the Boat & Motorhome logo (which is named mobile-builder-logo.png).
+ [Customizing the main page](https://community.victronenergy.com/questions/25030/customising-ccgx-main-page.html)
* Images in /opt/victronenergy/themes/ccgx/images/
  + crosscenter.png - image of the navigation buttons
  + mobile-builder-logo.png - displayed in top center of Boat & Motorhome overview page
  + overview-inverter-short.png - what it says, 119 wide x 111 pixels high
  + overview-sun.png - white on transparent stylized image of sun, 35 x 35 pixels
  + meegotouch-slider-handle-label-arrow-down.png
  + overview-inverter.png - the GUI overlays status text and LEDs on this image
  + overview-pvinverter-fronius.png
  + overview-shore-power.png
  + overview-victron-logo-small.png 
  + overview-ac-power.png
  + meegotouch-slider-handle-value-background.png
  + overview-generator-power.png
  + overview-fronius-logo.png
  + pageflow-background.png
  + crossleftright.png
  + overview-generator-fischerpanda.png
  + crossupdown.png
  + overview-generator.png
  + overview-bluesolar-grid-inverter.png
  + overview-grid-power.png
  + overview-victron-logo.png - displayed in empty panes in the overview page; transparent background recommended
  + overview-bluesolar-charger.png

* Images in /opt/color-control/gui/
  + splash.png - the second splash screen displayed at boot time

* Images in /data/themes/overlay - most images in this folder will get copied over to files with the same names in /opt/victronenergy/themes/ccgx/images. Exceptions noted below
  + splash.png - if this file is present, it will be used in place of (copied over?) /opt/victronenergy/gui/splash.png

* Images in /opt/victronenergy/gui
  + splash.png - displays at boot time along with the message "Starting...". If this file is missing, you don't see the "Starting..." text, either.
 * Images in /var/www/venus/app/images
  + logo.png
  + boat.png
  + mqtt-settings.png
  + icon.png
  + icon.png

* If you create a script named rcS.local and put it in /data, it will be executed on every boot. This is useful for restoring files which might have been overwritten by a firmware update.
