This feature creates aggregates for all `sensor` and `binary_sensor` in a given area according to their `device_class` and `unit_of_measurement` tuple.

> The entities are created with the following template `(binary_?}sensor.area_{device_class}`. An `_{unit_of_measuremnet}` suffix will be added if there are more than one `unit_of_measurement` for the same `device_class`.

The feature has an `Aggregate Min Entities` parameter (defaulted to `2`) which will only create aggregate entities if the entity count for a given tuple is greater than this number. If you want aggregates to be always created, set this value to `1`.

**This feature requires `unit_of_measurement` to be set for all entities to be aggregated**

## Aggregation methods
* Binary Sensor: If one of the entities is `on`, then the aggregate is `on`. Aggregate will be `off` if all entities are `off`.
* Sensor: All values will be mean averages, except for `power`, `current` and `energy` which will be sums.

## Tips
* Aggregates are great for aliasing sensors so you don't have to reference individual sensors in automations by using the aggregates instead.