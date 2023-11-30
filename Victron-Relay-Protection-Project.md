#Victron Relay Protection Project

## Summary

South Africa is experiencing nearly permanent scheduled rolling blackouts as a result of a shortage of generation capacity relative to demand.

Since 2008, the country has been experiencing increase levels of load shedding, peaking in 2023 at over 322 days of load shedding in the 11 months to date.

<img width="707" alt="image" src="https://github.com/victronenergy/venus/assets/6004561/4b0aaf0b-9323-4d25-9b98-de16a7026c92">

The nature of the way that load shedding is implemented is that the grid "browns" out rather than cleanly switching off.  The impact of this on the grid relays in devices like the MultiPlus-II is that as the voltage drops toward zero, the current required to meet the power on the output of the inverter increases, trending to infinity.  This means that the relays are switching under current levels well beyond their rating, putting them under stress.

Load shedding in South Africa is tightly regulated by NRS048 on widely published schedules which are based on the "stage" of load shedding that is required by the national utility in order to maintain grid stability.  Each stage of load shedding equates to shedding around 1000MW from the grid.

The predictable nature of the load shedding means that Victron can take some action to reduce the impact on the grid relays at the start of load shedding.  EskomSePush maintains the most popular mobile app and API for load shedding schedules.  By integrating each Victron installation with EskomSePush, we can pre-emptively disconnect from the grid and delay reconnection from the grid.  Further measure can be taken to disconnect cleanly, like stopping grid feed in prior to controlled disconnection.

## Proposal

