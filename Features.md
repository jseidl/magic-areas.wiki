Magic Areas can do a lot more than [[presence sensing|Presence-Sensing]]! Check out all of the features!

# ✨ Feature List
* [[Light Groups|Light-Groups]]: Creates a [light group](https://www.home-assistant.io/integrations/light.group/) for each of your areas with all the `light` entities assigned to that area and controls lights according to an area's state.
* [[Cover Groups|Cover-Groups]]: Creates a [cover group](https://www.home-assistant.io/integrations/cover.group/) for each of your areas with all the `cover` entities assigned to that area.
* [[Climate Group|Climate-Groups]]: Groups and automatically turns your climate devices on/off based on your area's presence state
* [[Media Player Groups|Media-Player-Groups]]: Creates a [media player group](https://www.home-assistant.io/integrations/media_player.group/) for each of your areas with all the `media_player` entities assigned to that area.
* [[Aggregation|Aggregation]]: Create aggregate sensors for sensors in a given area based on their `device_class`. (Works for `sensor` and `binary_sensor`)
* [[Health Sensors|Health-Sensors]]: Create health sensors for an area that is connected to any hazardous sensor in that same area (leaks, gas, smoke)
* [[Presence Hold|Presence-Hold]]: Creates a `switch` to manually override the presence state of the room (to `occupied`)
* [[Area-Aware Media Player|Area-Aware-Media-Player]]: Creates a virtual media player that will forward `play` events to `media_player`s in every occupied area. Useful for notifications.
* [[BLE Tracker sensors|BLE-Tracker-Sensors]]: Creates a binary sensor that monitors sensors from BLE trackers (such as Bermuda, ESPresence, Room Assistant) and is on when the area on those sensors matches their area's name. 
* [[Wasp in a box|Wasp-in-a-box]]: Creates a binary sensor with "Wasp in a box" logic, great for tracking presence on rooms when the doors are closed.