# General

This feature on the bare minimum automatically creates [light groups](https://www.home-assistant.io/integrations/light.group/) for an area with all the `light` entities for that area.

> This feature will not create a group if there are no `light` entities in the area.

# Secondary Light Groups

Light Groups allows you to classify your lights into different predefined groups:
* Overhead Lights
* Accent Lights
* Task Lights
* Sleep Lights (a.k.a. Night Lights)

## Overhead lights

Overhead lights usually are the main lights for a room.

## Accent Lights

[Accent lights](https://en.wikipedia.org/wiki/Accent_lighting) are lights for focusing on walls, particular objects and so on.

## Task Lights

[Task lights](https://en.wikipedia.org/wiki/Task_lighting) are lights often used to increase illuminance while performing some task, like a desk light or a floor lamp.

## Secondary light groups

The groups above that have lights defined will also have [light groups](https://www.home-assistant.io/integrations/light.group/) created for those in Home Assistant. These groups can be tied to an Areas' [[secondary states|Area-State#secondary-states]] so they turn on and off according to those states.

> Automatic turning on and off of lights require that you turn on the switch entity named `Light Control ($Area)` for the respective area (created by the integration).

# Automatic Control

Automatic Control will automatically turn lights on or off depending on the areas' `state` (`occupied`/`clear`) or `secondary_state` (`extended`,`accented` etc). 

## `Dark` state

If you have a `dark` secondary state configured, lights will only be turned on when dark. If you don't, lights will turn on all the time the area is `occupied`.

> If an area enters the `dark` secondary state while it's occupied, lights will turn on.

### Dark state behavior matrix

| Area State | Are dark entity and state configured? | Dark entity state | Lights should... |
| ------------- | ------------- | ------------- | ------------- |
| occupied | no | n/a | turn on |
| occupied | yes | off | no-op |
| occupied | yes | on | turn on |
| clear | no | n/a | turn off |
| clear | yes | off | turn off |
| clear | yes | on | turn off |

## Automatically turning off the lights

As you can see on the table above, area going `clear` will turn off **ALL** lights independently of secondary state. If you do not want lights to be turned `off`, disable _Automatic Control_.

## Secondary Light Group control

_Secondary Light Groups_ can be tied to specific `secondary states`. Lights will only be turned on if the area has that configured secondary state. If the area loses the secondary state, the light group will turn off.

### States which `$light_group` should turn on

Here you can select which area states (either the primary `occupied` or any of the secondary ones) which this light will be tied to.

Light group categories (Overhead, Task, Sleep, Accent) are **NOT** tied to any area state. "Sleep Lights" are not tied to the "sleep" state despite the name. You can tie any category to any state. In order to have any category to be your sleep lights, for example, you have to select the "sleep" state on the this configuration parameter.

> If you don't want your light groups tied to `occupied` state to turn off when the area goes into `extended` state, you have it to define both states for that group.

### When `$light_group` should be controlled

You may either want the _Secondary Light Group_ to be controlled only when an area changes from `clear` to `occupied` (`occupancy`) or whenever that secondary state changes (`state`). 

For example, you may want that your `extended` lights change whenever that state changes but you also may want your `sleep` lights to only change when you first enter the room, not when the state changes.

## Brightness/Color temperature control

_Automatic Control_ **does NOT control** anything other than turning on or off the lights. There are integrations that does this job very well such as [[Adaptive Lighting|https://github.com/basnijholt/adaptive-lighting/]] or [[Circadian Lighting|https://github.com/claytonjn/hass-circadian_lighting]], so that's left out intentionally by design.