# General

This feature on the bare minimum automatically creates [light groups](https://www.home-assistant.io/integrations/light.group/) for an area with all the `light` entities for that area.

> This feature will not create a group if there are no `light` entities in the area.

# Secondary Light Groups

Light Groups allows you to classify your lights into different predefined groups:
* Overhead Lights
* Accent Lights
* Task Lights
* Sleep Lights (a.k.a. Night Lights)

The groups above that have lights defined will also have [light groups](https://www.home-assistant.io/integrations/light.group/) created for those in Home Assistant. These groups can be tied to an Areas' [[secondary states|Area-State#secondary-states]] so they turn on and off according to those states.