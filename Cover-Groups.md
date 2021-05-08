This feature automatically creates [cover groups](https://www.home-assistant.io/integrations/cover.group/) for an area with all the `cover` entities for that area.

This feature will not create a group if there are no `cover` entities in the area or if the number of entities is lower than `Aggregate Min Entities` [[configuration|Configuration#aggregation]] parameter.