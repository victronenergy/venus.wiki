### Thing you will encounter while porting
1. System expects /data. on CCGX this is partion which is auto created when it can't find it. See meta-ccgx/recipes-bpp3/recipes-core/initscripts/ubiattach.sh.
2. System expects svscan from daemontools to monitor /service


### Changes to Venus which would make porting easier
1. Make the CCGX just mount the data partition (and the build system should then take care of creating it), instead of making it. To make it less machine specific

