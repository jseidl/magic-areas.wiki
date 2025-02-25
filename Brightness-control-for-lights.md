There are different already existing integrations that are excellent at controlling brightness of lights  and so many different personal tastes, that it wouldn't be in Magic Area's best interest to try to reinvent the wheel here. Magic Areas **by design** does not care nor control light levels at all and limits itself to only turning lights on or off.

I personally use [Adaptive Lighting](https://github.com/basnijholt/adaptive-lighting) for controlling light levels as their "Sleep Mode" switch synergizes perfectly with Magic Areas "sleep" state. I use this corresponding switch in every Magic Area as their "Sleep entity" and use automations to flip them over as I have different use cases for each bedroom (and one automation for all common areas through a `group` of switches).

A few notable candidates that you may pick from:
* [Adaptive Lighting](https://github.com/basnijholt/adaptive-lighting) (my personal favorite)
* [Flux](https://www.home-assistant.io/integrations/flux/)

You can even go crazy and use Magic Areas with Adaptive Lighting and [Lightener](https://github.com/fredck/lightener) altogether!