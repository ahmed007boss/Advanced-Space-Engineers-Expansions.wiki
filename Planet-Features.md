# 🌪️ ASEE² Planet Features

**Planet Features** are dynamic phenomena that appear or disappear based on the combination of **planet values**, **location**, **elevation**, **time of day**, **season**, and **time of year**. Features directly affect **players** and **grids**, while planet values themselves only create the conditions for features to emerge.

> **Important**: Planet values do **not** directly affect players and grids. Instead, they create **features**, and features are what actually affect players and grids.

---

## How Features Work

1. **Planet Values** are measured across the planet (temperature, pressure, atmospheric composition, etc.)
2. **Conditions are evaluated** based on planet values, location, elevation, time, and season
3. **Features activate** when trigger conditions are met
4. **Features apply effects** to players and grids in the affected area
5. **Features disappear** when conditions no longer meet the trigger requirements

---

## 🎮 Player and Gameplay Variables

These variables are used in feature trigger conditions and represent player-specific or gameplay-specific states:

| Variable | Description | Range/Values |
|----------|-------------|--------------|
| **Location** | Geographic position on planet | Coordinates (X, Y, Z), Latitude, Longitude |
| **Elevation** | Height above sea level or reference point | Meters (m), can be negative (below surface) |
| **Time of Day** | Current time within the day/night cycle | Daytime, Nighttime, Dawn, Dusk, Morning, Afternoon, Evening |
| **Season** | Current seasonal period | Spring, Summer, Autumn/Fall, Winter |
| **Time of Year** | Position in annual cycle | Days since year start, Month, Year phase |
| **Latitude** | Distance from equator | -90° to +90° (degrees) |
| **Longitude** | Position around planet | 0° to 360° (degrees) |
| **Distance from Equator** | Absolute latitude value | 0° to 90° |
| **Distance from Poles** | Distance from nearest pole | 0° to 90° |
| **Solar Angle** | Angle of sun relative to horizon | -90° to +90° (degrees, negative = below horizon) |
| **Solar Altitude** | Height of sun above horizon | 0° to 90° (degrees) |
| **Day Length** | Duration of daylight hours | Hours (varies by season/latitude) |
| **Night Length** | Duration of darkness hours | Hours (varies by season/latitude) |
| **Solar Irradiance** | Direct solar radiation at location | W/m² (varies by time of day, season, latitude) |
| **Terrain Type** | Type of surface at location | Desert, Forest, Tundra, Ice, Ocean, Mountain, Plains, Volcanic, etc. |
| **Surface Material** | Material composition at location | Rock, Sand, Ice, Water, Soil, Metal, etc. |
| **Distance from Coast** | Distance to nearest ocean/water body | Kilometers (km) |
| **Distance from Equator (Normalized)** | Normalized distance (0 = equator, 1 = pole) | 0.0 to 1.0 |
| **Hemisphere** | Northern or Southern hemisphere | North, South |
| **Solar Declination** | Sun's position relative to celestial equator | -23.5° to +23.5° (degrees, varies by season) |
| **Local Solar Time** | Time based on sun's position | Hours (0-24) |
| **Day of Year** | Day number within the year | 1 to 365/366 |
| **Month** | Current month | 1 to 12 |
| **Year Phase** | Position in multi-year cycle | 0.0 to 1.0 (if applicable) |
| **Weather System Position** | Position relative to weather patterns | Front, Behind, Center, Edge |
| **Cloud Shadow** | Whether location is in cloud shadow | True/False |
| **Surface Albedo** | Reflectivity of surface at location | 0.0 to 1.0 (varies by terrain/material) |
| **Local Wind Speed** | Wind speed at specific location | m/s (can differ from global atmospheric values) |
| **Local Wind Direction** | Wind direction at specific location | Degrees (0-360°) |
| **Exposure** | Exposure to elements (wind, sun, etc.) | High, Medium, Low, Sheltered |
| **Slope Angle** | Angle of terrain slope | 0° to 90° (degrees) |
| **Aspect** | Direction slope faces | North, South, East, West, etc. |
| **Underground Depth** | Depth below surface | Meters (m), negative elevation |
| **Water Depth** | Depth below water surface | Meters (m), if underwater |
| **Grid Presence** | Whether player-built structures are nearby | True/False |
| **Grid Count** | Number of grids in area | Integer |
| **Industrial Activity Level** | Level of production block activity nearby | Low, Medium, High, Extreme |
| **Player Count** | Number of players in area | Integer |
| **Time Since Last Event** | Time since last feature event of this type | Seconds, Minutes, Hours |
| **Feature Persistence** | How long feature has been active | Seconds, Minutes, Hours |

