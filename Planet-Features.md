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

## 📋 Planet Features Table

> **Note**: "Current Temperature" and other environment calculations (like "Current Pressure", "Current Radiation", etc.) are computed from multiple planet values and player/gameplay variables. These represent the effective environmental conditions at a specific location and time. See [Environment Calculation](Environment-Calculation#environment-calculation) for details.

| Category | Feature Name | Trigger Conditions | Ends After | UH Δ | IND Δ | Effect on Players | Effect on Grids |
| -------- | ----------- | ------------------- | ------------------- | -------- | --------- | ---------------- | --------------- |
| Temperature | **Non-Habitable Temperature** | [Current Temperature](Environment-Calculation#current-temperature) < 0°C OR > 40°C | 2 hours if conditions unsatisfied | +5 | 0 | No Effect | No Effect |
| Temperature | **Optimal Temperature** | [Current Temperature](Environment-Calculation#current-temperature) ≥ 15°C AND ≤ 25°C | 1 hour if conditions unsatisfied | -2 | +1 | Comfortable, no thermal stress | Optimal operating conditions |
| Temperature | **Mild Heat** | [Current Temperature](Environment-Calculation#current-temperature) > 25°C AND ≤ 35°C | 3 hours if conditions unsatisfied | +1 | +2 | Minor discomfort | Slight efficiency boost |
| Temperature | **Moderate Heat** | [Current Temperature](Environment-Calculation#current-temperature) > 35°C AND ≤ 50°C | 2 hours if conditions unsatisfied | +3 | +4 | Heat stress, minor health drain | Production efficiency boost |
| Temperature | **Extreme Heat** | [Current Temperature](Environment-Calculation#current-temperature) > 50°C AND ≤ 80°C | 1 hour if conditions unsatisfied | +8 | +6 | Rapid health drain, suit overheating | Heat damage to exposed blocks |
| Temperature | **Lethal Heat** | [Current Temperature](Environment-Calculation#current-temperature) > 80°C | 30 minutes if conditions unsatisfied | +15 | +8 | Lethal without protection | Severe heat damage |
| Temperature | **Mild Cold** | [Current Temperature](Environment-Calculation#current-temperature) < 15°C AND ≥ 5°C | 3 hours if conditions unsatisfied | +1 | +1 | Minor discomfort | Minimal effects |
| Temperature | **Moderate Cold** | [Current Temperature](Environment-Calculation#current-temperature) < 5°C AND ≥ -10°C | 2 hours if conditions unsatisfied | +3 | +2 | Cold stress, minor health drain | Cooling benefits |
| Temperature | **Extreme Cold** | [Current Temperature](Environment-Calculation#current-temperature) < -10°C AND ≥ -40°C | 1 hour if conditions unsatisfied | +8 | +4 | Rapid health drain, freezing risk | Freezing damage |
| Temperature | **Lethal Cold** | [Current Temperature](Environment-Calculation#current-temperature) < -40°C | 30 minutes if conditions unsatisfied | +15 | +5 | Lethal without protection | Severe cold damage, freezing |
| Temperature | **Temperature Fluctuation** | [Day/Night Temperature Swing](Environment-Calculation#day-night-temperature-swing) > 20°C, [Surface Temperature Deviation](Environment-Calculation#surface-temperature-deviation) > 5°C | 1 hour if conditions unsatisfied | +2 | +1 | Temperature stress | Thermal cycling stress |
| Temperature | **Rapid Temperature Change** | [Day/Night Temperature Swing](Environment-Calculation#day-night-temperature-swing) > 40°C, [Surface Temperature Deviation](Environment-Calculation#surface-temperature-deviation) > 10°C, [Atmospheric Turbulence](Environment-Calculation#atmospheric-turbulence) > 60 | 30 minutes if conditions unsatisfied | +5 | +2 | Severe temperature shock | Thermal shock damage |
| Temperature | **Temperature Gradient** | [Geothermal Gradient](Environment-Calculation#geothermal-gradient) > 0.1°C/km, [Elevation](Environment-Calculation#player-and-gameplay-variables) > 1000m | 2 hours if conditions unsatisfied | +1 | +3 | Localized temperature effects | Gradient utilization |
| Temperature | **Temperature Inversion** | [Low Atmospheric Temperature](Environment-Calculation#low-atmospheric-temperature) < [High Atmospheric Temperature](Environment-Calculation#high-atmospheric-temperature) by > 10°C, [Current Wind Speed](Environment-Calculation#current-wind-speed) < 3 m/s | 4 hours if conditions unsatisfied | +2 | +3 | Air quality issues | Inversion processing benefits |
| Temperature | **Diurnal Temperature Variation** | [Day/Night Temperature Swing](Environment-Calculation#day-night-temperature-swing) > 30°C | 12 hours if conditions unsatisfied | +3 | +2 | Daily temperature stress | Daily thermal cycling |
| Temperature | **Thermal Equilibrium** | [Current Temperature](Environment-Calculation#current-temperature) 18-22°C, [Surface Temperature Deviation](Environment-Calculation#surface-temperature-deviation) < 2°C | 6 hours if conditions unsatisfied | -1 | +1 | Comfortable | Stable operations |
| Temperature | **Heat Accumulation** | [Current Temperature](Environment-Calculation#current-temperature) > 40°C, [Current Solar Irradiance](Environment-Calculation#current-solar-irradiance) > 1500 W/m², Daytime, Low elevation | 2 hours if conditions unsatisfied | +6 | +5 | Heat accumulation, health drain | Heat accumulation in blocks |
| Temperature | **Radiative Cooling** | [Current Temperature](Environment-Calculation#current-temperature) < 10°C, [Cloud Coverage](Environment-Calculation#cloud-coverage) < 20%, [Current Humidity](Environment-Calculation#current-humidity) < 2%, Nighttime, High elevation | 3 hours if conditions unsatisfied | +4 | +2 | Rapid cooling, cold stress | Cooling effects |
| Temperature | **Advective Heating** | [Current Wind Speed](Environment-Calculation#current-wind-speed) > 10 m/s, [Terrain Type](Environment-Calculation#player-and-gameplay-variables) = Desert OR Volcanic, Daytime, [Day/Night Temperature Swing](Environment-Calculation#day-night-temperature-swing) > 25°C | 1 hour if conditions unsatisfied | +3 | +3 | Wind-driven heat | Advective heat transfer |
| Temperature | **Advective Cooling** | [Current Wind Speed](Environment-Calculation#current-wind-speed) > 10 m/s, [Terrain Type](Environment-Calculation#player-and-gameplay-variables) = Ocean OR Ice, Any time, [Day/Night Temperature Swing](Environment-Calculation#day-night-temperature-swing) > 25°C | 1 hour if conditions unsatisfied | +3 | +2 | Wind-driven cold | Advective cooling |
| Temperature | **Convective Heating** | [Day/Night Temperature Swing](Environment-Calculation#day-night-temperature-swing) > 20°C, Low elevation, Daytime, [Current Temperature](Environment-Calculation#current-temperature) > [Average Surface Temperature](Environment-Calculation#average-surface-temperature) | 2 hours if conditions unsatisfied | +4 | +4 | Convective heat effects | Convective energy benefits |
| Temperature | **Thermal Stratification** | [Low Atmospheric Temperature](Environment-Calculation#low-atmospheric-temperature) < [High Atmospheric Temperature](Environment-Calculation#high-atmospheric-temperature) by > 15°C, [Current Wind Speed](Environment-Calculation#current-wind-speed) < 2 m/s | 4 hours if conditions unsatisfied | +2 | +3 | Layer-specific effects | Stratified processing |
| Temperature | **Surface Heat Island** | [Industrial Activity Level](Environment-Calculation#player-and-gameplay-variables) > Medium, [Current Temperature](Environment-Calculation#current-temperature) > ([Average Surface Temperature](Environment-Calculation#average-surface-temperature) + 5°C), Daytime, Low elevation | 3 hours if conditions unsatisfied | +1 | +2 | Localized heat | Heat island effects |
| Temperature | **Cold Sink** | [Elevation](Environment-Calculation#player-and-gameplay-variables) > 2000m, [Current Temperature](Environment-Calculation#current-temperature) < ([Average Surface Temperature](Environment-Calculation#average-surface-temperature) - 5°C), [Cloud Coverage](Environment-Calculation#cloud-coverage) < 20%, Nighttime | 3 hours if conditions unsatisfied | +2 | +1 | Localized cold | Cold sink effects |
| Temperature | **Thermal Shock** | [Day/Night Temperature Swing](Environment-Calculation#day-night-temperature-swing) > 35°C, [Time of Day](Environment-Calculation#player-and-gameplay-variables) = Dawn OR Dusk, [Surface Temperature Deviation](Environment-Calculation#surface-temperature-deviation) > 8°C | 30 minutes if conditions unsatisfied | +6 | +3 | Severe temperature shock | Thermal shock damage |
| Temperature | **Temperature Oscillation** | [Day/Night Temperature Swing](Environment-Calculation#day-night-temperature-swing) > 8°C, [Surface Temperature Deviation](Environment-Calculation#surface-temperature-deviation) > 5°C, [Rotation Period](Environment-Calculation#rotation-period) 2-6 hours | 6 hours if conditions unsatisfied | +2 | +2 | Oscillating stress | Oscillating thermal effects |
| Temperature | **Thermal Boundary** | Sharp temperature change > 12°C over < 50m distance | 1 hour if conditions unsatisfied | +3 | +4 | Boundary temperature shock | Boundary energy utilization |
| Temperature | **Phase Transition Zone** | [Current Temperature](Environment-Calculation#current-temperature) -5°C to 5°C, [Liquid Water Coverage](Environment-Calculation#liquid-water-coverage) > 0% | 2 hours if conditions unsatisfied | +2 | +3 | Phase change effects | Phase transition benefits |
| Temperature | **Critical Temperature** | [Current Temperature](Environment-Calculation#current-temperature) > 100°C OR < -50°C | 15 minutes if conditions unsatisfied | +12 | +7 | Critical thermal stress | Critical temperature effects |
| Wind | **Calm Air** | [Current Wind Speed](Environment-Calculation#current-wind-speed) < 2 m/s | 1 hour if conditions unsatisfied | -1 | -1 | No wind effects | No wind power generation |
| Wind | **Light Breeze** | [Current Wind Speed](Environment-Calculation#current-wind-speed) ≥ 2 m/s AND < 5 m/s | 2 hours if conditions unsatisfied | 0 | +1 | Minimal wind effects | Slight wind power generation |
| Wind | **Moderate Wind** | [Current Wind Speed](Environment-Calculation#current-wind-speed) ≥ 5 m/s AND < 10 m/s | 1 hour if conditions unsatisfied | +1 | +3 | Minor movement difficulty | Good wind power generation |
| Wind | **Strong Wind** | [Current Wind Speed](Environment-Calculation#current-wind-speed) ≥ 10 m/s AND < 15 m/s | 1 hour if conditions unsatisfied | +2 | +5 | Movement difficulty, minor stability issues | Excellent wind power generation |
| Wind | **High Wind** | [Current Wind Speed](Environment-Calculation#current-wind-speed) ≥ 15 m/s AND < 25 m/s | 30 minutes if conditions unsatisfied | +4 | +6 | Significant movement difficulty, stability issues | High wind power generation |
| Wind | **Gale Force Wind** | [Current Wind Speed](Environment-Calculation#current-wind-speed) ≥ 25 m/s AND < 35 m/s | 30 minutes if conditions unsatisfied | +6 | +7 | Severe movement difficulty, risk of being knocked over | Very high wind power generation |
| Wind | **Storm Force Wind** | [Current Wind Speed](Environment-Calculation#current-wind-speed) ≥ 35 m/s AND < 50 m/s | 15 minutes if conditions unsatisfied | +10 | +8 | Extreme movement difficulty, high risk of injury | Extreme wind power generation |
| Wind | **Hurricane Force Wind** | [Current Wind Speed](Environment-Calculation#current-wind-speed) ≥ 50 m/s | 10 minutes if conditions unsatisfied | +15 | +9 | Lethal wind speeds, structural damage risk | Maximum wind power generation |
| Wind | **Wind Gusts** | [Atmospheric Turbulence](Environment-Calculation#atmospheric-turbulence) > 70, [Current Wind Speed](Environment-Calculation#current-wind-speed) > 8 m/s | 20 minutes if conditions unsatisfied | +2 | +2 | Unpredictable wind effects | Variable wind power generation |
| Wind | **Sustained Wind** | [Current Wind Speed](Environment-Calculation#current-wind-speed) > 10 m/s, [Atmospheric Stability](Environment-Calculation#atmospheric-stability) < 30 | 1 hour if conditions unsatisfied | +3 | +4 | Continuous wind stress | Sustained wind power generation |
| Wind | **Wind Shear** | [Atmospheric Turbulence](Environment-Calculation#atmospheric-turbulence) > 60, [Current Wind Speed](Environment-Calculation#current-wind-speed) > 8 m/s, [Elevation](Environment-Calculation#player-and-gameplay-variables) > 1000m | 15 minutes if conditions unsatisfied | +4 | +3 | Sudden directional changes, stability issues | Wind shear energy effects |
| Wind | **Crosswind** | [Atmospheric Turbulence](Environment-Calculation#atmospheric-turbulence) > 50, [Current Wind Speed](Environment-Calculation#current-wind-speed) > 10 m/s | 1 hour if conditions unsatisfied | +2 | +2 | Lateral movement difficulty | Crosswind energy capture |
| Wind | **Headwind** | [Current Wind Speed](Environment-Calculation#current-wind-speed) > 8 m/s, [Atmospheric Circulation Speed](Environment-Calculation#atmospheric-circulation-speed) > 10 m/s | 1 hour if conditions unsatisfied | +1 | +1 | Forward movement resistance | Headwind energy effects |
| Wind | **Tailwind** | [Current Wind Speed](Environment-Calculation#current-wind-speed) > 5 m/s, [Atmospheric Circulation Speed](Environment-Calculation#atmospheric-circulation-speed) < 8 m/s | 1 hour if conditions unsatisfied | 0 | +2 | Movement assistance | Tailwind energy boost |
| Wind | **Wind Vortex** | [Atmospheric Turbulence](Environment-Calculation#atmospheric-turbulence) > 80, [Current Wind Speed](Environment-Calculation#current-wind-speed) > 12 m/s, [Jet Stream Strength](Environment-Calculation#jet-stream-strength) > 20 m/s | 20 minutes if conditions unsatisfied | +5 | +4 | Rotational forces, disorientation | Vortex energy effects |
| Wind | **Wind Lull** | [Current Wind Speed](Environment-Calculation#current-wind-speed) < 3 m/s, [Atmospheric Circulation Speed](Environment-Calculation#atmospheric-circulation-speed) < 5 m/s, [Atmospheric Stability](Environment-Calculation#atmospheric-stability) > 80 | 10 minutes if conditions unsatisfied | 0 | -2 | Sudden calm after wind | Wind power loss |
| Wind | **Microburst** | [Current Wind Speed](Environment-Calculation#current-wind-speed) > 20 m/s, [Atmospheric Turbulence](Environment-Calculation#atmospheric-turbulence) > 90, [Jet Stream Strength](Environment-Calculation#jet-stream-strength) > 30 m/s | 5 minutes if conditions unsatisfied | +8 | +6 | Sudden extreme wind, high danger | Microburst energy spike |


---

## 📚 Related Documentation

- **[Planet Values](Environment-Calculation)** — The underlying measurements that trigger features
- **[Planetary Engineering](Planetary-Engineering)** — How to modify planet values and control features
- **[Engineering Progression](Engineering-Progression)** — Technology tiers required for feature control blocks

---

> **Planet Features** are the bridge between environmental conditions and gameplay effects. By understanding how planet values create features, players can predict, avoid, or harness these phenomena for survival and industrial advantage.

