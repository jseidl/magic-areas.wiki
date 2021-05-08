_All configuration must be done through the UI. YAML configuration is deprecated_

## Area configuration parameters

* `Features`: Select features to enable
* `Presence Sensor Device Class`: Device classes of sensors to be considered presence sensors (default: `presence`, `occupancy`, `motion`)
* `Icon`: Icon for the area's presence binary sensor.
* `Update Interval`: Interval for checking missed events (default: `60`)
* `Clear Timeout`: How long since last presence event should it wait before clearing the area (default: `60`)
* `Type`: Area type (interior/exterior)

### Including / Excluding entities
* `Include Entities`: Extra entities to consider for this area (for when they can't be tied to an area in Home Assistant)
* `Exclude Entities`: Entities to ignore throughout Magic Areas for this area

### Secondary-state configuration
* `Night Entity`: Entity used to track area night state
* `Night State`: State of night entity which represents `on`/`night` (default: `on`)
* `Sleep Entity`: Entity used to track area sleep state
* `Sleep State`: State of sleep entity which represents `on`/`sleeping` (default: `on`)
* `Sleep Timeout`: How long since last presence event should it wait before clearing the area when on sleep mode (default: `60`)

## Feature-specific configuration

### [[Light Control|Light-Control]]
* `Main Lights`: Main lights (Leave blank for all area lights)
* `Sleep Lights`: Sleep lights

### [[Area-Aware Media Player|Area-Aware-Media-Player]]
* `Notification Devices`: Media Player devices used for broadcasting through Area-Aware Media Player
* `Notify On Sleep`: Allow notification devices in this area to play notifications when on sleep mode (default: `false`)

### [[Aggregation|Aggregation]]
* `Aggregates Min Entities`: Minimum number of entities of the same device class required to create aggregates. (default: `2`)


