# Magic Areas in every room

This is the "meta" cookbook which condenses the multiple features and tricks of Magic Areas to accurately (YMMV) in every room of your house!

> Magic Areas strength is on stacking multiple somewhat-reliable sources of presence into a nice solid and reliable presence tracking system. You will likely need to use multiple sources of presence that will be good at one situation (static vs moving, for example) but bad at others until you cover all the situations. Magic Areas has features (such as "Keep-only sensors") that allow you to use even flappy or slow sensors.

## General considerations

### mmWave sensors

mmWave sensors are the absolute GOAT of human sensing. Some can be finicky to set up but once up and running they're reliable. mmWave sensors are not very good for exterior areas as there are lots of moving things, winds and animals. "Keep-only" functionality on Magic Areas allows us to bypass false-positives with curtains moving and animals but still might not be ideal. 

### Wasp in a box

This is an interesting concept where when movement is detected on a room with closed doors, presence is inferred to be kept until a door is open. This is ideal for rooms where you usually close the door when you're in, like bathrooms (if you to pee with the doors open, then that isn't for you), bedrooms at bedtime, garages, laundry rooms etc. I will re-mention Wasp in a box on appropriate rooms below.

### Indoor cameras are creepy, but hear me out

If you can safely deploy cloudless/fully-local/isolated cameras, then I recommend using cameras on your interior common areas paired with Frigate for person detection as a presence source.

## Exterior

### Front Yard / Porch

The first thing to do is add a contact sensor to your front door. You may add this sensor to either your entry hall or the front yard / porch area, then force-add (using "include entities" option) to the other area. Use outdoor-rated motion sensors plus person-detection with your cameras (e.g. Frigate) if you happen to have it.

Motion sensors / person detection will be your initial trigger with the door holding presence while your stationary talking to someone at your door or putting the groceries / packages / mail in.

### Backyard

Backyard will work similarly as the front yard but you can't rely on door sensors to keep presence up because one usually does not keep their backyard door open. You will need to rely either on person detection with cameras, add more motion sensors and play with "clear timeout" to be lax enough (~15m on extended mode should work).

## Interior

### Entry hall

One usually doesn't "hang out" in their entry hall unless they're talking to someone at the door. This make's the entry hall a similar candidate as the front yard / porch. Add the door (contact) sensor to keep presence and a motion sensor to trigger it initially.

### Living Room & Dining Room

@TBD

### Hallways

It depends on the kind of hallway. If your hallway is a passage only, meaning you'd rarely stand there for a while, then you might be able to get away with motion sensors and an appropriate "clear timeout". If you have closets, you may want to add contact sensors to the closet's doors.

### Family Room

Family room follows the same concept of living & dining room, except that you can use "watching the tv" as a presence source. This can be achieved the following ways:

* (if your TV is dumb -- not smart) Use a power-metering smart outlet, note the consumption with the TV off and with the TV on, add a Threshold sensor for when the TV is on, use that sensor as presence source on that area.
* (if your TV is smart) Use the media player state 

### Kitchen

Apart from the regular motion / mmWave sensors, kitchen can have a few more source of presence:

* (with a smart fridge) Use the door sensors of that device
* (if your sink has a pull-out shower head) Strap a vibration sensor to the shower head hose under the sink. That baby slaps when water runs through it.
* (if you have a pantry) Use the pantry door sensor
* Use vibration sensors under your countertop as presence sources to catch when you're cutting stuff or placing dishes / glasses down.
* Use power-metering smart outlets with Threshold sensor to trigger presence when using appliances such as toaster, kettle etc.

### Pantry & Closets (and maybe Attics)

These are areas where you don't usually close the door behind you. A single door (contact) sensor should be enough to keep the area occupied while the door is open and clear when closed. 

### Bathrooms

I've tried almost everything here. Motion sensors alone won't cut it, as you might already have some experience with it. Tracking humidity for baths works initially but either fails to keep tracking or fails to stop tracking. mmWave sensors are the absolute best option here but my peeve is that bathrooms don't usually benefit from well placed outlets. 

mmWave sensors will "steal" one of your precious limited outlets. If you have a smart speaker there and only a 1-gang outlet, you're out of outlets for hair dryers and so. Also, usually the outlet isn't where the mmWave sensor would be better placed so likely you'll have a cord going unsightly.

Wasp in a box are very good at this, have a contact sensor at the door, a battery powered motion sensor at a corner and you should be OK. (for the most part). 

> mmWave are the best, if you can live with the issues described above, go for it. If not, wasp in a box is your friend!

### Bedrooms

@TBD

### Garage

@TBD

### Basement

@TBD