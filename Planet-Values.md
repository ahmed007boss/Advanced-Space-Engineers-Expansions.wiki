# 📊 ASEE² Planet Values

Planet values are the fundamental measurements that create the environmental conditions on a planet. Each value belongs to a **category** and has a specific **measurement name**. Values are modified by players using specialized blocks, and many values interact with each other.

> **Important**: Planet values do **not** directly affect the **Unhabitability Index** or **Industrial Index**. Instead, planet values create **features** (see [Planet Features](Planet-Features)), and features are what affect the indices. Planet values are used in feature trigger conditions and calculated variables.

---

## 🔢 Calculated Variables

Calculated variables are computed from multiple planet values and player/gameplay variables. These represent the effective environmental conditions at a specific location and time, and are used in feature trigger conditions.

| Calculated Variable | Unit | Calculation Formula | Notes |
|---------------------|------|---------------------|-------|
| **Current Temperature** | °C | `Average Surface Temperature + (Surface Temperature Deviation × sin(2π × Local Solar Time / Rotation Period)) + (Seasonal Temperature Variation × sin(2π × Day of Year / Year Length)) + (Geothermal Gradient × Elevation / 1000) - (0.0065 × Elevation) + (Solar Irradiance / 200) × (1 - Cloud Coverage / 100) × (1 - Surface Albedo) × I(Daytime)` | Combines base temperature, daily variation, seasonal variation, elevation effects, and solar heating. Elevation cooling: -0.0065°C per meter. Solar heating only during daytime. |
| **Current Pressure** | atm | `Surface Atmospheric Pressure × exp(-Elevation / (8.5 × (Current Temperature + 273.15) / 288.15))` | Barometric pressure formula accounting for elevation and temperature. |
| **Current Radiation** | Sv/h | `Surface Radiation Level × (1 - Magnetic Field Strength / 0.00005) × (1 - Atmospheric Thickness / 200) × (1 - Ozone Layer Thickness / 50) + (Solar Radiation Intensity / 1000) × I(Daytime) × (1 - Cloud Coverage / 100)` | Combines background radiation, magnetic field protection, atmospheric protection, and solar radiation during daytime. |
| **Current Humidity** | % | `Water Vapor Mass × (1 + 0.1 × I(Water Coverage > 20%)) × (1 - 0.2 × I(Elevation > 2000m))` | Base water vapor adjusted for nearby water and elevation effects. |
| **Current Wind Speed** | m/s | `Atmospheric Circulation Speed × (1 + 0.3 × I(Temperature differences > 15°C)) × (1 + 0.2 × I(Elevation > 1000m)) × (1 - 0.4 × I(Exposure = Sheltered))` | Base circulation speed modified by temperature gradients, elevation, and exposure. |
| **Current Visibility** | km | `Visibility Range × (1 - Particulate Matter Density / 100) × (1 - Aerosol Concentration / 10000) × (1 - Cloud Coverage / 100) × (1 - 0.5 × I(Humidity > 5%))` | Base visibility reduced by particulates, aerosols, clouds, and high humidity. |
| **Current Solar Irradiance** | W/m² | `Solar Radiation Intensity × (1 - Cloud Coverage / 100) × (1 - Atmospheric Thickness / 200) × sin(Solar Altitude) × I(Solar Altitude > 0) × (1 - Surface Albedo)` | Solar radiation at location accounting for clouds, atmosphere, sun angle, and surface reflectivity. |
| **Current Oxygen Level** | % | `Oxygen Mass × (1 - 0.1 × I(Elevation > 3000m)) × (1 - 0.05 × I(Underground Depth > 100m))` | Base oxygen adjusted for elevation and underground depth. |
| **Current Gravity** | g | `Surface Gravity × (1 + Gravity Variation / 100 × (Latitude / 90))` | Base gravity with regional variation based on latitude. |
| **Current pH** | pH | `pH Level (Surface) + 0.5 × I(Water Coverage > 50%) × (Water pH - pH Level (Surface))` | Surface pH adjusted if in water-rich area. |

