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
| **Temperature** | Average Surface Temperature | °C | Temperature Regulators, Orbital Mirrors, Heat Sinks, Greenhouse Gas Injectors, Cryo Coolers | - None | Optimal: -20°C to 50°C |
| **Temperature** | Surface Temperature Deviation | °C | Temperature Regulators, Atmospheric Stabilizers | - None | Measures day/night variation |
| **Temperature** | Low Atmospheric Temperature | °C | Temperature Regulators, Atmospheric Processors | - None | High altitude temperature |
| **Temperature** | High Atmospheric Temperature | °C | Temperature Regulators, Atmospheric Processors | - None | Upper atmosphere temperature |
| **Temperature** | Day/Night Temperature Swing | °C | Temperature Regulators, Atmospheric Stabilizers, Cloud Coverage | - None | Difference between day max and night min |
| **Temperature** | Seasonal Temperature Variation | °C | Orbital Mirrors, Atmospheric Stabilizers | - None | Annual temperature range |
| **Temperature** | Core Temperature | °C | Core Stimulators (Tier 6) | - None | Planetary core heat (affects surface) |
| **Temperature** | Geothermal Gradient | °C/km | Core Stimulators, Geothermal Extractors | - None | Temperature increase with depth |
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
| **Atmospheric** | Fluorine Mass | % | Atmospheric Processors, Scrubbers, Gas Injectors | - None | Extremely toxic, reactive |
| **Atmospheric** | Neon Mass | % | Atmospheric Processors, Gas Injectors | - None | Inert, safe |
| **Atmospheric** | Krypton Mass | % | Atmospheric Processors, Gas Injectors | - None | Inert, safe |
| **Atmospheric** | Xenon Mass | % | Atmospheric Processors, Gas Injectors | - None | Inert, safe, anesthetic properties |
| **Atmospheric** | Radon Mass | % | Atmospheric Processors, Scrubbers, Radiation Shields | - None | Radioactive, toxic |
| **Atmospheric** | Surface Atmospheric Pressure | atm | Pressure Regulators, Atmospheric Compressors, Pressure Release Valves, Gravity Manipulators | - None | Optimal: 0.8–1.2 atm |
| **Atmospheric** | Atmospheric Density | kg/m³ | Atmospheric Compressors, Atmospheric Thickeners | - None | Affects pressure, heat retention |
| **Atmospheric** | Atmospheric Thickness | km | Atmospheric Thickeners, Atmospheric Processors | - None | Thicker = more protection, more mass |
| **Atmospheric** | Atmospheric Turbulence | Index (0-100) | Wind Generators, Wind Suppressors, Atmospheric Stabilizers | - None | Affects wind, storms, mixing |
| **Atmospheric** | Atmospheric Stability | Index (0-100) | Atmospheric Stabilizers, Temperature Regulators | - Current Wind Speed<br>- Current Pressure | Stable = less storms, but less mixing |
| **Atmospheric** | Ozone Layer Thickness | km | Ozone Generators, Atmospheric Processors | - None | Protects from UV radiation |
| **Atmospheric** | Ionization Level | % | Atmospheric Processors, Electrical Field Generators | - None | Affects electrical storms, plasma |
| **Atmospheric** | Particulate Matter Density | mg/m³ | Scrubbers, Filters, Atmospheric Processors | - None | Dust, pollution, affects visibility |
| **Atmospheric** | Aerosol Concentration | particles/cm³ | Scrubbers, Filters | - None | Fine particles, affects air quality |
| **Atmospheric** | Cloud Coverage | % | Cloud Generators, Atmospheric Processors | - None | Affects temperature, visibility |
| **Atmospheric** | Cloud Altitude | km | Atmospheric Processors | - None | Cloud height affects weather |
| **Atmospheric** | Atmospheric Circulation Speed | m/s | Wind Generators, Atmospheric Stabilizers | - None | Wind patterns, storm formation |
| **Atmospheric** | Jet Stream Strength | m/s | Atmospheric Processors | - None | High-altitude wind patterns |
| **Atmospheric** | Atmospheric Viscosity | Pa·s | Atmospheric Processors | - Current Pressure | Air resistance, affects movement |
| **Surface Composition** | Rock Density | % | Surface Modification Blocks, Terraforming Equipment | - None | Surface rock coverage |
| **Surface Composition** | Metallic Content | % | Surface Modification Blocks, Mining Operations | - None | Metallic surface, easier mining |
| **Surface Composition** | Ice Coverage | % | Ice Melters, Temperature Regulators, Water Injectors | - None | Water source, mobility issues |
| **Surface Composition** | Soil Quality | Index (0-100) | Soil Enrichment Blocks, Biological Systems | - None | Affects agriculture, construction |
| **Surface Composition** | Surface Albedo | Index (0-1) | Surface Modification Blocks, Reflective Coatings | - None | Reflectivity, affects temperature |
| **Surface Composition** | Surface Hardness | Index (0-100) | Surface Modification Blocks | - None | Affects mining, construction |
| **Surface Composition** | Erosion Rate | mm/year | Erosion Control Blocks, Surface Stabilizers | - Current Wind Speed | Surface degradation |
| **Core Composition** | Core Temperature | °C | Core Stimulators (Tier 6) | - None | Planetary core heat |
| **Core Composition** | Core Pressure | GPa | Core Stimulators (Tier 6) | - None | Core pressure |
| **Core Composition** | Core Density | g/cm³ | Core Stimulators (Tier 6) | - None | Core material density |
| **Core Composition** | Core Rotation Speed | rpm | Core Stimulators (Tier 6) | - None | Core dynamo, magnetic field |
| **Core Composition** | Mantle Temperature | °C | Core Stimulators (Tier 6) | - None | Mantle heat |
| **Water** | Liquid Water Coverage | % | Water Injectors, Water Extractors, Ice Melters | - None | Essential for life, but increases humidity |
| **Water** | Ice Coverage | % | Ice Melters, Temperature Regulators, Water Injectors | - None | Water source, mobility issues |
| **Water** | Water Salinity | ppt | Water Desalination Systems, Water Processors | - None | Salt content, affects usability |
| **Water** | Water pH | pH (0-14) | Water Processors, pH Controllers | - None | Acidity/alkalinity |
| **Water** | Water Temperature | °C | Temperature Regulators, Heat Exchangers | - None | Water body temperature |
| **Water** | Water Flow Rate | m³/s | Water Flow Controllers, Dams | - None | River/current speed, power potential |
| **Radiation** | Surface Radiation Level | Sv/h | Radiation Shields, Magnetic Field Generators, Atmospheric Thickeners | - None | Background radiation |
| **Radiation** | Solar Radiation Intensity | W/m² | Orbital Mirrors, Atmospheric Thickeners | - None | Solar energy input |
| **Radiation** | Cosmic Ray Intensity | particles/cm²/s | Magnetic Field Generators, Atmospheric Thickeners | - None | High-energy particles |
| **Radiation** | UV Radiation Index | Index (0-15) | Ozone Generators, Atmospheric Thickeners | - None | Ultraviolet exposure |
| **Radiation** | Gamma Ray Background | μSv/h | Radiation Shields, Magnetic Field Generators | - None | High-energy photons |
| **Radiation** | Neutron Flux | neutrons/cm²/s | Radiation Shields, Neutron Absorbers | - None | Neutron radiation |
| **Radiation** | Alpha Particle Flux | particles/cm²/s | Radiation Shields, Alpha Absorbers | - None | Alpha radiation |
| **Radiation** | Beta Particle Flux | particles/cm²/s | Radiation Shields, Beta Absorbers | - None | Beta radiation |
| **Radiation** | X-Ray Background | μSv/h | Radiation Shields, X-Ray Absorbers | - None | X-ray radiation |
| **Radiation** | Radioactive Decay Rate | Bq/kg | Radioactive Material Processors, Shielding | - None | Natural radioactivity |
| **Magnetic Field** | Magnetic Field Strength | T (Tesla) | Magnetic Field Generators, Core Stimulators | - None | Protects from radiation |
| **Magnetic Field** | Magnetic Field Stability | Index (0-100) | Magnetic Field Stabilizers, Core Stimulators | - None | Field fluctuation |
| **Magnetic Field** | Magnetic Pole Strength | T | Magnetic Field Generators, Core Stimulators | - None | Pole magnetic strength |
| **Magnetic Field** | Magnetic Field Inclination | degrees | Magnetic Field Generators | - None | Field angle |
| **Magnetic Field** | Magnetic Field Declination | degrees | Magnetic Field Generators | - None | Field orientation variation |
| **Magnetic Field** | Magnetic Reversal Frequency | events/million years | Core Stimulators (Tier 6) | - None | Pole reversal events |
| **Gravity** | Surface Gravity | g (Earth = 1.0) | Gravity Manipulators (Tier 6) | - None | Optimal: 0.8–1.2 g |
| **Gravity** | Gravity Variation | % | Gravity Manipulators (Tier 6) | - None | Regional gravity differences |
| **Gravity** | Tidal Force Strength | m/s² | Gravity Manipulators (Tier 6) | - None | Tidal effects from moons/stars |
| **Orbital** | Orbital Eccentricity | Index (0-1) | Orbital Stabilizers (Tier 6) | - None | Elliptical orbit = seasonal extremes |
| **Orbital** | Orbital Period | days | Orbital Stabilizers (Tier 6) | - None | Year length |
| **Orbital** | Stellar Distance | AU | Orbital Stabilizers (Tier 6) | - None | Distance from star, affects temperature |
| **Orbital** | Tidal Lock Status | Boolean (0/1) | Orbital Stabilizers (Tier 6) | - None | Extreme day/night sides |
| **Rotation** | Rotation Period | hours | Orbital Stabilizers (Tier 6) | - None | Day length, affects temperature |
| **Rotation** | Rotation Stability | Index (0-100) | Orbital Stabilizers (Tier 6) | - None | Rotation wobble |
| **Rotation** | Axial Tilt | degrees | Orbital Stabilizers (Tier 6) | - None | Seasonal variation, affects temperature |
| **Geological** | Volcanic Activity Level | Index (0-100) | Volcanic Suppressors (Tier 6), Core Stimulators | - None | Geothermal power, danger |
| **Geological** | Tectonic Activity Level | Index (0-100) | Tectonic Stabilizers (Tier 6) | - None | Earthquakes, mineral access |
| **Geological** | Seismic Activity Frequency | events/year | Seismic Dampeners (Tier 6) | - None | Earthquake frequency |
| **Geological** | Magma Chamber Depth | km | Core Stimulators, Volcanic Suppressors | - None | Volcanic risk, geothermal |
| **Stellar** | Stellar Type | Index (O=0 to M=9) | N/A (Cannot modify) | - None | Star classification, affects temperature |
| **Stellar** | Stellar Luminosity | L☉ (Solar units) | N/A (Cannot modify) | - None | Star brightness, affects temperature |
| **Stellar** | Solar Flare Frequency | events/month | Solar Flare Collectors, EMP Dampeners | - None | EMP, radiation bursts |
| **Stellar** | Solar Wind Intensity | particles/cm²/s | Magnetic Field Generators, Solar Wind Collectors | - None | Charged particle flux |
| **Electrical** | Atmospheric Charge Density | C/m³ | Electrical Field Generators, Charge Neutralizers | - None | Lightning, electrical storms |
| **Electrical** | Static Electricity Level | kV | Charge Neutralizers, Grounding Systems | - Current Humidity | Surface charge buildup |
| **Electrical** | Electromagnetic Interference | Index (0-100) | EMP Dampeners, Faraday Cages | - None | Affects electronics |
| **Electrical** | Lightning Frequency | strikes/km²/year | Lightning Collectors, Charge Neutralizers | - Current Humidity | Lightning activity |
| **Electrical** | Thunderstorm Frequency | events/month | Storm Controllers, Atmospheric Stabilizers | - Current Humidity | Storm activity |
| **Biological** | Microbial Life Presence | Index (0-100) | Biological Systems, Ecosystem Generators | - None | Ecosystem indicator |
| **Biological** | Organic Matter Content | % | Biological Systems, Soil Enrichment | - None | Soil/organic material |
| **Biological** | Toxin Level | Index (0-100) | Toxin Neutralizers, Biological Processors | - None | Natural toxins |
| **Biological** | Biomass Density | kg/m² | Biological Systems, Ecosystem Generators | - None | Living matter per area |
| **Time** | Year Length | days | Orbital Stabilizers (Tier 6) | - None | Orbital period |
| **Time** | Seasonal Cycle Length | days | Orbital Stabilizers (Tier 6) | - None | Season duration |
| **Energy** | Geothermal Energy Potential | MW/km² | Geothermal Extractors, Core Stimulators | - None | Geothermal power |
| **Energy** | Solar Energy Potential | W/m² | Orbital Mirrors, Solar Collectors | - None | Solar power potential |
| **Energy** | Wind Energy Potential | W/m² | Wind Generators, Wind Farms | - Current Wind Speed | Wind power potential |
| **Chemical** | Atmospheric Reactivity | Index (0-100) | Chemical Processors, Atmospheric Stabilizers | - None | Chemical reaction potential |
| **Chemical** | Oxidation Rate | Index (0-100) | Corrosion Inhibitors, Protective Coatings | - Current Humidity | Rust, corrosion speed |
| **Chemical** | pH Level (Surface) | pH (0-14) | pH Controllers, Chemical Processors | - None | Surface acidity/alkalinity |
| **Chemical** | Corrosion Rate | mm/year | Corrosion Inhibitors, Protective Coatings | - None | Material degradation |
| **Optical** | Visibility Range | km | Atmospheric Processors, Scrubbers, Filters | - None | Atmospheric clarity |
| **Optical** | Atmospheric Opacity | Index (0-100) | Atmospheric Processors, Scrubbers | - None | Light blocking |
| **Acoustic** | Noise Level | dB | Noise Dampeners, Sound Absorbers | - Current Wind Speed | Ambient sound level |

---

## 📚 Related Documentation

- **[ASEE Planetary Engineering](ASEE-Planetary-Engineering)** — How planet values are modified and used
- **[ASEE Engineering Progression](ASEE-Engineering-Progression)** — Technology tiers required for modification blocks
- **[What ASEE² Expands](What-ASEE-Expands)** — High-level overview of planetary engineering

---

> **Planet Values** form the foundation of planetary engineering. By understanding and modifying these values, players can transform worlds to optimize for habitability or industrial output.
