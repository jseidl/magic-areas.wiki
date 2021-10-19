Magic Areas doesn't follow the convention way of being added through the UI. Instead Magic Areas creates the entries dynamically according to your _Areas_ in your _Area Registry_. That's why it's required to include `magic_areas:` in your `configuration.yaml`.

Given that, removing Magic Areas requires you to:

1. Delete all Magic Areas entries from the `Integrations UI`
2. Remove `magic_areas:` from your `configuration.yaml`
3. Restart Home Assistant