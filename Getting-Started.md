You [[have installed|Installation]] Magic Areas and are ready to start fiddling! Welcome to our *Getting Started* guide!

## Creating Areas

Since before Magic Areas you might have not given Home Assistant's areas enough attention, now it's the time to figure out all the areas you have in your home and start creating them in Home Assistant. After you're done with that, go to your `Integration` pages and add another `Magic Area` entry for the corresponding area.

## Configuring areas

After creating the Magic Area entry for an area, go to the Magic Areas integration page in Home Assistant's settings and click "Configure" next to the entry. All configuration is done through this UI and all fields have descriptions explaining what they mean. If you're having trouble understanding what they mean or how they work, hop on our [Discord server](https://discord.gg/tvaS4BG5) for help.

## Including and excluding entities

Currently Magic Areas requires that entities are able to be added to an Area in Home Assistant. If your entity doesn't have a `unique_id`, Home Assistant wont allow you to add to an area. If that happens to you, you can use the `Include Entities` configuration parameter to force Magic Areas to assign these entities to your area.

In case you don't want an entity to be used for [[presence sensing|Presence-Sensing]] or by any of the features, you might exclude these entities from Magic Areas by using the `Exclude Entities` configuration parameter.

_NOTE: This will include/exclude the entities from Magic Areas as a whole. There's no way to include/exclude for a specific feature._

## Configuring features

Magic Areas has a bunch of different features. After going through the default area options, users are presented with a feature selector and the configuration options for those features are presented in the next configuration steps. As usual, all options have descriptions.

## Something is wrong?

Check out our [[troubleshooting guide|Troubleshooting]] and if that doesn't works, [open us a ticket](https://github.com/jseidl/hass-magic_areas/issues) or join us at our [Discord server](https://discord.gg/tvaS4BG5)!