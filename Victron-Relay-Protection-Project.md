## Summary

South Africa is experiencing nearly permanent scheduled rolling blackouts as a result of a shortage of generation capacity relative to demand. 
 Since 2008, the country has been experiencing increase levels of load shedding, peaking in 2023 at over 322 days of load shedding in the 11 months to date.

<img width="707" alt="image" src="https://github.com/victronenergy/venus/assets/6004561/4b0aaf0b-9323-4d25-9b98-de16a7026c92">

The nature of the way that load shedding is implemented is that the grid "browns" out rather than cleanly switching off.  The impact of this on the grid relays in devices like the MultiPlus-II is that as the voltage drops toward zero, the current required to meet the power on the output of the inverter increases, trending to infinity.  This means that the relays are switching under current levels well beyond their rating, putting them under stress.

Load shedding in South Africa is tightly regulated by NRS048 on widely published schedules which are based on the "stage" of load shedding that is required by the national utility in order to maintain grid stability.  Each stage of load shedding equates to shedding around 1000MW from the grid.

The predictable nature of the load shedding means that Victron can take some action to reduce the impact on the grid relays at the start of load shedding.  EskomSePush (ESP) maintains the most popular mobile app and API for load shedding schedules.  By integrating each Victron installation with EskomSePush, we can pre-emptively disconnect from the grid and delay reconnection from the grid.  Further measure can be taken to disconnect cleanly, like stopping grid feed in prior to controlled disconnection.

## Proposal

1. Maintain a central caching integration with the load shedding API in the Victron Cloud (`vrm-ls-api`) such that only one API call is necessary per "block" of the local grid (`area id`).  This will provide the start and end time of the next load shedding event for all Victron systems operation on that portion of the local grid. (Note 1)
1. Implement an extension to VenusOS, perhaps called "Load Shedding Features", which is only available for systems with the South African grid code or where the user has explicitly enabled the feature (perhaps in the Settings > Services) menu.
    * The extension will need a wizard or similar to help the end user or installer determine the `area-id` they fall into.  Victron has already implemented a search feature for the [Node-RED Interface for EskomSePush](https://flows.nodered.org/node/node-red-contrib-eskomsepush) which may be re-used or easily re-implemented.
    * Once the `area-id` is loaded, the `vrm-ls-api` can push changes in the load shedding schedule via MQTT to the participating GX devices for: (1) the stage of load shedding; and (2) the start and end times of the next stage.
    * The user is required to set a pre-emptive disconnect time (Note 2) much like generator cooldown time is set.  This will result in the GX device switching the mode from "On" to "Inverter Only" at the specified number of minutes before the start of the next event.
    * The user can optionally enable a reconnect delay using one of two options: (1) Reconnect `n` minutes after the published end time of the event; or (2) watch the AC input for the grid and reconnect after `n` minutes of stable AC input. (Note 3)
1. The introduction of this functionality will make other features possible which will increase the attractiveness of the Victron offering:
    * Feed-In Priority:  Optimise for feed in when the grid is present and let the battery charge during load shedding.  This feature could be taken to its natural conclusion by integrating it with the load and production forecasts to calibrate available battery capacity prior to load shedding events.
    * Net Consumer: Use VRM Grid Input vs Feed In data to calibrate feed in to ensure that a site is always a net consumer of grid power between defined dates of their billing or meter reading cycle.  Eg. 17th of each month.

## Notes
1. To optimise the API calls, a combination of the Eskom and ESP API can be called.  The Eskom API (documented [here](https://github.com/Cale-Torino/Load_shedding_api)) can be called to obtain the current level of load shedding and the [ESP API](https://documenter.getpostman.com/view/1296288/UzQuNk3E) can be called to refresh the schedules for all active `area-id`'s only when the stage changes.  The current stage of Load Shedding in available at https://loadshedding.eskom.co.za/LoadShedding/GetStatus (1 = No Load shedding, 2 = Stage 1, etc).
2. Suggested minimum of 5 minutes will provide for the scenario where load shedding starts slightly earlier than scheduled.
3. Delayed reconnect is a feature that is requested by many users and, in some cases, required by grid operators.  The implementation proposed above will give users and installers the ability to enable the feature without Victron having to alter the South Africa grid code implementation in the firmware.