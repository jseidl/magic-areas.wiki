This is a very simple feature that will turn off `media_player` devices when an area is clear. 

Since `media_player` is one of the default [[presence sources|Presence-Sensing#supported-presence-sources]], area will not be cleared if the `media_player` state is `playing` or `on`, thus the `media_player` will never be turned off.

> This feature is kinda broken currently as it deadlocks itself. Needs to consider a configurable set of states in order to prevent this (e.g. only consider `playing` and not `on`/`idle`).