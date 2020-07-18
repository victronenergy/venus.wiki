### Theme manager
Images on a Venus device are delivered by a theme manager, which will look for svg / png in:
* /data/themes/overlay
* /opt/victronenergy/theme/ccgx/images
* /opt/victronenergy/theme/ccgx/icons

The extension of the image is irrelevant, it can be either png or or svg (note those should have a ccgx viewport, as in 480x272 and will be scaled according to the actual screen). The only exception is Images in /opt/victronenergy/gui/splash.png, since the theme manager is not yet available that early. The images in /data will still be present after a firmware update.

### Images used by the gui:
* crosscenter - image of the navigation buttons
* mobile-builder-logo - displayed in top center of Boat & Motorhome overview page
* overview-inverter-short - what it says, 119 wide x 111 pixels high
* overview-sun - white on transparent stylized image of sun, 35 x 35 pixels
* meegotouch-slider-handle-label-arrow-down
* overview-inverter - the GUI overlays status text and LEDs on this image
* overview-pvinverter-fronius
* overview-shore-power
* overview-victron-logo-small 
* overview-ac-power
* meegotouch-slider-handle-value-background
* overview-generator-power
* overview-fronius-logo
* pageflow-background
* crossleftright
* overview-generator-fischerpanda
* crossupdown
* overview-generator
* overview-bluesolar-grid-inverter
* overview-grid-power
* overview-victron-logo - displayed in empty panes in the overview page; transparent background recommended
* overview-bluesolar-charger

### Other customizations
+ [Customizing the main page](https://community.victronenergy.com/questions/25030/customising-ccgx-main-page.html)