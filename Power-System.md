A ship is powered by its reactors. Main reactors provide most of the power output and require refueling. Battery reactors provide extra power output and automatically refuel by consuming power from the main reactors.

When calculating power consumption, we iterate through powered devices in the order in which they are installed. Main reactors provide output first in the order they are installed.
- If consumption exceeds Main output, then Batteries provide output.
- If the consumption of one device exceeds the total remaining output, then the system is overloaded and the device is disabled so that it consumes no power.
- If the consumption is lower than Main output, any remaining Main output is consumed by Battery reactors in the order they are installed.