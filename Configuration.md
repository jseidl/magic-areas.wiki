_All configuration must be done through the UI. YAML configuration is deprecated_

## Area configuration parameters

* `Features`: Select features to enable
* `Include Entities`: Extra entities to consider for this area (for when they can't be tied to an area in Home Assistant)
* `Exclude Entities`: Entities to ignore throughout Magic Areas for this area
* `Presence Sensor Device Class`: Device classes of sensors to be considered presence sensors
* `Icon`: Icon for the area's presence binary sensor.
* `Update Interval`: Interval for checking missed events
* `Clear Timeout": How long since last presence event should it wait before clearing the area

### Secondary-state configuration
* `Night Entity`: Entity used to track area night state
* `Night State`: State of night entity which represents `on`/`night`
* `Sleep Entity`: Entity used to track area sleep state
* `Sleep State`: State of sleep entity which represents `on`/`sleeping`
* `Sleep Timeout`: How long since last presence event should it wait before clearing the area when on sleep mode
* `Type`: Area type (interior/exterior)

## Feature-specific configuration

### [[Light Control|Light-Control]]
* `Main Lights`: Main lights (Leave blank for all area lights)
* `Sleep Lights`: Sleep lights

### [[Area-Aware Media Player|Area-Aware-Media-Player]]
* `Notification Devices`: Media Player devices used for broadcasting through Area-Aware Media Player
* `Notify On Sleep`: Allow notification devices in this area to play notifications when on sleep mode

### [[Aggregation|Aggregation]]
* `Aggregates Min Entities`: Minimum number of entities of the same device class required to create aggregates.


