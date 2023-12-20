# Large Image containing Influxdb and Grafana

An extended version of the large image was investigated to hold influxdb and Grafana, allowing users with no or limited access to the internet to store and dashboard data.

Due to the restrictions on being 32bot, this meant that influxdb v1.0 had to be used, this has issues with index files once the database gets over 2Gb. This should not cause issues for normal day to day operation, but a large site trying to store lots of data with large history could run into issues.

The image consisted of the following components

* [Venus-InfluxDB-Loader](https://github.com/victronenergy/venus-influx-loader), to take data from VenusOS via MQTT and load it into the influxdb.
* InfluxDB, to store the data
* Grafana, for dashboard reporting

## Build

The following branches are used to build a large image.

### [meta-victronenergy](https://github.com/victronenergy/meta-victronenergy/tree/mbath/grafana-v3.20-12-R1)
Commits exist to add the following recipes to the build
* go, added recipes from from openembedded-core so as too have the latest available.
* rust/cargo, added recipes from openembedded-core so as too have the latest available.
* influxdb, used multiple source to create the recipes.
* grafana, used multiple source to create the recipes.
* venus-influx-loader, created a new recipe.
* venus-platform, modified the existing receipts to pull in the below branch.

### [meta-victronenergy-private](https://github.com/victronenergy/meta-victronenergy-private/tree/mbath/grafana-v3.20-8-R1)
Commits exist to add the following recipes to the build
* gui, modified the existing recipes to pull in the below branch, to add the Grafana stack to the large menu.

### [gui](https://github.com/victronenergy/gui/tree/mbath/grafana-R1)
Commit to extend the large menu to allow for starting and stopping the Grafana stack.

### [venus-platform](https://github.com/victronenergy/venus-platform/tree/mbath/grafana)
Commit to add support for the grafana and associated services starting and stopping.