# 📊 ASEE² Planet Values

Planet values are the fundamental measurements that create the environmental conditions on a planet. Each value belongs to a **category** and has a specific **measurement name**. Values are modified by players using specialized blocks, and many values interact with each other.

> **Important**: Planet values do **not** directly affect the **Unhabitability Index** or **Industrial Index**. Instead, planet values create **features** (see [Planet Features](Planet-Features)), and features are what affect the indices. Planet values are used in feature trigger conditions and calculated variables.

---

<a id="calculated-variables"></a>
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

<a id="planet-values-table"></a>
## 📋 Planet Values Table

| Category | Value Name | Unit | Modification Methods | Affected By | Notes |
| ---------- | ------------ | ------ | --------------------- | ------------- | ------- |
<a id="average-surface-temperature"></a>
| **Temperature** | Average Surface Temperature | °C | Temperature Regulators, Orbital Mirrors, Heat Sinks, Greenhouse Gas Injectors, Cryo Coolers | - [Carbon Dioxide Mass](Planet-Values#carbon-dioxide-mass) <br> - [Methane Mass](Planet-Values#methane-mass) <br> - [Nitrous Oxide Mass](Planet-Values#nitrous-oxide-mass) <br> - [Atmospheric Density](Planet-Values#atmospheric-density) <br> - [Surface Albedo](Planet-Values#surface-albedo) <br> - [Stellar Distance](Planet-Values#stellar-distance) <br> - [Cloud Coverage](Planet-Values#cloud-coverage) | Optimal: -20°C to 50°C |
<a id="surface-temperature-deviation"></a>
| **Temperature** | Surface Temperature Deviation | °C | Temperature Regulators, Atmospheric Stabilizers | - [Rotation Period](Planet-Values#rotation-period) <br> - [Axial Tilt](Planet-Values#axial-tilt) <br> - [Cloud Coverage](Planet-Values#cloud-coverage) | Measures day/night variation |
<a id="low-atmospheric-temperature"></a>
| **Temperature** | Low Atmospheric Temperature | °C | Temperature Regulators, Atmospheric Processors | - [Average Surface Temperature](Planet-Values#average-surface-temperature) <br> - [Atmospheric Thickness](Planet-Values#atmospheric-thickness) | High altitude temperature |
<a id="high-atmospheric-temperature"></a>
| **Temperature** | High Atmospheric Temperature | °C | Temperature Regulators, Atmospheric Processors | - [Average Surface Temperature](Planet-Values#average-surface-temperature) <br> - [Solar Radiation Intensity](Planet-Values#solar-radiation-intensity) <br> - [Atmospheric Thickness](Planet-Values#atmospheric-thickness) | Upper atmosphere temperature |
<a id="day-night-temperature-swing"></a>
| **Temperature** | Day/Night Temperature Swing | °C | Temperature Regulators, Atmospheric Stabilizers, Cloud Coverage | - [Rotation Period](Planet-Values#rotation-period) <br> - [Atmospheric Thickness](Planet-Values#atmospheric-thickness) <br> - [Surface Albedo](Planet-Values#surface-albedo) | Difference between day max and night min |
<a id="seasonal-temperature-variation"></a>
| **Temperature** | Seasonal Temperature Variation | °C | Orbital Mirrors, Atmospheric Stabilizers | - [Orbital Eccentricity](Planet-Values#orbital-eccentricity) <br> - [Axial Tilt](Planet-Values#axial-tilt) <br> - [Stellar Distance](Planet-Values#stellar-distance) | Annual temperature range |
<a id="geothermal-gradient"></a>
| **Temperature** | Geothermal Gradient | °C/km | Core Stimulators, Geothermal Extractors | - [Core Temperature](Planet-Values#core-temperature) | Temperature increase with depth |
<a id="temperature-inversion-frequency"></a>
| **Temperature** | Temperature Inversion Frequency | events/month | Atmospheric Stabilizers, Wind Generators | - [Atmospheric Circulation Speed](Planet-Values#atmospheric-circulation-speed) <br> - [Surface Atmospheric Pressure](Planet-Values#surface-atmospheric-pressure) | Traps pollutants, affects air quality |
<a id="heat-capacity"></a>
| **Temperature** | Heat Capacity | J/(kg·K) | Surface Modification Blocks | - [Surface Albedo](Planet-Values#surface-albedo) <br> - [Liquid Water Coverage](Planet-Values#liquid-water-coverage) | Surface material heat retention |
<a id="thermal-conductivity"></a>
| **Temperature** | Thermal Conductivity | W/(m·K) | Surface Modification Blocks | - [Metallic Content](Planet-Values#metallic-content) | Heat transfer rate |
<a id="oxygen-mass"></a>
| **Atmospheric** | Oxygen Mass | % | Atmospheric Processors, Chemical Refineries, Gas Injectors | - [Microbial Life Presence](Planet-Values#microbial-life-presence) <br> - [Liquid Water Coverage](Planet-Values#liquid-water-coverage) | Optimal: 15–25% (more = flammable/unlivable) |
<a id="carbon-dioxide-mass"></a>
| **Atmospheric** | Carbon Dioxide Mass | % | Atmospheric Processors, Chemical Refineries, Gas Injectors, Production Blocks (side effect) | - [Volcanic Activity Level](Planet-Values#volcanic-activity-level) <br> - [Microbial Life Presence](Planet-Values#microbial-life-presence) | Toxic above 0.5%, greenhouse gas, affects temperature |
<a id="nitrogen-mass"></a>
| **Atmospheric** | Nitrogen Mass | % | Atmospheric Processors, Gas Injectors | - [Surface Atmospheric Pressure](Planet-Values#surface-atmospheric-pressure) <br> - [Microbial Life Presence](Planet-Values#microbial-life-presence) | Optimal: 50–80% |
<a id="methane-mass"></a>
| **Atmospheric** | Methane Mass | % | Atmospheric Processors, Gas Injectors | - [Microbial Life Presence](Planet-Values#microbial-life-presence) <br> - [Volcanic Activity Level](Planet-Values#volcanic-activity-level) <br> - [Average Surface Temperature](Planet-Values#average-surface-temperature) | Toxic, flammable, greenhouse gas, affects temperature |
<a id="sulfur-dioxide-mass"></a>
| **Atmospheric** | Sulfur Dioxide Mass | % | Atmospheric Processors, Scrubbers, Gas Injectors | - [Volcanic Activity Level](Planet-Values#volcanic-activity-level) <br> - [Core Temperature](Planet-Values#core-temperature) | Corrosive, toxic, creates acid rain |
<a id="hydrogen-mass"></a>
| **Atmospheric** | Hydrogen Mass | % | Atmospheric Processors, Gas Injectors, Electrolyzers | - [Liquid Water Coverage](Planet-Values#liquid-water-coverage) | Asphyxiant, explosive, fuel source |
<a id="argon-mass"></a>
| **Atmospheric** | Argon Mass | % | Atmospheric Processors, Gas Injectors | - [Surface Atmospheric Pressure](Planet-Values#surface-atmospheric-pressure) <br> - [Core Temperature](Planet-Values#core-temperature) | Inert, safe, prevents oxidation |
<a id="helium-mass"></a>
| **Atmospheric** | Helium Mass | % | Atmospheric Processors, Gas Injectors | - [Core Temperature](Planet-Values#core-temperature) <br> - [Radioactive Decay Rate](Planet-Values#radioactive-decay-rate) | Inert, safe, excellent cooling |
<a id="chlorine-mass"></a>
| **Atmospheric** | Chlorine Mass | % | Atmospheric Processors, Scrubbers, Gas Injectors | - [Volcanic Activity Level](Planet-Values#volcanic-activity-level) | Highly toxic, corrosive, chemical processing |
<a id="ammonia-mass"></a>
| **Atmospheric** | Ammonia Mass | % | Atmospheric Processors, Scrubbers, Gas Injectors | - [Microbial Life Presence](Planet-Values#microbial-life-presence) | Toxic, corrosive, fertilizer |
<a id="water-vapor-mass"></a>
| **Atmospheric** | Water Vapor Mass | % | Humidity Controllers, Water Injectors, Water Extractors | - [Liquid Water Coverage](Planet-Values#liquid-water-coverage) <br> - [Average Surface Temperature](Planet-Values#average-surface-temperature) <br> - [Water Temperature](Planet-Values#water-temperature) | Humidity affects rust, optimal: 1–3% |
<a id="carbon-monoxide-mass"></a>
| **Atmospheric** | Carbon Monoxide Mass | % | Atmospheric Processors, Scrubbers | - [Volcanic Activity Level](Planet-Values#volcanic-activity-level) | Toxic, asphyxiant |
<a id="ozone-mass"></a>
| **Atmospheric** | Ozone Mass | % | Atmospheric Processors, Ozone Generators | - [UV Radiation Index](Planet-Values#uv-radiation-index) <br> - [Solar Radiation Intensity](Planet-Values#solar-radiation-intensity) | Protective layer, but toxic at surface |
<a id="nitrous-oxide-mass"></a>
| **Atmospheric** | Nitrous Oxide Mass | % | Atmospheric Processors, Scrubbers | - [Microbial Life Presence](Planet-Values#microbial-life-presence) | Greenhouse gas, anesthetic, affects temperature |
<a id="fluorine-mass"></a>
| **Atmospheric** | Fluorine Mass | % | Atmospheric Processors, Scrubbers, Gas Injectors | - [Volcanic Activity Level](Planet-Values#volcanic-activity-level) | Extremely toxic, reactive |
<a id="neon-mass"></a>
| **Atmospheric** | Neon Mass | % | Atmospheric Processors, Gas Injectors | - [Surface Atmospheric Pressure](Planet-Values#surface-atmospheric-pressure) | Inert, safe |
<a id="krypton-mass"></a>
| **Atmospheric** | Krypton Mass | % | Atmospheric Processors, Gas Injectors | - [Surface Atmospheric Pressure](Planet-Values#surface-atmospheric-pressure) | Inert, safe |
<a id="xenon-mass"></a>
| **Atmospheric** | Xenon Mass | % | Atmospheric Processors, Gas Injectors | - [Surface Atmospheric Pressure](Planet-Values#surface-atmospheric-pressure) | Inert, safe, anesthetic properties |
<a id="radon-mass"></a>
| **Atmospheric** | Radon Mass | % | Atmospheric Processors, Scrubbers, Radiation Shields | - [Core Temperature](Planet-Values#core-temperature) <br> - [Radioactive Decay Rate](Planet-Values#radioactive-decay-rate) | Radioactive, toxic |
<a id="surface-atmospheric-pressure"></a>
| **Atmospheric** | Surface Atmospheric Pressure | atm | Pressure Regulators, Atmospheric Compressors, Pressure Release Valves, Gravity Manipulators | - [Surface Gravity](Planet-Values#surface-gravity) <br> - [Atmospheric Density](Planet-Values#atmospheric-density) <br> - [Atmospheric Thickness](Planet-Values#atmospheric-thickness) <br> - [Average Surface Temperature](Planet-Values#average-surface-temperature) | Optimal: 0.8–1.2 atm |
<a id="atmospheric-density"></a>
| **Atmospheric** | Atmospheric Density | kg/m³ | Atmospheric Compressors, Atmospheric Thickeners | - [Surface Atmospheric Pressure](Planet-Values#surface-atmospheric-pressure) <br> - [Average Surface Temperature](Planet-Values#average-surface-temperature) | Affects pressure, heat retention |
<a id="atmospheric-thickness"></a>
| **Atmospheric** | Atmospheric Thickness | km | Atmospheric Thickeners, Atmospheric Processors | - [Surface Gravity](Planet-Values#surface-gravity) <br> - [Stellar Distance](Planet-Values#stellar-distance) <br> - [Magnetic Field Strength](Planet-Values#magnetic-field-strength) | Thicker = more protection, more mass |
<a id="atmospheric-turbulence"></a>
| **Atmospheric** | Atmospheric Turbulence | Index (0-100) | Wind Generators, Wind Suppressors, Atmospheric Stabilizers | - [Day/Night Temperature Swing](Planet-Values#day-night-temperature-swing) <br> - [Surface Temperature Deviation](Planet-Values#surface-temperature-deviation) <br> - [Rotation Period](Planet-Values#rotation-period) | Affects wind, storms, mixing |
<a id="atmospheric-stability"></a>
| **Atmospheric** | Atmospheric Stability | Index (0-100) | Atmospheric Stabilizers, Temperature Regulators | - [Day/Night Temperature Swing](Planet-Values#day-night-temperature-swing) <br> - [Atmospheric Circulation Speed](Planet-Values#atmospheric-circulation-speed) <br> - [Surface Atmospheric Pressure](Planet-Values#surface-atmospheric-pressure) | Stable = less storms, but less mixing |
<a id="ozone-layer-thickness"></a>
| **Atmospheric** | Ozone Layer Thickness | km | Ozone Generators, Atmospheric Processors | - [UV Radiation Index](Planet-Values#uv-radiation-index) <br> - [Solar Radiation Intensity](Planet-Values#solar-radiation-intensity) <br> - [Atmospheric Charge Density](Planet-Values#atmospheric-charge-density) | Protects from UV radiation |
<a id="ionization-level"></a>
| **Atmospheric** | Ionization Level | % | Atmospheric Processors, Electrical Field Generators | - [Solar Radiation Intensity](Planet-Values#solar-radiation-intensity) <br> - [Cosmic Ray Intensity](Planet-Values#cosmic-ray-intensity) <br> - [Atmospheric Charge Density](Planet-Values#atmospheric-charge-density) | Affects electrical storms, plasma |
<a id="particulate-matter-density"></a>
| **Atmospheric** | Particulate Matter Density | mg/m³ | Scrubbers, Filters, Atmospheric Processors | - [Volcanic Activity Level](Planet-Values#volcanic-activity-level) <br> - [Atmospheric Circulation Speed](Planet-Values#atmospheric-circulation-speed) | Dust, pollution, affects visibility |
<a id="aerosol-concentration"></a>
| **Atmospheric** | Aerosol Concentration | particles/cm³ | Scrubbers, Filters | - [Volcanic Activity Level](Planet-Values#volcanic-activity-level) <br> - [Cloud Coverage](Planet-Values#cloud-coverage) | Fine particles, affects air quality |
<a id="cloud-coverage"></a>
| **Atmospheric** | Cloud Coverage | % | Cloud Generators, Atmospheric Processors | - [Water Vapor Mass](Planet-Values#water-vapor-mass) <br> - [Average Surface Temperature](Planet-Values#average-surface-temperature) <br> - [Atmospheric Stability](Planet-Values#atmospheric-stability) | Affects temperature, visibility |
<a id="cloud-altitude"></a>
| **Atmospheric** | Cloud Altitude | km | Atmospheric Processors | - [Average Surface Temperature](Planet-Values#average-surface-temperature) <br> - [Water Vapor Mass](Planet-Values#water-vapor-mass) <br> - [Atmospheric Stability](Planet-Values#atmospheric-stability) | Cloud height affects weather |
<a id="atmospheric-circulation-speed"></a>
| **Atmospheric** | Atmospheric Circulation Speed | m/s | Wind Generators, Atmospheric Stabilizers | - [Day/Night Temperature Swing](Planet-Values#day-night-temperature-swing) <br> - [Surface Temperature Deviation](Planet-Values#surface-temperature-deviation) <br> - [Rotation Period](Planet-Values#rotation-period) | Wind patterns, storm formation |
<a id="jet-stream-strength"></a>
| **Atmospheric** | Jet Stream Strength | m/s | Atmospheric Processors | - [Day/Night Temperature Swing](Planet-Values#day-night-temperature-swing) <br> - [Rotation Period](Planet-Values#rotation-period) <br> - [Atmospheric Thickness](Planet-Values#atmospheric-thickness) | High-altitude wind patterns |
<a id="atmospheric-viscosity"></a>
| **Atmospheric** | Atmospheric Viscosity | Pa·s | Atmospheric Processors | - [Average Surface Temperature](Planet-Values#average-surface-temperature) <br> - [Surface Atmospheric Pressure](Planet-Values#surface-atmospheric-pressure) | Air resistance, affects movement |
<a id="rock-density"></a>
| **Surface Composition** | Rock Density | % | Surface Modification Blocks, Terraforming Equipment | - [Tectonic Activity Level](Planet-Values#tectonic-activity-level) <br> - [Volcanic Activity Level](Planet-Values#volcanic-activity-level) | Surface rock coverage |
<a id="metallic-content"></a>
| **Surface Composition** | Metallic Content | % | Surface Modification Blocks, Mining Operations | - [Core Temperature](Planet-Values#core-temperature) <br> - [Tectonic Activity Level](Planet-Values#tectonic-activity-level) | Metallic surface, easier mining |
<a id="ice-coverage"></a>
| **Surface Composition** | Ice Coverage | % | Ice Melters, Temperature Regulators, Water Injectors | - [Average Surface Temperature](Planet-Values#average-surface-temperature) <br> - [Stellar Distance](Planet-Values#stellar-distance) <br> - [Liquid Water Coverage](Planet-Values#liquid-water-coverage) | Water source, mobility issues |
<a id="soil-quality"></a>
| **Surface Composition** | Soil Quality | Index (0-100) | Soil Enrichment Blocks, Biological Systems | - [Liquid Water Coverage](Planet-Values#liquid-water-coverage) <br> - [Microbial Life Presence](Planet-Values#microbial-life-presence) <br> - [Organic Matter Content](Planet-Values#organic-matter-content) | Affects agriculture, construction |
<a id="surface-albedo"></a>
| **Surface Composition** | Surface Albedo | Index (0-1) | Surface Modification Blocks, Reflective Coatings | - [Ice Coverage](Planet-Values#ice-coverage) <br> - [Rock Density](Planet-Values#rock-density) <br> - [Cloud Coverage](Planet-Values#cloud-coverage) | Reflectivity, affects temperature |
<a id="surface-hardness"></a>
| **Surface Composition** | Surface Hardness | Index (0-100) | Surface Modification Blocks | - [Rock Density](Planet-Values#rock-density) <br> - [Metallic Content](Planet-Values#metallic-content) <br> - [Tectonic Activity Level](Planet-Values#tectonic-activity-level) | Affects mining, construction |
<a id="erosion-rate"></a>
| **Surface Composition** | Erosion Rate | mm/year | Erosion Control Blocks, Surface Stabilizers | - [Atmospheric Circulation Speed](Planet-Values#atmospheric-circulation-speed) <br> - [Liquid Water Coverage](Planet-Values#liquid-water-coverage) <br> - [Tectonic Activity Level](Planet-Values#tectonic-activity-level) | Surface degradation |
<a id="core-temperature"></a>
| **Core Composition** | Core Temperature | °C | Core Stimulators (Tier 6) | - [Stellar Type](Planet-Values#stellar-type) <br> - [Surface Gravity](Planet-Values#surface-gravity) <br> - [Radioactive Decay Rate](Planet-Values#radioactive-decay-rate) | Planetary core heat |
<a id="core-pressure"></a>
| **Core Composition** | Core Pressure | GPa | Core Stimulators (Tier 6) | - [Surface Gravity](Planet-Values#surface-gravity) <br> - [Core Temperature](Planet-Values#core-temperature) | Core pressure |
<a id="core-density"></a>
| **Core Composition** | Core Density | g/cm³ | Core Stimulators (Tier 6) | - [Core Temperature](Planet-Values#core-temperature) <br> - [Surface Gravity](Planet-Values#surface-gravity) | Core material density |
<a id="core-rotation-speed"></a>
| **Core Composition** | Core Rotation Speed | rpm | Core Stimulators (Tier 6) | - [Surface Gravity](Planet-Values#surface-gravity) <br> - [Core Temperature](Planet-Values#core-temperature) | Core dynamo, magnetic field |
<a id="mantle-temperature"></a>
| **Core Composition** | Mantle Temperature | °C | Core Stimulators (Tier 6) | - [Core Temperature](Planet-Values#core-temperature) <br> - [Geothermal Gradient](Planet-Values#geothermal-gradient) | Mantle heat |
<a id="liquid-water-coverage"></a>
| **Water** | Liquid Water Coverage | % | Water Injectors, Water Extractors, Ice Melters | - [Average Surface Temperature](Planet-Values#average-surface-temperature) <br> - [Ice Coverage](Planet-Values#ice-coverage) | Essential for life, but increases humidity |
<a id="ice-coverage"></a>
| **Water** | Ice Coverage | % | Ice Melters, Temperature Regulators, Water Injectors | - [Average Surface Temperature](Planet-Values#average-surface-temperature) <br> - [Stellar Distance](Planet-Values#stellar-distance) <br> - [Liquid Water Coverage](Planet-Values#liquid-water-coverage) | Water source, mobility issues |
<a id="water-salinity"></a>
| **Water** | Water Salinity | ppt | Water Desalination Systems, Water Processors | - [Tectonic Activity Level](Planet-Values#tectonic-activity-level) <br> - [Liquid Water Coverage](Planet-Values#liquid-water-coverage) | Salt content, affects usability |
<a id="water-ph"></a>
| **Water** | Water pH | pH (0-14) | Water Processors, pH Controllers | - [Sulfur Dioxide Mass](Planet-Values#sulfur-dioxide-mass) <br> - [Carbon Dioxide Mass](Planet-Values#carbon-dioxide-mass) <br> - [Tectonic Activity Level](Planet-Values#tectonic-activity-level) | Acidity/alkalinity |
<a id="water-temperature"></a>
| **Water** | Water Temperature | °C | Temperature Regulators, Heat Exchangers | - [Average Surface Temperature](Planet-Values#average-surface-temperature) <br> - [Solar Radiation Intensity](Planet-Values#solar-radiation-intensity) <br> - [Geothermal Gradient](Planet-Values#geothermal-gradient) | Water body temperature |
<a id="water-flow-rate"></a>
| **Water** | Water Flow Rate | m³/s | Water Flow Controllers, Dams | - [Surface Gravity](Planet-Values#surface-gravity) <br> - [Liquid Water Coverage](Planet-Values#liquid-water-coverage) | River/current speed, power potential |
<a id="surface-radiation-level"></a>
| **Radiation** | Surface Radiation Level | Sv/h | Radiation Shields, Magnetic Field Generators, Atmospheric Thickeners | - [Cosmic Ray Intensity](Planet-Values#cosmic-ray-intensity) <br> - [Solar Radiation Intensity](Planet-Values#solar-radiation-intensity) <br> - [Radioactive Decay Rate](Planet-Values#radioactive-decay-rate) <br> - [Magnetic Field Strength](Planet-Values#magnetic-field-strength) | Background radiation |
<a id="solar-radiation-intensity"></a>
| **Radiation** | Solar Radiation Intensity | W/m² | Orbital Mirrors, Atmospheric Thickeners | - [Stellar Luminosity](Planet-Values#stellar-luminosity) <br> - [Stellar Distance](Planet-Values#stellar-distance) <br> - [Atmospheric Thickness](Planet-Values#atmospheric-thickness) <br> - [Ozone Layer Thickness](Planet-Values#ozone-layer-thickness) | Solar energy input |
<a id="cosmic-ray-intensity"></a>
| **Radiation** | Cosmic Ray Intensity | particles/cm²/s | Magnetic Field Generators, Atmospheric Thickeners | - [Stellar Distance](Planet-Values#stellar-distance) <br> - [Magnetic Field Strength](Planet-Values#magnetic-field-strength) <br> - [Atmospheric Thickness](Planet-Values#atmospheric-thickness) | High-energy particles |
<a id="uv-radiation-index"></a>
| **Radiation** | UV Radiation Index | Index (0-15) | Ozone Generators, Atmospheric Thickeners | - [Solar Radiation Intensity](Planet-Values#solar-radiation-intensity) <br> - [Ozone Layer Thickness](Planet-Values#ozone-layer-thickness) <br> - [Stellar Distance](Planet-Values#stellar-distance) | Ultraviolet exposure |
<a id="gamma-ray-background"></a>
| **Radiation** | Gamma Ray Background | μSv/h | Radiation Shields, Magnetic Field Generators | - [Radioactive Decay Rate](Planet-Values#radioactive-decay-rate) <br> - [Cosmic Ray Intensity](Planet-Values#cosmic-ray-intensity) | High-energy photons |
<a id="neutron-flux"></a>
| **Radiation** | Neutron Flux | neutrons/cm²/s | Radiation Shields, Neutron Absorbers | - [Cosmic Ray Intensity](Planet-Values#cosmic-ray-intensity) <br> - [Radioactive Decay Rate](Planet-Values#radioactive-decay-rate) | Neutron radiation |
<a id="alpha-particle-flux"></a>
| **Radiation** | Alpha Particle Flux | particles/cm²/s | Radiation Shields, Alpha Absorbers | - [Radioactive Decay Rate](Planet-Values#radioactive-decay-rate) <br> - [Radon Mass](Planet-Values#radon-mass) | Alpha radiation |
<a id="beta-particle-flux"></a>
| **Radiation** | Beta Particle Flux | particles/cm²/s | Radiation Shields, Beta Absorbers | - [Radioactive Decay Rate](Planet-Values#radioactive-decay-rate) | Beta radiation |
<a id="x-ray-background"></a>
| **Radiation** | X-Ray Background | μSv/h | Radiation Shields, X-Ray Absorbers | - [Solar Flare Frequency](Planet-Values#solar-flare-frequency) <br> - [Cosmic Ray Intensity](Planet-Values#cosmic-ray-intensity) | X-ray radiation |
<a id="radioactive-decay-rate"></a>
| **Radiation** | Radioactive Decay Rate | Bq/kg | Radioactive Material Processors, Shielding | - [Core Temperature](Planet-Values#core-temperature) <br> - [Tectonic Activity Level](Planet-Values#tectonic-activity-level) | Natural radioactivity |
<a id="magnetic-field-strength"></a>
| **Magnetic Field** | Magnetic Field Strength | T (Tesla) | Magnetic Field Generators, Core Stimulators | - [Core Rotation Speed](Planet-Values#core-rotation-speed) <br> - [Core Temperature](Planet-Values#core-temperature) <br> - [Surface Gravity](Planet-Values#surface-gravity) | Protects from radiation |
<a id="magnetic-field-stability"></a>
| **Magnetic Field** | Magnetic Field Stability | Index (0-100) | Magnetic Field Stabilizers, Core Stimulators | - [Core Rotation Speed](Planet-Values#core-rotation-speed) <br> - [Magnetic Field Strength](Planet-Values#magnetic-field-strength) <br> - [Solar Wind Intensity](Planet-Values#solar-wind-intensity) | Field fluctuation |
<a id="magnetic-pole-strength"></a>
| **Magnetic Field** | Magnetic Pole Strength | T | Magnetic Field Generators, Core Stimulators | - [Magnetic Field Strength](Planet-Values#magnetic-field-strength) <br> - [Core Temperature](Planet-Values#core-temperature) | Pole magnetic strength |
<a id="magnetic-field-inclination"></a>
| **Magnetic Field** | Magnetic Field Inclination | degrees | Magnetic Field Generators | - [Magnetic Field Strength](Planet-Values#magnetic-field-strength) <br> - [Core Rotation Speed](Planet-Values#core-rotation-speed) | Field angle |
<a id="magnetic-field-declination"></a>
| **Magnetic Field** | Magnetic Field Declination | degrees | Magnetic Field Generators | - [Magnetic Field Strength](Planet-Values#magnetic-field-strength) <br> - [Core Rotation Speed](Planet-Values#core-rotation-speed) | Field orientation variation |
<a id="magnetic-reversal-frequency"></a>
| **Magnetic Field** | Magnetic Reversal Frequency | events/million years | Core Stimulators (Tier 6) | - [Core Rotation Speed](Planet-Values#core-rotation-speed) <br> - [Core Temperature](Planet-Values#core-temperature) | Pole reversal events |
<a id="surface-gravity"></a>
| **Gravity** | Surface Gravity | g (Earth = 1.0) | Gravity Manipulators (Tier 6) | - [Core Density](Planet-Values#core-density) | Optimal: 0.8–1.2 g |
<a id="gravity-variation"></a>
| **Gravity** | Gravity Variation | % | Gravity Manipulators (Tier 6) | - [Tectonic Activity Level](Planet-Values#tectonic-activity-level) <br> - [Core Density](Planet-Values#core-density) | Regional gravity differences |
<a id="tidal-force-strength"></a>
| **Gravity** | Tidal Force Strength | m/s² | Gravity Manipulators (Tier 6) | - [Orbital Period](Planet-Values#orbital-period) <br> - [Stellar Distance](Planet-Values#stellar-distance) | Tidal effects from moons/stars |
<a id="orbital-eccentricity"></a>
| **Orbital** | Orbital Eccentricity | Index (0-1) | Orbital Stabilizers (Tier 6) | - [Stellar Type](Planet-Values#stellar-type) | Elliptical orbit = seasonal extremes |
<a id="orbital-period"></a>
| **Orbital** | Orbital Period | days | Orbital Stabilizers (Tier 6) | - [Stellar Distance](Planet-Values#stellar-distance) <br> - [Stellar Type](Planet-Values#stellar-type) | Year length |
<a id="stellar-distance"></a>
| **Orbital** | Stellar Distance | AU | Orbital Stabilizers (Tier 6) | - [Stellar Type](Planet-Values#stellar-type) | Distance from star, affects temperature |
<a id="tidal-lock-status"></a>
| **Orbital** | Tidal Lock Status | Boolean (0/1) | Orbital Stabilizers (Tier 6) | - [Stellar Distance](Planet-Values#stellar-distance) <br> - [Rotation Period](Planet-Values#rotation-period) | Extreme day/night sides |
<a id="rotation-period"></a>
| **Rotation** | Rotation Period | hours | Orbital Stabilizers (Tier 6) | - [Tidal Force Strength](Planet-Values#tidal-force-strength) | Day length, affects temperature |
<a id="rotation-stability"></a>
| **Rotation** | Rotation Stability | Index (0-100) | Core Stimulators (Tier 6) | - [Tidal Force Strength](Planet-Values#tidal-force-strength) <br> - [Core Density](Planet-Values#core-density) | Rotation wobble |
<a id="axial-tilt"></a>
| **Rotation** | Axial Tilt | degrees | Orbital Stabilizers (Tier 6) | - [Tidal Force Strength](Planet-Values#tidal-force-strength) | Seasonal variation, affects temperature |
<a id="volcanic-activity-level"></a>
| **Geological** | Volcanic Activity Level | Index (0-100) | Volcanic Suppressors (Tier 6), Core Stimulators | - [Core Temperature](Planet-Values#core-temperature) | Geothermal power, danger |
<a id="tectonic-activity-level"></a>
| **Geological** | Tectonic Activity Level | Index (0-100) | Tectonic Stabilizers (Tier 6) | - [Core Temperature](Planet-Values#core-temperature) <br> - [Mantle Temperature](Planet-Values#mantle-temperature) | Earthquakes, mineral access |
<a id="seismic-activity-frequency"></a>
| **Geological** | Seismic Activity Frequency | events/year | Seismic Dampeners (Tier 6) | - [Tectonic Activity Level](Planet-Values#tectonic-activity-level) | Earthquake frequency |
<a id="magma-chamber-depth"></a>
| **Geological** | Magma Chamber Depth | km | Core Stimulators, Volcanic Suppressors | - [Core Temperature](Planet-Values#core-temperature) <br> - [Volcanic Activity Level](Planet-Values#volcanic-activity-level) | Volcanic risk, geothermal |
<a id="stellar-type"></a>
| **Stellar** | Stellar Type | Index (O=0 to M=9) | N/A (Cannot modify) | - None | Star classification, affects temperature |
<a id="stellar-luminosity"></a>
| **Stellar** | Stellar Luminosity | L☉ (Solar units) | N/A (Cannot modify) | - [Stellar Type](Planet-Values#stellar-type) | Star brightness, affects temperature |
<a id="solar-flare-frequency"></a>
| **Stellar** | Solar Flare Frequency | events/month | Solar Flare Collectors, EMP Dampeners | - [Stellar Type](Planet-Values#stellar-type) | EMP, radiation bursts |
<a id="solar-wind-intensity"></a>
| **Stellar** | Solar Wind Intensity | particles/cm²/s | Magnetic Field Generators, Solar Wind Collectors | - [Stellar Luminosity](Planet-Values#stellar-luminosity) <br> - [Stellar Distance](Planet-Values#stellar-distance) | Charged particle flux |
<a id="atmospheric-charge-density"></a>
| **Electrical** | Atmospheric Charge Density | C/m³ | Electrical Field Generators, Charge Neutralizers | - [Ionization Level](Planet-Values#ionization-level) <br> - [Solar Wind Intensity](Planet-Values#solar-wind-intensity) | Lightning, electrical storms |
<a id="static-electricity-level"></a>
| **Electrical** | Static Electricity Level | kV | Charge Neutralizers, Grounding Systems | - [Atmospheric Charge Density](Planet-Values#atmospheric-charge-density) <br> - [Surface Albedo](Planet-Values#surface-albedo) <br> - [Water Vapor Mass](Planet-Values#water-vapor-mass) | Surface charge buildup |
<a id="electromagnetic-interference"></a>
| **Electrical** | Electromagnetic Interference | Index (0-100) | EMP Dampeners, Faraday Cages | - [Solar Flare Frequency](Planet-Values#solar-flare-frequency) <br> - [Atmospheric Charge Density](Planet-Values#atmospheric-charge-density) | Affects electronics |
<a id="lightning-frequency"></a>
| **Electrical** | Lightning Frequency | strikes/km²/year | Lightning Collectors, Charge Neutralizers | - [Atmospheric Charge Density](Planet-Values#atmospheric-charge-density) <br> - [Atmospheric Stability](Planet-Values#atmospheric-stability) <br> - [Water Vapor Mass](Planet-Values#water-vapor-mass) | Lightning activity |
<a id="thunderstorm-frequency"></a>
| **Electrical** | Thunderstorm Frequency | events/month | Storm Controllers, Atmospheric Stabilizers | - [Atmospheric Stability](Planet-Values#atmospheric-stability) <br> - [Water Vapor Mass](Planet-Values#water-vapor-mass) <br> - [Day/Night Temperature Swing](Planet-Values#day-night-temperature-swing) | Storm activity |
<a id="microbial-life-presence"></a>
| **Biological** | Microbial Life Presence | Index (0-100) | Biological Systems, Ecosystem Generators | - [Liquid Water Coverage](Planet-Values#liquid-water-coverage) <br> - [Average Surface Temperature](Planet-Values#average-surface-temperature) <br> - [Oxygen Mass](Planet-Values#oxygen-mass) | Ecosystem indicator |
<a id="organic-matter-content"></a>
| **Biological** | Organic Matter Content | % | Biological Systems, Soil Enrichment | - [Liquid Water Coverage](Planet-Values#liquid-water-coverage) <br> - [Microbial Life Presence](Planet-Values#microbial-life-presence) | Soil/organic material |
<a id="toxin-level"></a>
| **Biological** | Toxin Level | Index (0-100) | Toxin Neutralizers, Biological Processors | - [Volcanic Activity Level](Planet-Values#volcanic-activity-level) <br> - [Microbial Life Presence](Planet-Values#microbial-life-presence) | Natural toxins |
<a id="biomass-density"></a>
| **Biological** | Biomass Density | kg/m² | Biological Systems, Ecosystem Generators | - [Microbial Life Presence](Planet-Values#microbial-life-presence) <br> - [Organic Matter Content](Planet-Values#organic-matter-content) <br> - [Liquid Water Coverage](Planet-Values#liquid-water-coverage) | Living matter per area |
<a id="year-length"></a>
| **Time** | Year Length | days | Orbital Stabilizers (Tier 6) | - [Orbital Period](Planet-Values#orbital-period) <br> - [Stellar Distance](Planet-Values#stellar-distance) | Orbital period |
<a id="seasonal-cycle-length"></a>
| **Time** | Seasonal Cycle Length | days | Orbital Stabilizers (Tier 6) | - [Orbital Period](Planet-Values#orbital-period) <br> - [Axial Tilt](Planet-Values#axial-tilt) | Season duration |
<a id="geothermal-energy-potential"></a>
| **Energy** | Geothermal Energy Potential | MW/km² | Geothermal Extractors, Core Stimulators | - [Core Temperature](Planet-Values#core-temperature) <br> - [Geothermal Gradient](Planet-Values#geothermal-gradient) | Geothermal power |
<a id="solar-energy-potential"></a>
| **Energy** | Solar Energy Potential | W/m² | Orbital Mirrors, Solar Collectors | - [Solar Radiation Intensity](Planet-Values#solar-radiation-intensity) <br> - [Cloud Coverage](Planet-Values#cloud-coverage) <br> - [Atmospheric Thickness](Planet-Values#atmospheric-thickness) | Solar power potential |
<a id="wind-energy-potential"></a>
| **Energy** | Wind Energy Potential | W/m² | Wind Generators, Wind Farms | - [Atmospheric Circulation Speed](Planet-Values#atmospheric-circulation-speed) <br> - [Atmospheric Turbulence](Planet-Values#atmospheric-turbulence) | Wind power potential |
<a id="atmospheric-reactivity"></a>
| **Chemical** | Atmospheric Reactivity | Index (0-100) | Chemical Processors, Atmospheric Stabilizers | - [Average Surface Temperature](Planet-Values#average-surface-temperature) <br> - [Ionization Level](Planet-Values#ionization-level) | Chemical reaction potential |
<a id="oxidation-rate"></a>
| **Chemical** | Oxidation Rate | Index (0-100) | Corrosion Inhibitors, Protective Coatings | - [Oxygen Mass](Planet-Values#oxygen-mass) <br> - [Water Vapor Mass](Planet-Values#water-vapor-mass) <br> - [Average Surface Temperature](Planet-Values#average-surface-temperature) | Rust, corrosion speed |
<a id="ph-level-surface"></a>
| **Chemical** | pH Level (Surface) | pH (0-14) | pH Controllers, Chemical Processors | - [Sulfur Dioxide Mass](Planet-Values#sulfur-dioxide-mass) <br> - [Carbon Dioxide Mass](Planet-Values#carbon-dioxide-mass) <br> - [Water pH](Planet-Values#water-ph) | Surface acidity/alkalinity |
<a id="corrosion-rate"></a>
| **Chemical** | Corrosion Rate | mm/year | Corrosion Inhibitors, Protective Coatings | - [Oxidation Rate](Planet-Values#oxidation-rate) <br> - [Water Vapor Mass](Planet-Values#water-vapor-mass) <br> - [Sulfur Dioxide Mass](Planet-Values#sulfur-dioxide-mass) | Material degradation |
<a id="visibility-range"></a>
| **Optical** | Visibility Range | km | Atmospheric Processors, Scrubbers, Filters | - [Particulate Matter Density](Planet-Values#particulate-matter-density) <br> - [Aerosol Concentration](Planet-Values#aerosol-concentration) <br> - [Cloud Coverage](Planet-Values#cloud-coverage) <br> - [Water Vapor Mass](Planet-Values#water-vapor-mass) | Atmospheric clarity |
<a id="atmospheric-opacity"></a>
| **Optical** | Atmospheric Opacity | Index (0-100) | Atmospheric Processors, Scrubbers | - [Particulate Matter Density](Planet-Values#particulate-matter-density) <br> - [Cloud Coverage](Planet-Values#cloud-coverage) <br> - [Aerosol Concentration](Planet-Values#aerosol-concentration) | Light blocking |
<a id="noise-level"></a>
| **Acoustic** | Noise Level | dB | Noise Dampeners, Sound Absorbers | - [Atmospheric Circulation Speed](Planet-Values#atmospheric-circulation-speed) <br> - [Tectonic Activity Level](Planet-Values#tectonic-activity-level) | Ambient sound level |

---

## 📚 Related Documentation

- **[Planetary Engineering](Planetary-Engineering)** — How planet values are modified and used
- **[Engineering Progression](Engineering-Progression)** — Technology tiers required for modification blocks
- **[What ASEE² Expands](What-ASEE-Expands)** — High-level overview of planetary engineering

---

> **Planet Values** form the foundation of planetary engineering. By understanding and modifying these values, players can transform worlds to optimize for habitability or industrial output.
