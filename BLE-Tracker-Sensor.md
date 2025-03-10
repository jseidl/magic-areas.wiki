BLE trackers are awesome when you have them sprinkled all over your house. Since they're text-based sensors, you would usually need to make several (one for each area) [template binary sensors](https://www.home-assistant.io/integrations/template/) that are `on` when the value matches the area name and use these binary sensors as presence entities in Magic Areas. 

With this feature, you can reference those BLE Tracker text-based sensors directly and Magic Areas will create the binary sensor for you (with similar logic) and use it for presence sensing automatically. The logic checks if the tracked sensor's state (lowercased) matches the area name, the area ID or the area slug (all lowercased). Any sensor that can present either of those in their value can work with this feature.

> [!IMPORTANT]
> These sensors can be flappy and it is recommended to add them to the "keep only sensors" list.

This feature is known to work with [Bermuda](https://github.com/agittins/bermuda) but other integrations like [ESPresence](https://espresense.com/) and [Room Assistant](https://github.com/mKeRix/room-assistant) should work as well.