> **Note**: In formulas above:
> - **I(condition)**: Indicator function (1 if condition is true, 0 if false)
> - **sin()**: Sine function for periodic variations
> - **exp()**: Exponential function
> - **Daytime**: True when Solar Altitude > 0
> - All planet values and player/gameplay variables are referenced by their names from the tables above

---

## 📋 Planet Values Table

| Category | Value Name | Unit | Modification Methods | Affected By | Notes |
|----------|------------|------|---------------------|-------------|-------|
| **Temperature** | Average Surface Temperature | °C | Temperature Regulators, Orbital Mirrors, Heat Sinks, Greenhouse Gas Injectors, Cryo Coolers | - Carbon Dioxide Mass<br>- Methane Mass<br>- Nitrous Oxide Mass<br>- Atmospheric Density<br>- Surface Albedo<br>- Stellar Distance<br>- Cloud Coverage | Optimal: -20°C to 50°C |
| **Temperature** | Surface Temperature Deviation | °C | Temperature Regulators, Atmospheric Stabilizers | - Rotation Period<br>- Axial Tilt<br>- Cloud Coverage | Measures day/night variation |
| **Temperature** | Low Atmospheric Temperature | °C | Temperature Regulators, Atmospheric Processors | - Average Surface Temperature<br>- Atmospheric Thickness | High altitude temperature |
| **Temperature** | High Atmospheric Temperature | °C | Temperature Regulators, Atmospheric Processors | - Average Surface Temperature<br>- Solar Radiation Intensity<br>- Atmospheric Thickness | Upper atmosphere temperature |
| **Temperature** | Day/Night Temperature Swing | °C | Temperature Regulators, Atmospheric Stabilizers, Cloud Coverage | - Rotation Period<br>- Atmospheric Thickness<br>- Surface Albedo | Difference between day max and night min |
| **Temperature** | Seasonal Temperature Variation | °C | Orbital Mirrors, Atmospheric Stabilizers | - Orbital Eccentricity<br>- Axial Tilt<br>- Stellar Distance | Annual temperature range |
| **Temperature** | Geothermal Gradient | °C/km | Core Stimulators, Geothermal Extractors | - Core Temperature | Temperature increase with depth |
| **Temperature** | Temperature Inversion Frequency | events/month | Atmospheric Stabilizers, Wind Generators | - Current Wind Speed<br>- Current Pressure | Traps pollutants, affects air quality |
| **Temperature** | Heat Capacity | J/(kg·K) | Surface Modification Blocks | - Surface Albedo<br>- Liquid Water Coverage | Surface material heat retention |
| **Temperature** | Thermal Conductivity | W/(m·K) | Surface Modification Blocks | - Metallic Content | Heat transfer rate |
| **Atmospheric** | Oxygen Mass | % | Atmospheric Processors, Chemical Refineries, Gas Injectors | - Microbial Life Presence<br>- Liquid Water Coverage | Optimal: 15–25% (more = flammable/unlivable) |
| **Atmospheric** | Carbon Dioxide Mass | % | Atmospheric Processors, Chemical Refineries, Gas Injectors, Production Blocks (side effect) | - Volcanic Activity Level<br>- Microbial Life Presence | Toxic above 0.5%, greenhouse gas, affects temperature |
| **Atmospheric** | Nitrogen Mass | % | Atmospheric Processors, Gas Injectors | - Surface Atmospheric Pressure<br>- Microbial Life Presence | Optimal: 50–80% |
| **Atmospheric** | Methane Mass | % | Atmospheric Processors, Gas Injectors | - Microbial Life Presence<br>- Volcanic Activity Level<br>- Average Surface Temperature | Toxic, flammable, greenhouse gas, affects temperature |
| **Atmospheric** | Sulfur Dioxide Mass | % | Atmospheric Processors, Scrubbers, Gas Injectors | - Volcanic Activity Level<br>- Core Temperature | Corrosive, toxic, creates acid rain |
| **Atmospheric** | Hydrogen Mass | % | Atmospheric Processors, Gas Injectors, Electrolyzers | - Liquid Water Coverage | Asphyxiant, explosive, fuel source |
| **Atmospheric** | Argon Mass | % | Atmospheric Processors, Gas Injectors | - Surface Atmospheric Pressure<br>- Core Temperature | Inert, safe, prevents oxidation |
| **Atmospheric** | Helium Mass | % | Atmospheric Processors, Gas Injectors | - Core Temperature<br>- Radioactive Decay Rate | Inert, safe, excellent cooling |
| **Atmospheric** | Chlorine Mass | % | Atmospheric Processors, Scrubbers, Gas Injectors | - Volcanic Activity Level | Highly toxic, corrosive, chemical processing |
| **Atmospheric** | Ammonia Mass | % | Atmospheric Processors, Scrubbers, Gas Injectors | - Microbial Life Presence | Toxic, corrosive, fertilizer |
| **Atmospheric** | Water Vapor Mass | % | Humidity Controllers, Water Injectors, Water Extractors | - Liquid Water Coverage<br>- Average Surface Temperature<br>- Water Temperature | Humidity affects rust, optimal: 1–3% |
| **Atmospheric** | Carbon Monoxide Mass | % | Atmospheric Processors, Scrubbers | - Volcanic Activity Level | Toxic, asphyxiant |
| **Atmospheric** | Ozone Mass | % | Atmospheric Processors, Ozone Generators | - UV Radiation Index<br>- Solar Radiation Intensity | Protective layer, but toxic at surface |
| **Atmospheric** | Nitrous Oxide Mass | % | Atmospheric Processors, Scrubbers | - Microbial Life Presence | Greenhouse gas, anesthetic, affects temperature |
| **Atmospheric** | Fluorine Mass | % | Atmospheric Processors, Scrubbers, Gas Injectors | - Volcanic Activity Level | Extremely toxic, reactive |
| **Atmospheric** | Neon Mass | % | Atmospheric Processors, Gas Injectors | - Surface Atmospheric Pressure | Inert, safe |
| **Atmospheric** | Krypton Mass | % | Atmospheric Processors, Gas Injectors | - Surface Atmospheric Pressure | Inert, safe |
| **Atmospheric** | Xenon Mass | % | Atmospheric Processors, Gas Injectors | - Surface Atmospheric Pressure | Inert, safe, anesthetic properties |
| **Atmospheric** | Radon Mass | % | Atmospheric Processors, Scrubbers, Radiation Shields | - Core Temperature<br>- Radioactive Decay Rate | Radioactive, toxic |
| **Atmospheric** | Surface Atmospheric Pressure | atm | Pressure Regulators, Atmospheric Compressors, Pressure Release Valves, Gravity Manipulators | - Surface Gravity<br>- Atmospheric Density<br>- Atmospheric Thickness<br>- Average Surface Temperature | Optimal: 0.8–1.2 atm |
| **Atmospheric** | Atmospheric Density | kg/m³ | Atmospheric Compressors, Atmospheric Thickeners | - Surface Atmospheric Pressure<br>- Average Surface Temperature | Affects pressure, heat retention |
| **Atmospheric** | Atmospheric Thickness | km | Atmospheric Thickeners, Atmospheric Processors | - Surface Gravity<br>- Stellar Distance<br>- Magnetic Field Strength | Thicker = more protection, more mass |
| **Atmospheric** | Atmospheric Turbulence | Index (0-100) | Wind Generators, Wind Suppressors, Atmospheric Stabilizers | - Day/Night Temperature Swing<br>- Surface Temperature Deviation<br>- Rotation Period | Affects wind, storms, mixing |
| **Atmospheric** | Atmospheric Stability | Index (0-100) | Atmospheric Stabilizers, Temperature Regulators | - Day/Night Temperature Swing<br>- Current Wind Speed<br>- Current Pressure | Stable = less storms, but less mixing |
| **Atmospheric** | Ozone Layer Thickness | km | Ozone Generators, Atmospheric Processors | - UV Radiation Index<br>- Solar Radiation Intensity<br>- Atmospheric Charge Density | Protects from UV radiation |
| **Atmospheric** | Ionization Level | % | Atmospheric Processors, Electrical Field Generators | - Solar Radiation Intensity<br>- Cosmic Ray Intensity<br>- Atmospheric Charge Density | Affects electrical storms, plasma |
| **Atmospheric** | Particulate Matter Density | mg/m³ | Scrubbers, Filters, Atmospheric Processors | - Volcanic Activity Level<br>- Current Wind Speed | Dust, pollution, affects visibility |
| **Atmospheric** | Aerosol Concentration | particles/cm³ | Scrubbers, Filters | - Volcanic Activity Level<br>- Cloud Coverage | Fine particles, affects air quality |
| **Atmospheric** | Cloud Coverage | % | Cloud Generators, Atmospheric Processors | - Water Vapor Mass<br>- Average Surface Temperature<br>- Atmospheric Stability | Affects temperature, visibility |
| **Atmospheric** | Cloud Altitude | km | Atmospheric Processors | - Average Surface Temperature<br>- Water Vapor Mass<br>- Atmospheric Stability | Cloud height affects weather |
| **Atmospheric** | Atmospheric Circulation Speed | m/s | Wind Generators, Atmospheric Stabilizers | - Day/Night Temperature Swing<br>- Surface Temperature Deviation<br>- Rotation Period | Wind patterns, storm formation |
| **Atmospheric** | Jet Stream Strength | m/s | Atmospheric Processors | - Day/Night Temperature Swing<br>- Rotation Period<br>- Atmospheric Thickness | High-altitude wind patterns |
| **Atmospheric** | Atmospheric Viscosity | Pa·s | Atmospheric Processors | - Average Surface Temperature<br>- Current Pressure | Air resistance, affects movement |
| **Surface Composition** | Rock Density | % | Surface Modification Blocks, Terraforming Equipment | - Tectonic Activity Level<br>- Volcanic Activity Level | Surface rock coverage |
| **Surface Composition** | Metallic Content | % | Surface Modification Blocks, Mining Operations | - Core Temperature<br>- Tectonic Activity Level | Metallic surface, easier mining |
| **Surface Composition** | Ice Coverage | % | Ice Melters, Temperature Regulators, Water Injectors | - Average Surface Temperature<br>- Stellar Distance<br>- Liquid Water Coverage | Water source, mobility issues |
| **Surface Composition** | Soil Quality | Index (0-100) | Soil Enrichment Blocks, Biological Systems | - Liquid Water Coverage<br>- Microbial Life Presence<br>- Organic Matter Content | Affects agriculture, construction |
| **Surface Composition** | Surface Albedo | Index (0-1) | Surface Modification Blocks, Reflective Coatings | - Ice Coverage<br>- Rock Density<br>- Cloud Coverage | Reflectivity, affects temperature |
| **Surface Composition** | Surface Hardness | Index (0-100) | Surface Modification Blocks | - Rock Density<br>- Metallic Content<br>- Tectonic Activity Level | Affects mining, construction |
| **Surface Composition** | Erosion Rate | mm/year | Erosion Control Blocks, Surface Stabilizers | - Current Wind Speed<br>- Liquid Water Coverage<br>- Tectonic Activity Level | Surface degradation |
| **Core Composition** | Core Temperature | °C | Core Stimulators (Tier 6) | - Stellar Type<br>- Surface Gravity<br>- Radioactive Decay Rate | Planetary core heat |
| **Core Composition** | Core Pressure | GPa | Core Stimulators (Tier 6) | - Surface Gravity<br>- Core Temperature | Core pressure |
| **Core Composition** | Core Density | g/cm³ | Core Stimulators (Tier 6) | - Core Temperature<br>- Surface Gravity | Core material density |
| **Core Composition** | Core Rotation Speed | rpm | Core Stimulators (Tier 6) | - Surface Gravity<br>- Core Temperature | Core dynamo, magnetic field |
| **Core Composition** | Mantle Temperature | °C | Core Stimulators (Tier 6) | - Core Temperature<br>- Geothermal Gradient | Mantle heat |
| **Water** | Liquid Water Coverage | % | Water Injectors, Water Extractors, Ice Melters | - Average Surface Temperature<br>- Ice Coverage | Essential for life, but increases humidity |
| **Water** | Ice Coverage | % | Ice Melters, Temperature Regulators, Water Injectors | - Average Surface Temperature<br>- Stellar Distance<br>- Liquid Water Coverage | Water source, mobility issues |
| **Water** | Water Salinity | ppt | Water Desalination Systems, Water Processors | - Tectonic Activity Level<br>- Liquid Water Coverage | Salt content, affects usability |
| **Water** | Water pH | pH (0-14) | Water Processors, pH Controllers | - Sulfur Dioxide Mass<br>- Carbon Dioxide Mass<br>- Tectonic Activity Level | Acidity/alkalinity |
| **Water** | Water Temperature | °C | Temperature Regulators, Heat Exchangers | - Average Surface Temperature<br>- Solar Radiation Intensity<br>- Geothermal Gradient | Water body temperature |
| **Water** | Water Flow Rate | m³/s | Water Flow Controllers, Dams | - Surface Gravity<br>- Liquid Water Coverage | River/current speed, power potential |
| **Radiation** | Surface Radiation Level | Sv/h | Radiation Shields, Magnetic Field Generators, Atmospheric Thickeners | - Cosmic Ray Intensity<br>- Solar Radiation Intensity<br>- Radioactive Decay Rate<br>- Magnetic Field Strength | Background radiation |
| **Radiation** | Solar Radiation Intensity | W/m² | Orbital Mirrors, Atmospheric Thickeners | - Stellar Luminosity<br>- Stellar Distance<br>- Atmospheric Thickness<br>- Ozone Layer Thickness | Solar energy input |
| **Radiation** | Cosmic Ray Intensity | particles/cm²/s | Magnetic Field Generators, Atmospheric Thickeners | - Stellar Distance<br>- Magnetic Field Strength<br>- Atmospheric Thickness | High-energy particles |
| **Radiation** | UV Radiation Index | Index (0-15) | Ozone Generators, Atmospheric Thickeners | - Solar Radiation Intensity<br>- Ozone Layer Thickness<br>- Stellar Distance | Ultraviolet exposure |
| **Radiation** | Gamma Ray Background | μSv/h | Radiation Shields, Magnetic Field Generators | - Radioactive Decay Rate<br>- Cosmic Ray Intensity | High-energy photons |
| **Radiation** | Neutron Flux | neutrons/cm²/s | Radiation Shields, Neutron Absorbers | - Cosmic Ray Intensity<br>- Radioactive Decay Rate | Neutron radiation |
| **Radiation** | Alpha Particle Flux | particles/cm²/s | Radiation Shields, Alpha Absorbers | - Radioactive Decay Rate<br>- Radon Mass | Alpha radiation |
| **Radiation** | Beta Particle Flux | particles/cm²/s | Radiation Shields, Beta Absorbers | - Radioactive Decay Rate | Beta radiation |
| **Radiation** | X-Ray Background | μSv/h | Radiation Shields, X-Ray Absorbers | - Solar Flare Frequency<br>- Cosmic Ray Intensity | X-ray radiation |
| **Radiation** | Radioactive Decay Rate | Bq/kg | Radioactive Material Processors, Shielding | - Core Temperature<br>- Tectonic Activity Level | Natural radioactivity |
| **Magnetic Field** | Magnetic Field Strength | T (Tesla) | Magnetic Field Generators, Core Stimulators | - Core Rotation Speed<br>- Core Temperature<br>- Surface Gravity | Protects from radiation |
| **Magnetic Field** | Magnetic Field Stability | Index (0-100) | Magnetic Field Stabilizers, Core Stimulators | - Core Rotation Speed<br>- Magnetic Field Strength<br>- Solar Wind Intensity | Field fluctuation |
| **Magnetic Field** | Magnetic Pole Strength | T | Magnetic Field Generators, Core Stimulators | - Magnetic Field Strength<br>- Core Temperature | Pole magnetic strength |
| **Magnetic Field** | Magnetic Field Inclination | degrees | Magnetic Field Generators | - Magnetic Field Strength<br>- Core Rotation Speed | Field angle |
| **Magnetic Field** | Magnetic Field Declination | degrees | Magnetic Field Generators | - Magnetic Field Strength<br>- Core Rotation Speed | Field orientation variation |
| **Magnetic Field** | Magnetic Reversal Frequency | events/million years | Core Stimulators (Tier 6) | - Core Rotation Speed<br>- Core Temperature | Pole reversal events |
| **Gravity** | Surface Gravity | g (Earth = 1.0) | Gravity Manipulators (Tier 6) | - Core Density | Optimal: 0.8–1.2 g |
| **Gravity** | Gravity Variation | % | Gravity Manipulators (Tier 6) | - Tectonic Activity Level<br>- Core Density | Regional gravity differences |
| **Gravity** | Tidal Force Strength | m/s² | Gravity Manipulators (Tier 6) | - Orbital Period<br>- Stellar Distance | Tidal effects from moons/stars |
| **Orbital** | Orbital Eccentricity | Index (0-1) | Orbital Stabilizers (Tier 6) | - Stellar Type | Elliptical orbit = seasonal extremes |
| **Orbital** | Orbital Period | days | Orbital Stabilizers (Tier 6) | - Stellar Distance<br>- Stellar Type | Year length |
| **Orbital** | Stellar Distance | AU | Orbital Stabilizers (Tier 6) | - Stellar Type | Distance from star, affects temperature |
| **Orbital** | Tidal Lock Status | Boolean (0/1) | Orbital Stabilizers (Tier 6) | - Stellar Distance<br>- Rotation Period | Extreme day/night sides |
| **Rotation** | Rotation Period | hours | Orbital Stabilizers (Tier 6) | - Tidal Force Strength | Day length, affects temperature |
| **Rotation** | Rotation Stability | Index (0-100) | Core Stimulators (Tier 6) | - Tidal Force Strength<br>- Core Density | Rotation wobble |
| **Rotation** | Axial Tilt | degrees | Orbital Stabilizers (Tier 6) | - Tidal Force Strength | Seasonal variation, affects temperature |
| **Geological** | Volcanic Activity Level | Index (0-100) | Volcanic Suppressors (Tier 6), Core Stimulators | - Core Temperature | Geothermal power, danger |
| **Geological** | Tectonic Activity Level | Index (0-100) | Tectonic Stabilizers (Tier 6) | - Core Temperature<br>- Mantle Temperature | Earthquakes, mineral access |
| **Geological** | Seismic Activity Frequency | events/year | Seismic Dampeners (Tier 6) | - Tectonic Activity Level | Earthquake frequency |
| **Geological** | Magma Chamber Depth | km | Core Stimulators, Volcanic Suppressors | - Core Temperature<br>- Volcanic Activity Level | Volcanic risk, geothermal |
| **Stellar** | Stellar Type | Index (O=0 to M=9) | N/A (Cannot modify) | - None | Star classification, affects temperature |
| **Stellar** | Stellar Luminosity | L☉ (Solar units) | N/A (Cannot modify) | - Stellar Type | Star brightness, affects temperature |
| **Stellar** | Solar Flare Frequency | events/month | Solar Flare Collectors, EMP Dampeners | - Stellar Type | EMP, radiation bursts |
| **Stellar** | Solar Wind Intensity | particles/cm²/s | Magnetic Field Generators, Solar Wind Collectors | - Stellar Luminosity<br>- Stellar Distance | Charged particle flux |
| **Electrical** | Atmospheric Charge Density | C/m³ | Electrical Field Generators, Charge Neutralizers | - Ionization Level<br>- Solar Wind Intensity | Lightning, electrical storms |
| **Electrical** | Static Electricity Level | kV | Charge Neutralizers, Grounding Systems | - Atmospheric Charge Density<br>- Surface Albedo<br>- Current Humidity | Surface charge buildup |
| **Electrical** | Electromagnetic Interference | Index (0-100) | EMP Dampeners, Faraday Cages | - Solar Flare Frequency<br>- Atmospheric Charge Density | Affects electronics |
| **Electrical** | Lightning Frequency | strikes/km²/year | Lightning Collectors, Charge Neutralizers | - Atmospheric Charge Density<br>- Atmospheric Stability<br>- Current Humidity | Lightning activity |
| **Electrical** | Thunderstorm Frequency | events/month | Storm Controllers, Atmospheric Stabilizers | - Atmospheric Stability<br>- Current Humidity<br>- Day/Night Temperature Swing | Storm activity |
| **Biological** | Microbial Life Presence | Index (0-100) | Biological Systems, Ecosystem Generators | - Liquid Water Coverage<br>- Average Surface Temperature<br>- Oxygen Mass | Ecosystem indicator |
| **Biological** | Organic Matter Content | % | Biological Systems, Soil Enrichment | - Liquid Water Coverage<br>- Microbial Life Presence | Soil/organic material |
| **Biological** | Toxin Level | Index (0-100) | Toxin Neutralizers, Biological Processors | - Volcanic Activity Level<br>- Microbial Life Presence | Natural toxins |
| **Biological** | Biomass Density | kg/m² | Biological Systems, Ecosystem Generators | - Microbial Life Presence<br>- Organic Matter Content<br>- Liquid Water Coverage | Living matter per area |
| **Time** | Year Length | days | Orbital Stabilizers (Tier 6) | - Orbital Period<br>- Stellar Distance | Orbital period |
| **Time** | Seasonal Cycle Length | days | Orbital Stabilizers (Tier 6) | - Orbital Period<br>- Axial Tilt | Season duration |
| **Energy** | Geothermal Energy Potential | MW/km² | Geothermal Extractors, Core Stimulators | - Core Temperature<br>- Geothermal Gradient | Geothermal power |
| **Energy** | Solar Energy Potential | W/m² | Orbital Mirrors, Solar Collectors | - Solar Radiation Intensity<br>- Cloud Coverage<br>- Atmospheric Thickness | Solar power potential |
| **Energy** | Wind Energy Potential | W/m² | Wind Generators, Wind Farms | - Atmospheric Circulation Speed<br>- Atmospheric Turbulence | Wind power potential |
| **Chemical** | Atmospheric Reactivity | Index (0-100) | Chemical Processors, Atmospheric Stabilizers | - Average Surface Temperature<br>- Ionization Level | Chemical reaction potential |
| **Chemical** | Oxidation Rate | Index (0-100) | Corrosion Inhibitors, Protective Coatings | - Oxygen Mass<br>- Current Humidity<br>- Average Surface Temperature | Rust, corrosion speed |
| **Chemical** | pH Level (Surface) | pH (0-14) | pH Controllers, Chemical Processors | - Sulfur Dioxide Mass<br>- Carbon Dioxide Mass<br>- Water pH | Surface acidity/alkalinity |
| **Chemical** | Corrosion Rate | mm/year | Corrosion Inhibitors, Protective Coatings | - Oxidation Rate<br>- Current Humidity<br>- Sulfur Dioxide Mass | Material degradation |
| **Optical** | Visibility Range | km | Atmospheric Processors, Scrubbers, Filters | - Particulate Matter Density<br>- Aerosol Concentration<br>- Cloud Coverage<br>- Current Humidity | Atmospheric clarity |
| **Optical** | Atmospheric Opacity | Index (0-100) | Atmospheric Processors, Scrubbers | - Particulate Matter Density<br>- Cloud Coverage<br>- Aerosol Concentration | Light blocking |
| **Acoustic** | Noise Level | dB | Noise Dampeners, Sound Absorbers | - Atmospheric Circulation Speed<br>- Tectonic Activity Level | Ambient sound level |

---

## 📚 Related Documentation

- **[Planetary Engineering](Planetary-Engineering)** — How planet values are modified and used
- **[Engineering Progression](Engineering-Progression)** — Technology tiers required for modification blocks
- **[What ASEE² Expands](What-ASEE-Expands)** — High-level overview of planetary engineering

---

> **Planet Values** form the foundation of planetary engineering. By understanding and modifying these values, players can transform worlds to optimize for habitability or industrial output.
