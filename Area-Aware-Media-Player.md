This feature is a simple `media_player` proxy which will forward all `play_media` actions into `media_player` entities in occupied areas. 

This is useful for sending [TTS notifications](https://www.home-assistant.io/integrations/notify.tts/) only to areas which are occupied. Since [alerts](https://www.home-assistant.io/integrations/alert/) require a notification target and TTS notifications require a `media_player` device, this allows alerts to be played only on occupied areas, making sure they're heard!

## Configuration options
* `Notification Devices`: Media Player devices used for broadcasting through Area-Aware Media Player (leave blank for `all` [default])
* `Notify On Sleep`: Allow notification devices in this area to play notifications when on sleep mode (default: `false`)