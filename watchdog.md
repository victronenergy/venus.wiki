The watchdog is used to ensure that the system never locks up.

### Details on how its configured

* Our kernels are configured with CONFIG_WATCHDOG_NOWAYOUT. This ensures that also accidentally stopping the watchdog process, which normally stops the hardware timer: disabling the watchdog function, will never lead to locked up system.
* (in progress) During the reboot, the watchdog process is stopped first. To make sure that anything later step during the reboot process can never lead to a system hang. https://github.com/victronenergy/venus/issues/312
* The watchdog is stopped under certain special conditions, to make sure the system resets (dbus daemon, anything else?)
* The watchdog is started early, to also watch the system during boot.
* [Its configured](https://github.com/victronenergy/meta-victronenergy/blob/master/meta-venus/recipes-extended/watchdog/files/watchdog.conf) to
  * watch for max free memory as well as watch average system load.
  * (attempt to) write certain data to logs in case of a reboot for later diagnostics.
  * (in progress) check that connectivity to the VRM servers is up. https://github.com/victronenergy/venus/issues/287

### Reporting to VRM

In the VRM Portal we want to store the reason for a (re)boot, for diagnostics purposes.

There are two levels that can generate the reason for a reset:
1. There is a boot reason register in the microprocessor
2. the userland watchdog process, in case its decides to reboot because of no network, low memory, high load, and so forth.

In case the watchdog process stops, it writes a code to `