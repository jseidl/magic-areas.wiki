# Wasp in a box

## How it works
* If we see a wasp, then there is a wasp in the box.
* If we close the box while there is a wasp in the box, then the wasp remains in the box.
* If the box remains closed when there is a wasp in the box, and the wasp stops moving, we assume it's still in the box.
* If the box is opened, and the wasp is not moving, we assume that the wasp has escaped (there is no wasp in the box).

The `delay` parameter will wait a number of seconds after a box state event before checking for wasps. This is useful because when you're leaving a room, your wasp sensor will still be `on` for a few seconds, so we need to wait for it to go `off` before we check for wasps and see none.

Magic Areas will create a "Wasp in a box" `binary_sensor` which automatically will be used for presence tracking in that area.

> Wasp in a box uses your `aggregates` for wasp and box sensors.

## Available box and wasp sensor `device_classes`
* Wasp sensors device classes (configurable): `occupancy`, `motion` (default) and `presence`
* Box sensors device classes (not configurable - will determine existence on load): `door` and `garage_door`