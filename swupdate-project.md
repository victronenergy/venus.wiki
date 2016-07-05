# sw update project status

Linked Venus issue: [#27](https://github.com/victronenergy/venus/issues/27)

## Requirements / status
* resume https -> should work, needs to be tested though. Including what happens if resume starts after we replaced online file with a new one.
* ~~checking for updates should cost less data then current solution. Easy to accomplish, as opkg update is a quite resource wasting operation~~ -> done, swupdate only downloads first 1000 bytes of .swu file. Where opkg update downloaded ~ 250kB. Every day.
* ~~use https for the transfer~~ -> done
* update gui ([git branch](https://git.victronenergy.com/ccgx/gui/commits/WIP_swupdate))
  * there should be feedback to the user that download of a new version has started
  * add option to only check for now updates, but not install/activate them
  * add option to revert to previous version (= other partition)
* ~~check for updates frequency and mechanism should stay the same:~~
  * ~~one user setting: automatic updates on/off.~~
  * ~~when ON: Check for updates every 24 hour, and install when available.~~
  * ~~when OFF: Don't check for updates~~
  * ~~manual check: also a user can trigger a manual check for updates from the gui. When available, install the update. To first only show that there are updates available, and then leave it to the user to continue or not is unnecessary. Either he wants to update, or not.~~
* ~~log updating progress, on the data partition. Like we do now to /data/log/opkg/~~ done, see /log/swupdate
* ~~keep the four feeds: develop, testing, candidate, release~~
* ~~keep the existing package based update / install mechanism intact. Not to be used for normal updates, but to offer extra optional package for users. Like we currently do with qt5, git, gdbserver, etc etc.~~
* contents of the /data partition needs to be saved. /data/log can be excluded when necessary to save space. (@Mans, how is this done?)
* migrate / move all settings that are still on rootfs to data partition
  * wifi keys and settings -> Mans will make a patch for this, which we'll deploy old stile (opkg + recovery)
  * ip settings -> same thing, Mans
  * gui language -> Wiebe / Jesus
  * settings related to vecan-dbus (aka mk2-dbus) -> Jeroen
* after bootup run check-update -auto once (this was previously done by the gui)
 
## Update strategy
There are two kernels and two rootfs-es. One set active. And to update, the active set downloads and streams the new version into the other set, and then boots into that one.

## New partition / volume layout
(@Mans, please complete)

## Documentation to be updated when releasing
* https://github.com/victronenergy/venus/wiki/ccgx-booting-and-buttons
* https://www.victronenergy.com/live/ccgx:firmware_updating

## New features for in the change log:
* Fixed bugs during firmware update process: no matter when it is unplugged, it will always recover. Fixes the 'my Color Control GX only shows the blue logo, what should I do?" complaints
* Updates downloaded via http instead of https
* Reduced data consumption with approx 7.5MB per month. Actually downloading the update might increase data consumption though, since full image is downloaded now (@Jeroen, you did some research into this a long time ago?)
* Properly warn user that download and install has started. Also properly warn user that device will reboot in a few seconds.
* improve stability (no more blue victron logo screens after a failed update)
  * Don't rely on the gui to check for updates after bootup
  * Don't rely on the gui to link finding out that there are updates available to actually starting the update

## Upgrade from opkg-install to swupdate-install
Once swupdate is finished and available for download, the devices in the field will receive one last opkg update that shows a message to the user that, for future updates, they need to follow xx instructions: download and put files on sdcard, follow reboot procedure. And all will be updated without losing settings.

If customers do this manual update before installing the latest version they risk
- losing gui language
- losing mk2 settings (Multi on/off as well as current limit setpoint)
- losing ip address settings & wifi password

## Interaction between swupdate and gui

##### /tmp/swupdate-status
A file showing the result of the last action when swupdate is not running, or the current status in case wupdate is running. Note that the file does not exist until swupdate has been started once. And all swupdate executions must be done with the wrapper scripts, which includes check-updates.sh.

Line 1 contains one number:
```
-1 = error during checking
-2 = error during downloading and/or installing
 0 = Idle (last check successful -> look at second line if there is a newer version)
 1 = Checking
 2 = Downloading and installing
```
Line 2 contains the available firmware version. And is empty or not there when there is no newer version available.

##### /var/run/versions
First version contains currently running version. Second line contains (if available) version available on other rootfs. File is created after boot by scan-versions.sh


## Future work after release
* Have a download progress indication
* Implement downloading only deltas: some installations are on an expensive internet connection: only transferring deltas is a nice to have. A bonus feature: not in the first release! Maybe later. By reducing the data cost of checking for an update we can already gain much.

