## 1. Budgetting the data partition
### Available

- CCGX: 28M orso
- Venus GX 1st version: 100MB

### Usage

- Log files: We have around 40 processes that always run and log. Per v2.23; the maximum space that the logfiles for a particular process takes has been reduced to 4 files of 25kB each, 100kB. So in total for all 40 processes, this amounts to 4.000kB. Details of the change in commit [9ce14ef1e](https://github.com/victronenergy/meta-victronenergy/commit/9ce14ef1e92dcc5db33324b65e6388f9c50108f6), which was backported to v2.23
- Firmware & settings file cache (mqtt-rpc)
- Settings
- Factory installed files (negligible from a size point of view)

## 2. Factory installed files on the data partition
```
# cat /data/venus/installer-version 
v2.11
Victron Energy

# cat /data/venus/serial-number     
HQ1825ZUT5T

# cat /data/venus/wpa-psk       
gt5nyede

# cat /data/venus/part-number
BPP900400100
```

In the same folder there is also one other file, which is auto generated:
```
# cat /data/venus/unique-id  
985dxxxxx3a1
```

## 3. Handling failures related to the data partition

In v2.30, various improvements have been added.

vrmlogger reads `/run/data-partition-state`, translates its content to a number, and sends it to VRM on boot and there-after only when different from its previously submitted value.

In case the data-partition is not mounted (`state == failed or state == failed-to-mount`); then an init script will stop vrmlogger; since it can't run without datapartition anyway; [and uses curl to send dps to VRM itself](https://github.com/victronenergy/meta-victronenergy/blob/master/meta-venus/recipes-core/initscripts/files/report-data-failure.sh).

While normally checking all data against a device-authorisation-token; vrm will accept dps transmissions always.

Note that curl sends it as a DPS-TRANSMISSION (`c=100`). Which causes it to be stored in the events table. Vrmlogger sends it as a normal data transmission; and then its not stored in the events table; instead its in the normal databases.

In VRM; this status is saved as dataAttribute `dps`; its different values are:

```
0 fine
1 failed-once
2 recovered        : this value is sent by vrmlogger; when a failure during runtime was subsequently fixed by a reboot.
3 failed           :
4 failed-to-mount  : 
```

To analyse status in the field; there is a [Grafana dashboard](https://grafana.victronenergy.com/d/pyBDBKfmz/venus-data-partition?orgId=1).
