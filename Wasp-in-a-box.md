## How it works
* If we see a wasp, then there is a wasp in the box.
* If we close the box while there is a wasp in the box, then the wasp remains in the box.
* If the box remains closed when there is a wasp in the box, and the wasp stops moving, we assume it's still in the box.
* If the box is opened, and the wasp is not moving, we assume that the wasp has escaped (there is no wasp in the box).

> Wasp in a box will force the sensor to be `off` when there's a "box event" (door open/close) and will check for wasps after `delay` seconds. This is useful because when you're leaving a room, your wasp sensor will still be `on` for a few seconds, so we need to wait for it to go `off` before we check for wasps and see none (as expected, as we just left the room). In the opposite case where we open the door, enter the room and close the door behind us, we need to make a movement at least once after the `delay` time to re-trigger the sensor and hold the wasp until the box is open again.

Magic Areas will create a "Wasp in a box" `binary_sensor` which automatically will be used for presence tracking in that area.

> Wasp in a box uses your `aggregates` for wasp and box sensors.



## Available box and wasp sensor `device_classes`
* Wasp sensors device classes (configurable): `occupancy`, `motion` (default) and `presence`
* Box sensors device classes (not configurable - will determine existence on load): `door` and `garage_door`