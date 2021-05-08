This feature automatically creates [light groups](https://www.home-assistant.io/integrations/light.group/) for an area with all the `light` entities for that area.

This feature will not create a group if there are no `light` entities in the area or if the number of entities is lower than `Aggregate Min Entities` [[configuration|Configuration#aggregation]] parameter.