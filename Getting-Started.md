You [[have installed|Installation]] Magic Areas and are ready to start fiddling! Welcome to our *Getting Started* guide!

## Creating Areas

Since before Magic Areas you might have not given Home Assistant's areas enough attention, now it's the time to figure out all the areas you have in your home and start creating them in Home Assistant. After you're done with that, restart Home Assistant and Magic Areas will pick up your new areas.

> You don't need to add the integration over the UI. Once you add `magic_areas:` to your `configuration.yaml` file, Magic Areas will load and auto-add all area instances to your Home Assistant. If you ever want to fully reset an area, just delete the corresponding Magic Area through the UI and restart.

## Configuring areas

See [[configuration|Configuration]] for a full list of configuration options or check each of the [[features|Features]] documentation for feature-specific configuration.

## Including and excluding entities

Currently Magic Areas requires that entities are able to be added to an Area in Home Assistant. If your entity doesn't have a `unique_id`, Home Assistant wont allow you to add to an area. If that happens to you, you can use the `Include Entities` configuration parameter to force Magic Areas to assign these entities to your area.

In case you don't want an entity to be used for [[presence sensing|Presence-Sensing]] or by any of the features, you might exclude these entities from Magic Areas by using the `Exclude Entities` configuration parameter.

_NOTE: This will include/exclude the entities from Magic Areas as a whole. There's no way to include/exclude for a specific feature._

## Configuring features

Magic Areas has a bunch of different features. After going through the default area options, users are presented with a feature selector and the configuration options for those features are presented in the next configuration steps.

## Someting is wrong?

Check out our [[troubleshooting guide|Troubleshooting]] and if that doesn't works, [open us a ticket](https://github.com/jseidl/hass-magic_areas/issues)!