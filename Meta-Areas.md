**Meta-Areas** are smart, virtual areas that group multiple regular areas together based on their type or location. Unlike standard areas defined in Home Assistant’s Area Registry, meta-areas are dynamically created and managed by Magic Areas.

They are perfect for creating higher-level automations that span entire sections of your home — like controlling all lights on a floor, or monitoring the overall air quality inside your house.

---

## 🏗️ Types of Meta-Areas

Magic Areas supports the following types of meta-areas:

| Meta-Area       | Description |
|-----------------|-------------|
| `Interior`      | Groups all interior areas in your home |
| `Exterior`      | Groups all exterior areas (e.g. garden, patio, garage) |
| `Global`        | A top-level meta-area that includes *all* other areas |
| `Floors`        | Automatically creates one meta-area per floor based on your Home Assistant configuration |

These meta-areas are automatically generated based on how your individual areas are configured.

---

## ⚙️ Features Compatible with Meta-Areas

Many Magic Areas features are fully compatible with meta-areas, allowing you to apply automations across broader zones of your home:

- **[Light Groups](Light-Groups)**  
  Control lighting for an entire floor or your whole house.

- **[Cover Groups](Cover-Groups)**  
  Manage all blinds or shades in grouped areas together.

- **[Climate Groups](Climate-Groups)**  
  Set temperature or HVAC modes for multiple rooms at once.

- **[Media Player Groups](Media-Player-Groups)**  
  Control speakers or TVs across entire sections of your home.

- **[Aggregation](Aggregation)**  
  Collect sensor data (temperature, humidity, CO₂, etc.) across multiple areas and view them in a single, useful aggregate.

- **[Health Sensors](Health-Sensors)**  
  Monitor gas, smoke, leak, and other safety-related issues across an entire floor, interior/exterior, or globally.

---

Meta-Areas are powerful when used as part of a layered automation approach — where individual areas handle local actions, and meta-areas coordinate behaviors across your entire smart home.