---

## 📋 Planet Features Table

> **Note**: "Current Temperature" and other calculated values (like "Current Pressure", "Current Radiation", etc.) are computed from multiple planet values and player/gameplay variables. These represent the effective environmental conditions at a specific location and time.

| Category | Feature Name | Trigger Conditions | Ends After | UH Δ | IND Δ | Effect on Players | Effect on Grids |
|--------|-----------|-------------------|-------------------|--------|---------|----------------|---------------|
| Temperature | **Non-Habitable Temperature** | Current Temperature < 0°C OR > 40°C | 2 hours if conditions unsatisfied | +5 | 0 | No Effect | No Effect |
| Temperature | **Optimal Temperature** | Current Temperature ≥ 15°C AND ≤ 25°C | 1 hour if conditions unsatisfied | -2 | +1 | Comfortable, no thermal stress | Optimal operating conditions |
| Temperature | **Mild Heat** | Current Temperature > 25°C AND ≤ 35°C | 3 hours if conditions unsatisfied | +1 | +2 | Minor discomfort | Slight efficiency boost |
| Temperature | **Moderate Heat** | Current Temperature > 35°C AND ≤ 50°C | 2 hours if conditions unsatisfied | +3 | +4 | Heat stress, minor health drain | Production efficiency boost |
| Temperature | **Extreme Heat** | Current Temperature > 50°C AND ≤ 80°C | 1 hour if conditions unsatisfied | +8 | +6 | Rapid health drain, suit overheating | Heat damage to exposed blocks |
| Temperature | **Lethal Heat** | Current Temperature > 80°C | 30 minutes if conditions unsatisfied | +15 | +8 | Lethal without protection | Severe heat damage |
| Temperature | **Mild Cold** | Current Temperature < 15°C AND ≥ 5°C | 3 hours if conditions unsatisfied | +1 | +1 | Minor discomfort | Minimal effects |
| Temperature | **Moderate Cold** | Current Temperature < 5°C AND ≥ -10°C | 2 hours if conditions unsatisfied | +3 | +2 | Cold stress, minor health drain | Cooling benefits |
| Temperature | **Extreme Cold** | Current Temperature < -10°C AND ≥ -40°C | 1 hour if conditions unsatisfied | +8 | +4 | Rapid health drain, freezing risk | Freezing damage |
| Temperature | **Lethal Cold** | Current Temperature < -40°C | 30 minutes if conditions unsatisfied | +15 | +5 | Lethal without protection | Severe cold damage, freezing |
| Temperature | **Temperature Fluctuation** | Day/Night Temperature Swing > 20°C, Surface Temperature Deviation > 5°C | 1 hour if conditions unsatisfied | +2 | +1 | Temperature stress | Thermal cycling stress |
| Temperature | **Rapid Temperature Change** | Day/Night Temperature Swing > 40°C, Surface Temperature Deviation > 10°C, Atmospheric Instability > 60 | 30 minutes if conditions unsatisfied | +5 | +2 | Severe temperature shock | Thermal shock damage |
| Temperature | **Temperature Gradient** | Geothermal Gradient > 0.1°C/km, Elevation variation > 100m in area | 2 hours if conditions unsatisfied | +1 | +3 | Localized temperature effects | Gradient utilization |
| Temperature | **Temperature Inversion** | Low Atmospheric Temperature < High Atmospheric Temperature by > 10°C, Current Wind Speed < 3 m/s | 4 hours if conditions unsatisfied | +2 | +3 | Air quality issues | Inversion processing benefits |
| Temperature | **Diurnal Temperature Variation** | Day/Night Temperature Swing > 30°C | 12 hours if conditions unsatisfied | +3 | +2 | Daily temperature stress | Daily thermal cycling |
| Temperature | **Thermal Equilibrium** | Current Temperature 18-22°C, Temperature deviation < 2°C | 6 hours if conditions unsatisfied | -1 | +1 | Comfortable | Stable operations |
| Temperature | **Heat Accumulation** | Current Temperature > 40°C, Solar Irradiance > 1500 W/m², Daytime, Low elevation | 2 hours if conditions unsatisfied | +6 | +5 | Heat accumulation, health drain | Heat accumulation in blocks |
| Temperature | **Radiative Cooling** | Current Temperature < 10°C, Cloud Coverage < 20%, Current Humidity < 2%, Nighttime, High elevation | 3 hours if conditions unsatisfied | +4 | +2 | Rapid cooling, cold stress | Cooling effects |
| Temperature | **Advective Heating** | Current Wind Speed > 10 m/s, Wind from lower elevation OR Wind from desert/volcanic terrain, Daytime, Day/Night Temperature Swing > 25°C | 1 hour if conditions unsatisfied | +3 | +3 | Wind-driven heat | Advective heat transfer |
| Temperature | **Advective Cooling** | Current Wind Speed > 10 m/s, Wind from higher elevation OR Wind from water/ice terrain, Any time, Day/Night Temperature Swing > 25°C | 1 hour if conditions unsatisfied | +3 | +2 | Wind-driven cold | Advective cooling |
| Temperature | **Convective Heating** | Day/Night Temperature Swing > 20°C, Low elevation, Daytime, Current Temperature > Average Surface Temperature | 2 hours if conditions unsatisfied | +4 | +4 | Convective heat effects | Convective energy benefits |
| Temperature | **Thermal Stratification** | Low Atmospheric Temperature < High Atmospheric Temperature by > 15°C, Current Wind Speed < 2 m/s | 4 hours if conditions unsatisfied | +2 | +3 | Layer-specific effects | Stratified processing |
| Temperature | **Surface Heat Island** | Industrial Activity Level > Medium, Current Temperature > (Average Surface Temperature + 5°C), Daytime, Low elevation | 3 hours if conditions unsatisfied | +1 | +2 | Localized heat | Heat island effects |
| Temperature | **Cold Sink** | Elevation > 2000m, Current Temperature < (Average Surface Temperature - 5°C), Cloud Coverage < 20%, Nighttime | 3 hours if conditions unsatisfied | +2 | +1 | Localized cold | Cold sink effects |
| Temperature | **Thermal Shock** | Day/Night Temperature Swing > 35°C, Transitioning between Daytime/Nighttime, Surface Temperature Deviation > 8°C | 30 minutes if conditions unsatisfied | +6 | +3 | Severe temperature shock | Thermal shock damage |
| Temperature | **Temperature Oscillation** | Cyclic temperature variation, Amplitude > 8°C, Period 2-6 hours | 6 hours if conditions unsatisfied | +2 | +2 | Oscillating stress | Oscillating thermal effects |
| Temperature | **Thermal Boundary** | Sharp temperature change > 12°C over < 50m distance | 1 hour if conditions unsatisfied | +3 | +4 | Boundary temperature shock | Boundary energy utilization |
| Temperature | **Phase Transition Zone** | Current Temperature near 0°C (within ±5°C), Water present | 2 hours if conditions unsatisfied | +2 | +3 | Phase change effects | Phase transition benefits |
| Temperature | **Critical Temperature** | Current Temperature > 100°C OR < -50°C | 15 minutes if conditions unsatisfied | +12 | +7 | Critical thermal stress | Critical temperature effects |
| Wind | **Calm Air** | Current Wind Speed < 2 m/s | 1 hour if conditions unsatisfied | -1 | -1 | No wind effects | No wind power generation |
| Wind | **Light Breeze** | Current Wind Speed ≥ 2 m/s AND < 5 m/s | 2 hours if conditions unsatisfied | 0 | +1 | Minimal wind effects | Slight wind power generation |
| Wind | **Moderate Wind** | Current Wind Speed ≥ 5 m/s AND < 10 m/s | 1 hour if conditions unsatisfied | +1 | +3 | Minor movement difficulty | Good wind power generation |
| Wind | **Strong Wind** | Current Wind Speed ≥ 10 m/s AND < 15 m/s | 1 hour if conditions unsatisfied | +2 | +5 | Movement difficulty, minor stability issues | Excellent wind power generation |
| Wind | **High Wind** | Current Wind Speed ≥ 15 m/s AND < 25 m/s | 30 minutes if conditions unsatisfied | +4 | +6 | Significant movement difficulty, stability issues | High wind power generation |
| Wind | **Gale Force Wind** | Current Wind Speed ≥ 25 m/s AND < 35 m/s | 30 minutes if conditions unsatisfied | +6 | +7 | Severe movement difficulty, risk of being knocked over | Very high wind power generation |
| Wind | **Storm Force Wind** | Current Wind Speed ≥ 35 m/s AND < 50 m/s | 15 minutes if conditions unsatisfied | +10 | +8 | Extreme movement difficulty, high risk of injury | Extreme wind power generation |
| Wind | **Hurricane Force Wind** | Current Wind Speed ≥ 50 m/s | 10 minutes if conditions unsatisfied | +15 | +9 | Lethal wind speeds, structural damage risk | Maximum wind power generation |
| Wind | **Wind Gusts** | Current Wind Speed variation > 5 m/s within 30 seconds | 20 minutes if conditions unsatisfied | +2 | +2 | Unpredictable wind effects | Variable wind power generation |
| Wind | **Sustained Wind** | Current Wind Speed > 10 m/s for > 30 minutes | 1 hour if conditions unsatisfied | +3 | +4 | Continuous wind stress | Sustained wind power generation |
| Wind | **Wind Shear** | Wind direction change > 45° within 1 minute, Current Wind Speed > 8 m/s | 15 minutes if conditions unsatisfied | +4 | +3 | Sudden directional changes, stability issues | Wind shear energy effects |
| Wind | **Crosswind** | Wind direction perpendicular to movement, Current Wind Speed > 10 m/s | 1 hour if conditions unsatisfied | +2 | +2 | Lateral movement difficulty | Crosswind energy capture |
| Wind | **Headwind** | Wind direction opposite to movement, Current Wind Speed > 8 m/s | 1 hour if conditions unsatisfied | +1 | +1 | Forward movement resistance | Headwind energy effects |
| Wind | **Tailwind** | Wind direction same as movement, Current Wind Speed > 5 m/s | 1 hour if conditions unsatisfied | 0 | +2 | Movement assistance | Tailwind energy boost |
| Wind | **Wind Vortex** | Localized wind rotation, Current Wind Speed > 12 m/s, Atmospheric Turbulence > 70 | 20 minutes if conditions unsatisfied | +5 | +4 | Rotational forces, disorientation | Vortex energy effects |
| Wind | **Wind Lull** | Current Wind Speed drops from > 10 m/s to < 3 m/s within 5 minutes | 10 minutes if conditions unsatisfied | 0 | -2 | Sudden calm after wind | Wind power loss |
| Wind | **Microburst** | Sudden wind speed increase > 15 m/s within 1 minute, Current Wind Speed > 20 m/s | 5 minutes if conditions unsatisfied | +8 | +6 | Sudden extreme wind, high danger | Microburst energy spike |


---

## 📚 Related Documentation

- **[Planet Values](Planet-Values)** — The underlying measurements that trigger features
- **[Planetary Engineering](Planetary-Engineering)** — How to modify planet values and control features
- **[Engineering Progression](Engineering-Progression)** — Technology tiers required for feature control blocks

---

> **Planet Features** are the bridge between environmental conditions and gameplay effects. By understanding how planet values create features, players can predict, avoid, or harness these phenomena for survival and industrial advantage.

