# Magic Areas in every room

This is the "meta" cookbook which condenses the multiple features and tricks of Magic Areas to accurately (YMMV) in every room of your house!

> Magic Areas strength is on stacking multiple somewhat-reliable sources of presence into a nice solid and reliable presence tracking system. You will likely need to use multiple sources of presence that will be good at one situation (static vs moving, for example) but bad at others until you cover all the situations. Magic Areas has features (such as "Keep-only sensors") that allow you to use even flappy or slow sensors.

## General considerations

### mmWave sensors

mmWave sensors are the absolute GOAT of human sensing. Some can be finicky to set up but once up and running they're reliable. mmWave sensors are not very good for exterior areas as there are lots of moving things, winds and animals. "Keep-only" functionality on Magic Areas allows us to bypass false-positives with curtains moving and animals but still might not be ideal. 

> I recommend putting mmWave sensors in the "keep-only sensors" list and having a PIR motion sensor in the area alongside to avoid false-triggers.

### Wasp in a box

This is an interesting concept where when movement is detected on a room with closed doors, presence is inferred to be kept until a door is open. This is ideal for rooms where you usually close the door when you're in, like bathrooms (if you to pee with the doors open, then that isn't for you), bedrooms at bedtime, garages, laundry rooms etc. I will re-mention Wasp in a box on appropriate rooms below.

> Magic Areas will consider ALL doors and motion sensors in an area, not just one.

### BLE Trackers

BLE trackers are excellent for keeping presence reliably but they have a slow initial detection and occasional "flapping" between areas. We recommend using BLE trackers as "keep only sensors".

> BLE trackers usually means you need to go "all in" and add BLE proxies/trackers to almost every room to avoid situations where you're in a room that doesn't have a tracker but it's next to a room that does have a tracker, thus marking you on the wrong room.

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

These areas have the challenge of constantly having "standing still" occupancy while users are sitting down on the couch or at the table eating. This is a classic mmWave + PIR motion sensor scenario as power outlets are usually widely available on these areas. Person detection with indoor cameras can help but placing the cameras free of obstructions can be challenging. These areas have no doors (usually) so wasp-in-a-box is out of question. BLE trackers are particularly useful here as well.

### Hallways

It depends on the kind of hallway. If your hallway is a passage only, meaning you'd rarely stand there for a while, then you might be able to get away with motion sensors and an appropriate "clear timeout". If you have closets, you may want to add contact sensors to the closet's doors.

### Family Room

Family room follows the same concept of living & dining room, except that you can use "watching the tv" as a presence source. This can be achieved the following ways:

* (if your TV is dumb -- not smart) Use a power-metering smart outlet, note the consumption with the TV off and with the TV on, add a Threshold sensor for when the TV is on, use that sensor as presence source on that area.
* (if your TV is smart) Use the media player state 

BLE trackers are particularly useful here as well.

### Kitchen

Apart from the regular motion / mmWave sensors, kitchen can have a few more source of presence:

* (with a smart fridge) Use the door sensors of that device
* (with a dumb fridge) Add contact sensors to the doors
* (if your sink has a pull-out shower head) Strap a vibration sensor to the shower head hose under the sink. That baby slaps when water runs through it.
* (if you have a pantry) Use the pantry door sensor
* Use vibration sensors under your countertop as presence sources to catch when you're cutting stuff or placing dishes / glasses down.
* Use power-metering smart outlets with Threshold sensor to trigger presence when using appliances such as toaster, kettle etc.

### Pantry & Closets (and maybe Attics & small sheds)

These are areas where you don't usually close the door behind you, they have their doors closed when not in use and open while in use. A single door (contact) sensor should be enough to keep the area occupied while the door is open and clear when closed. 

> It really only makes sense to create these "sub areas" for closets and pantries if you have lights (or other supported devices) to control automatically, otherwise you can add their door contact sensors directly to the parent area.

> Make sure to add the closet's area state tracker sensor to the area that holds the closet itself (e.g. bedroom, hallway) so their presence is kept while the closet is in use.

### Bathrooms

I've tried almost everything here. Motion sensors alone won't cut it, as you might already have some experience with it. Tracking humidity for baths works initially but either fails to keep tracking or fails to stop tracking. mmWave sensors are the absolute best option here but my peeve is that bathrooms don't usually benefit from well placed outlets. 

mmWave sensors will "steal" one of your precious limited outlets. If you have a smart speaker there and only a 1-gang outlet, you're out of outlets for hair dryers and so. Also, usually the outlet isn't where the mmWave sensor would be better placed so likely you'll have a cord going unsightly.

Wasp in a box are very good at this, have a contact sensor at the door, a battery powered motion sensor at a corner and you should be OK. (for the most part). 

> mmWave are the best, if you can live with the issues described above, go for it. If not, wasp in a box is your friend!

> Don't add door sensors as presence sensors as those areas usually have doors open while unnocupied.

### Bedrooms

Bedrooms also should have at least a PIR motion sensor and a mmWave sensor. BLE trackers are particularly useful here as well. You can get fancy and use "bed sensors", either off-the-shelf or DIY using load-cells/bathroom scales (just google it).

Wasp-in-a-box works well for bedrooms but only for bedtime when doors are actually closed (if you do close your doors on your bedrooms, of course).

> If you have a suite bedroom, make sure to use the attached bathroom's area state tracker sensor as a presence sensor on the bedroom. 

> If you have a TV on your bedroom, you can add it as a presence source the same way as in the Family Room.

### (Home) Offices

Areas that have computers on while in use can use this information for presence tracking. It's recommended that your computer is configure to auto-sleep after being idle for a while, in order to release presence. You can get this information from
* Ping sensor
* Integration with networking software (e.g. Unifi)
* Using a power-metering smart outlet to measure the consumption of your monitors. If you have more than one, use a T-splitter and connect all of them to the same metering outlet.

If you mostly use this are for using the computer, that alone + PIR motion sensor should do the trick. If you perform actions where you're sitting still but not on your computer (e.g. reading), you will need an mmWave sensor or a contact sensor with Wasp-in-abox (although you need to remember to close the door every time before reading). 

Using a vibration sensor on your chair can also work as source of presence, considering you have the habit of moving back and forth with the backrest or swinging your legs often.

### Garage (and bigger sheds) 

Garages are usually cluttered spaces which hinders the ability of motion sensors (PIR) of working at their best by having a lot of blind spots. This can be countered by adding more motion sensors but this will result in more batteries for you to change. My garage has 3 accesses, the main garage door, a side door to the outside and a door to the inside of the house. I have contact sensors on all of those accesses and I use the `door` sensors as presence sensing. I have a camera doing person detection via Frigate, a single motion sensor up in a corner opposite to the camera and the Wasp-in-a-box feature turned on.

### Basement

Basements follow the same challenges as garages but it's not unusual to have the main access door open while you're down there so Wasp-in-a-box would not consistently help here. If you do usually close the door behind you (or it has auto-close), then Wasp-in-a-box will be useful. mmWave with a couple PIR motion sensors would be the best.

### Gym

If you use powered machines like treadmills, bikes, plug them into power-metering smart outlets and use a Threshold sensor to detect them being used. mmWave, Wasp-in-a-box and BLE trackers can also be used here. If you usually exercise with a smart speaker in the room, you can use this media player device as presence tracking as well.