# Climate control

Climate control allows you to map area states to climate device presets. 

When configuring Climate Control, you will first be asked to select a climate device which Magic Areas will then pull the available presets for mapping in the next screen.

> Climate control is best used in meta-areas such as Interior or Floor-meta areas. Meta-areas secondary states (such as sleep) are calculated from child areas. Secondary state calculation method for meta-areas is available in the UI.

# How it works

Pretty simple, the state changes (either primary [occupied/clear] or secondary [sleep/dark/extended]), the configured climate will be set to the configured preset. 

> If you leave a preset mapping blank, climate control will not change any presets. This is useful if you don't want climate preset to change right away but only after being occupied for an `extended` time.