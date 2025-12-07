# 📊 ASEE² Planet Values

Planet values are the fundamental measurements that determine both **Unhabitability Index** and **Industrial Index**. Each value belongs to a **category** and has a specific **measurement name**. Values are modified by players using specialized blocks, and many values interact with each other.

## Value Effect Equations

Each planet value affects the indices through specific mathematical equations. The format uses:
- **ΔUH**: Change to Unhabitability Index (positive = more dangerous, negative = safer)
- **ΔIND**: Change to Industrial Index (positive = better for industry, negative = worse)
- **x**: The input variable representing the measured value (e.g., temperature in °C, pressure in atm, gas mass in %)
- **max(a, b)**: Maximum of two values
- **min(a, b)**: Minimum of two values
- **abs(x)**: Absolute value of x

> **Note**: All equations use **x** as the input variable representing the measured value. Effects are cumulative—all values contribute to the final indices. Equations are continuous mathematical functions, not conditional logic.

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

| Category | Value Name | Unit | Unhabitability Index Effect (ΔUH) | Industrial Index Effect (ΔIND) | Modification Methods | Affected By | Notes |
|----------|------------|------|----------------------------------|-------------------------------|---------------------|-------------|-------|
| **Temperature** | Average Surface Temperature | °C | `ΔUH ≈ max(0, abs(x - 15)/3.5) + max(0, abs(x - 15)/7 - 5)` | `ΔIND ≈ max(0, abs(x - 15)/7) + max(0, abs(x - 15)/14 - 2.5)` | Temperature Regulators, Orbital Mirrors, Heat Sinks, Greenhouse Gas Injectors, Cryo Coolers | CO₂ Mass, CH₄ Mass, N₂O Mass, Atmospheric Density, Surface Albedo, Stellar Distance, Cloud Coverage | Optimal: -20°C to 50°C |
| **Temperature** | Surface Temperature Deviation | °C | `ΔUH ≈ abs(x)/10` | `ΔIND ≈ abs(x)/20` | Temperature Regulators, Atmospheric Stabilizers | Rotation Period, Axial Tilt, Cloud Coverage | Measures day/night variation |
| **Temperature** | Low Atmospheric Temperature | °C | `ΔUH ≈ max(0, (20 - x)/4)` | `ΔIND ≈ max(0, (20 - x)/6.67)` | Temperature Regulators, Atmospheric Processors | Average Surface Temperature, Atmospheric Thickness, Altitude | High altitude temperature |
| **Temperature** | High Atmospheric Temperature | °C | `ΔUH ≈ max(0, (x - 50)/6)` | `ΔIND ≈ max(0, (x - 50)/10)` | Temperature Regulators, Atmospheric Processors | Average Surface Temperature, Solar Radiation Intensity, Atmospheric Thickness | Upper atmosphere temperature |
| **Temperature** | Day/Night Temperature Swing | °C | `ΔUH ≈ x/5` | `ΔIND ≈ x/10` | Temperature Regulators, Atmospheric Stabilizers, Cloud Coverage | Rotation Period, Atmospheric Thickness, Surface Albedo | Difference between day max and night min |
| **Temperature** | Seasonal Temperature Variation | °C | `ΔUH ≈ x/6.67` | `ΔIND ≈ x/12.5` | Orbital Mirrors, Atmospheric Stabilizers | Orbital Eccentricity, Axial Tilt, Stellar Distance | Annual temperature range |
| **Temperature** | Core Temperature | °C | `ΔUH ≈ max(0, (x - 1000)/500) + max(0, (x - 2000)/1000)` | `ΔIND ≈ max(0, (x - 1000)/100) + max(0, (x - 2000)/200)` | Core Stimulators (Tier 6) | Stellar Age, Planetary Mass, Radioactive Decay Rate | Planetary core heat (affects surface) |
| **Temperature** | Geothermal Gradient | °C/km | `ΔUH ≈ x/2` | `ΔIND ≈ x/0.5` | Core Stimulators, Geothermal Extractors | Core Temperature, Crust Thickness, Lithosphere Thickness | Temperature increase with depth |
| **Temperature** | Temperature Inversion Frequency | events/month | `ΔUH ≈ x/3.33` | `ΔIND ≈ x/5` | Atmospheric Stabilizers, Wind Generators | Atmospheric Stability, Wind Speed, Pressure | Traps pollutants, affects air quality |
| **Temperature** | Heat Capacity | J/(kg·K) | `ΔUH ≈ max(0, (800 - x)/400) - max(0, (x - 2000)/2000)` | `ΔIND ≈ max(0, (x - 1500)/1500)` | Surface Modification Blocks | Surface Composition, Water Content | Surface material heat retention |
| **Temperature** | Thermal Conductivity | W/(m·K) | `ΔUH ≈ max(0, (x - 50)/50)` | `ΔIND ≈ max(0, (x - 30)/15)` | Surface Modification Blocks | Surface Composition, Metallic Content | Heat transfer rate |
| **Atmospheric** | Oxygen Mass | % | `ΔUH ≈ max(0, (15 - x)/1.5) + max(0, (15 - x)/0.5) + max(0, x - 25)/0.2` | `ΔIND ≈ min(5, max(0, x - 20))` | Atmospheric Processors, Chemical Refineries, Gas Injectors | Biological Activity, Water Coverage, Photosynthesis Systems | Optimal: 15–25% (more = flammable/unlivable) |
| **Atmospheric** | Carbon Dioxide Mass | % | `ΔUH ≈ x/0.2` | `ΔIND ≈ x/0.33` | Atmospheric Processors, Chemical Refineries, Gas Injectors, Production Blocks (side effect) | Volcanic Activity, Production Blocks (Smelters, Furnaces), Biological Activity | Toxic above 0.5%, greenhouse gas, affects temperature |
| **Atmospheric** | Nitrogen Mass | % | `ΔUH ≈ -max(0, (50 - x)/25) + max(0, (x - 80)/5)` | `ΔIND ≈ min(5, x/20)` | Atmospheric Processors, Gas Injectors | Atmospheric Pressure, Biological Activity | Optimal: 50–80% |
| **Atmospheric** | Methane Mass | % | `ΔUH ≈ x/0.083` | `ΔIND ≈ x/0.25` | Atmospheric Processors, Gas Injectors | Biological Activity, Volcanic Activity, Temperature | Toxic, flammable, greenhouse gas, affects temperature |
| **Atmospheric** | Sulfur Dioxide Mass | % | `ΔUH ≈ x/0.01` | `ΔIND ≈ x/0.02` | Atmospheric Processors, Scrubbers, Gas Injectors | Volcanic Activity, Core Composition (Sulfur), Industrial Processes | Corrosive, toxic, creates acid rain |
| **Atmospheric** | Hydrogen Mass | % | `ΔUH ≈ x/1` | `ΔIND ≈ x/0.625` | Atmospheric Processors, Gas Injectors, Electrolyzers | Water Coverage, Industrial Processes | Asphyxiant, explosive, fuel source |
| **Atmospheric** | Argon Mass | % | `ΔUH ≈ -x/10` | `ΔIND ≈ x/10` | Atmospheric Processors, Gas Injectors | Atmospheric Pressure, Core Composition | Inert, safe, prevents oxidation |
| **Atmospheric** | Helium Mass | % | `ΔUH ≈ -x/10` | `ΔIND ≈ x/5` | Atmospheric Processors, Gas Injectors | Core Composition, Radioactive Decay | Inert, safe, excellent cooling |
| **Atmospheric** | Chlorine Mass | % | `ΔUH ≈ x/0.0067` | `ΔIND ≈ x/0.01` | Atmospheric Processors, Scrubbers, Gas Injectors | Volcanic Activity, Industrial Processes | Highly toxic, corrosive, chemical processing |
| **Atmospheric** | Ammonia Mass | % | `ΔUH ≈ x/0.0625` | `ΔIND ≈ x/0.083` | Atmospheric Processors, Scrubbers, Gas Injectors | Biological Activity, Industrial Processes | Toxic, corrosive, fertilizer |
| **Atmospheric** | Water Vapor Mass | % | `ΔUH ≈ -max(0, (1 - x)/0.5) + max(0, x - 5)/0.33` | `ΔIND ≈ -max(0, x - 3)/0.5` | Humidity Controllers, Water Injectors, Water Extractors | Liquid Water Coverage, Average Surface Temperature, Water Temperature | Humidity affects rust, optimal: 1–3% |
| **Atmospheric** | Carbon Monoxide Mass | % | `ΔUH ≈ x/0.0125` | `ΔIND ≈ x/0.025` | Atmospheric Processors, Scrubbers | Production Blocks (incomplete combustion), Volcanic Activity | Toxic, asphyxiant |
| **Atmospheric** | Ozone Mass | % | `ΔUH ≈ max(0, (0.01 - x)/0.0033) + max(0, x - 0.1)/0.005` | `ΔIND ≈ max(0, x - 0.05)/0.01` | Atmospheric Processors, Ozone Generators | UV Radiation Index, Solar Radiation Intensity, Electrical Storms | Protective layer, but toxic at surface |
| **Atmospheric** | Nitrous Oxide Mass | % | `ΔUH ≈ x/0.025` | `ΔIND ≈ x/0.05` | Atmospheric Processors, Scrubbers | Biological Activity, Industrial Processes | Greenhouse gas, anesthetic, affects temperature |
| **Atmospheric** | Fluorine Mass | % | `ΔUH ≈ x/0.0005` | `ΔIND ≈ x/0.00083` | Atmospheric Processors, Scrubbers, Gas Injectors | Volcanic Activity, Industrial Processes | Extremely toxic, reactive |
| **Atmospheric** | Neon Mass | % | `ΔUH ≈ -x/20` | `ΔIND ≈ x/20` | Atmospheric Processors, Gas Injectors | Atmospheric Pressure | Inert, safe |
| **Atmospheric** | Krypton Mass | % | `ΔUH ≈ -x/20` | `ΔIND ≈ x/20` | Atmospheric Processors, Gas Injectors | Atmospheric Pressure | Inert, safe |
| **Atmospheric** | Xenon Mass | % | `ΔUH ≈ -x/20` | `ΔIND ≈ x/10` | Atmospheric Processors, Gas Injectors | Atmospheric Pressure | Inert, safe, anesthetic properties |
| **Atmospheric** | Radon Mass | % | `ΔUH ≈ x/0.000083` | `ΔIND ≈ x/0.000167` | Atmospheric Processors, Scrubbers, Radiation Shields | Radioactive Decay Rate, Core Composition | Radioactive, toxic |
| **Atmospheric** | Surface Atmospheric Pressure | atm | `ΔUH ≈ max(0, abs(x - 1.0)/0.04) + max(0, abs(x - 1.0)/0.15 - 3.33)` | `ΔIND ≈ max(0, x - 1.2)/0.067 + max(0, x - 2.0)/0.4` | Pressure Regulators, Atmospheric Compressors, Pressure Release Valves, Gravity Manipulators | Gravity, Atmospheric Density, Atmospheric Thickness, Temperature | Optimal: 0.8–1.2 atm |
| **Atmospheric** | Atmospheric Density | kg/m³ | `ΔUH ≈ 3·I(x < 0.8 ∨ x > 1.5) + 5·I(x < 0.5 ∨ x > 2.0)` | `ΔIND ≈ 2·I(x > 1.2) + 3·I(x > 1.8)` | Atmospheric Compressors, Atmospheric Thickeners | Atmospheric Pressure, Temperature, Gas Composition | Affects pressure, heat retention |
| **Atmospheric** | Atmospheric Thickness | km | `ΔUH ≈ 5·I(x < 50) + 3·I(x > 200)` | `ΔIND ≈ 2·I(x > 100) + 3·I(x > 150)` | Atmospheric Thickeners, Atmospheric Processors | Gravity, Stellar Distance, Magnetic Field Strength | Thicker = more protection, more mass |
| **Atmospheric** | Atmospheric Turbulence | Index (0-100) | `ΔUH ≈ 0.1·x` | `ΔIND ≈ 0.15·x` | Wind Generators, Wind Suppressors, Atmospheric Stabilizers | Temperature Differences, Pressure Gradients, Rotation Period | Affects wind, storms, mixing |
| **Atmospheric** | Atmospheric Stability | Index (0-100) | `ΔUH ≈ -5·I(x < 30) + 3·I(x > 70)` | `ΔIND ≈ 2·I(x < 50) - 2·I(x > 80)` | Atmospheric Stabilizers, Temperature Regulators | Temperature Gradients, Wind Speed, Pressure | Stable = less storms, but less mixing |
| **Atmospheric** | Ozone Layer Thickness | km | `ΔUH ≈ -2·x` | `ΔIND ≈ 1·x` | Ozone Generators, Atmospheric Processors | UV Radiation Index, Solar Radiation Intensity, Electrical Activity | Protects from UV radiation |
| **Atmospheric** | Ionization Level | % | `ΔUH ≈ 0.3·x` | `ΔIND ≈ 0.5·x` | Atmospheric Processors, Electrical Field Generators | Solar Radiation Intensity, Cosmic Ray Intensity, Electrical Storms | Affects electrical storms, plasma |
| **Atmospheric** | Particulate Matter Density | mg/m³ | `ΔUH ≈ 0.5·x` | `ΔIND ≈ 0.2·x` | Scrubbers, Filters, Atmospheric Processors | Volcanic Activity, Industrial Processes, Wind Speed | Dust, pollution, affects visibility |
| **Atmospheric** | Aerosol Concentration | particles/cm³ | `ΔUH ≈ 0.01·(x/1000)` | `ΔIND ≈ 0.005·(x/1000)` | Scrubbers, Filters | Volcanic Activity, Industrial Processes, Cloud Coverage | Fine particles, affects air quality |
| **Atmospheric** | Cloud Coverage | % | `ΔUH ≈ 2·I(x < 20) + 1·I(x > 80)` | `ΔIND ≈ -1·I(x > 50)` | Cloud Generators, Atmospheric Processors | Water Vapor Mass, Temperature, Atmospheric Stability | Affects temperature, visibility |
| **Atmospheric** | Cloud Altitude | km | `ΔUH ≈ 1·I(x < 2) + 2·I(x > 15)` | `ΔIND ≈ 1·I(x > 10)` | Atmospheric Processors | Temperature, Water Vapor Mass, Atmospheric Stability | Cloud height affects weather |
| **Atmospheric** | Atmospheric Circulation Speed | m/s | `ΔUH ≈ 0.1·max(0, x - 10)` | `ΔIND ≈ 0.15·max(0, x - 10)` | Wind Generators, Atmospheric Stabilizers | Temperature Differences, Pressure Gradients, Rotation Period | Wind patterns, storm formation |
| **Atmospheric** | Jet Stream Strength | m/s | `ΔUH ≈ 0.05·x` | `ΔIND ≈ 0.1·x` | Atmospheric Processors | Temperature Gradients, Rotation Period, Atmospheric Thickness | High-altitude wind patterns |
| **Atmospheric** | Atmospheric Viscosity | Pa·s | `ΔUH ≈ 0.1·(x/10⁻⁵)` | `ΔIND ≈ 0.05·(x/10⁻⁵)` | Atmospheric Processors | Temperature, Gas Composition, Pressure | Air resistance, affects movement |
| **Surface Composition** | Rock Density | % | `ΔUH ≈ 2·I(x < 30) + 1·I(x > 70)` | `ΔIND ≈ 1·I(x > 50)` | Surface Modification Blocks, Terraforming Equipment | Geological Activity, Erosion Rate | Surface rock coverage |
| **Surface Composition** | Metallic Content | % | `ΔUH ≈ -1·(x/10)` | `ΔIND ≈ 2·(x/10)` | Surface Modification Blocks, Mining Operations | Core Composition, Geological Activity | Metallic surface, easier mining |
| **Surface Composition** | Ice Coverage | % | `ΔUH ≈ 3·I(x > 50) + 2·I(x > 80)` | `ΔIND ≈ 1·I(x > 30) + 1·I(x > 60)` | Ice Melters, Temperature Regulators, Water Injectors | Average Surface Temperature, Water Coverage, Stellar Distance | Water source, mobility issues |
| **Surface Composition** | Soil Quality | Index (0-100) | `ΔUH ≈ -0.1·x` | `ΔIND ≈ 0.05·x` | Soil Enrichment Blocks, Biological Systems | Organic Matter Content, Water Coverage, Biological Activity | Affects agriculture, construction |
| **Surface Composition** | Surface Albedo | Index (0-1) | `ΔUH ≈ 3·I(x < 0.3) - 2·I(x > 0.7)` | `ΔIND ≈ 2·I(x < 0.2) - 1·I(x > 0.8)` | Surface Modification Blocks, Reflective Coatings | Ice Coverage, Surface Composition, Cloud Coverage | Reflectivity, affects temperature |
| **Surface Composition** | Surface Hardness | Index (0-100) | `ΔUH ≈ 2·I(x < 30) + 1·I(x > 80)` | `ΔIND ≈ 1·I(x > 50)` | Surface Modification Blocks | Surface Composition, Metallic Content, Geological Activity | Affects mining, construction |
| **Surface Composition** | Erosion Rate | mm/year | `ΔUH ≈ 0.1·x` | `ΔIND ≈ -0.05·x` | Erosion Control Blocks, Surface Stabilizers | Wind Speed, Water Coverage, Surface Hardness, Geological Activity | Surface degradation |
| **Core Composition** | Core Temperature | °C | `ΔUH ≈ 3·I(x > 3000) + 3·I(x > 5000)` | `ΔIND ≈ 8·I(x > 2000) + 10·I(x > 4000)` | Core Stimulators (Tier 6) | Stellar Age, Planetary Mass, Radioactive Decay Rate, Geothermal Gradient | Planetary core heat |
| **Core Composition** | Core Pressure | GPa | `ΔUH ≈ 2·I(x > 100) + 2·I(x > 300)` | `ΔIND ≈ 5·I(x > 50) + 5·I(x > 200)` | Core Stimulators (Tier 6) | Planetary Mass, Gravity, Core Temperature | Core pressure |
| **Core Composition** | Core Density | g/cm³ | `ΔUH ≈ 1·I(x > 12)` | `ΔIND ≈ 2·I(x > 10)` | Core Stimulators (Tier 6) | Core Composition (Iron, Nickel), Planetary Mass | Core material density |
| **Core Composition** | Core Rotation Speed | rpm | `ΔUH ≈ 1·I(x > 0.1) + 2·I(x > 0.5)` | `ΔIND ≈ 3·I(x > 0.2) + 3·I(x > 0.4)` | Core Stimulators (Tier 6) | Planetary Mass, Core Temperature, Tidal Forces | Core dynamo, magnetic field |
| **Core Composition** | Mantle Temperature | °C | `ΔUH ≈ 2·I(x > 2000) + 2·I(x > 3000)` | `ΔIND ≈ 5·I(x > 1500) + 5·I(x > 2500)` | Core Stimulators (Tier 6) | Core Temperature, Geothermal Gradient | Mantle heat |
| **Water** | Liquid Water Coverage | % | `ΔUH ≈ 5·I(x < 10) + 2·I(x > 80)` | `ΔIND ≈ -2·max(0, (x - 30)/10)` | Water Injectors, Water Extractors, Ice Melters | Average Surface Temperature, Ice Coverage, Groundwater Depth | Essential for life, but increases humidity |
| **Water** | Ice Coverage | % | `ΔUH ≈ 3·I(x > 50) + 2·I(x > 80)` | `ΔIND ≈ 1·I(x > 30) + 1·I(x > 60)` | Ice Melters, Temperature Regulators, Water Injectors | Average Surface Temperature, Stellar Distance, Water Coverage | Water source, mobility issues |
| **Water** | Water Salinity | ppt | `ΔUH ≈ 0.1·max(0, x - 35)` | `ΔIND ≈ 0.05·x` | Water Desalination Systems, Water Processors | Geological Activity, Evaporation Rate, Water Coverage | Salt content, affects usability |
| **Water** | Water pH | pH (0-14) | `ΔUH ≈ 2·I(x < 6 ∨ x > 8) + 3·I(x < 4 ∨ x > 10)` | `ΔIND ≈ 1·I(x < 5 ∨ x > 9) + 2·I(x < 3 ∨ x > 11)` | Water Processors, pH Controllers | SO₂ Mass, CO₂ Mass, Geological Activity | Acidity/alkalinity |
| **Water** | Water Temperature | °C | `ΔUH ≈ 2·I(x < 0 ∨ x > 40) + 2·I(x < -5 ∨ x > 50)` | `ΔIND ≈ 1·I(x > 30) + 2·I(x > 50)` | Temperature Regulators, Heat Exchangers | Average Surface Temperature, Solar Radiation Intensity, Geothermal Activity | Water body temperature |
| **Water** | Water Flow Rate | m³/s | `ΔUH ≈ 1·I(x > 100)` | `ΔIND ≈ 2·I(x > 50) + 3·I(x > 200)` | Water Flow Controllers, Dams | Gravity, Water Coverage, Topography | River/current speed, power potential |
| **Radiation** | Surface Radiation Level | Sv/h | `ΔUH ≈ x/0.2` | `ΔIND ≈ x/0.5` | Radiation Shields, Magnetic Field Generators, Atmospheric Thickeners | Cosmic Ray Intensity, Solar Radiation Intensity, Radioactive Decay Rate, Magnetic Field Strength | Background radiation |
| **Radiation** | Solar Radiation Intensity | W/m² | `ΔUH ≈ max(0, (x - 1500)/166.67) + max(0, (x - 2000)/166.67)` | `ΔIND ≈ max(0, (x - 1200)/600) + max(0, (x - 1800)/666.67)` | Orbital Mirrors, Atmospheric Thickeners | Stellar Distance, Stellar Luminosity, Atmospheric Thickness, Ozone Layer Thickness | Solar energy input |
| **Radiation** | Cosmic Ray Intensity | particles/cm²/s | `ΔUH ≈ x/1000` | `ΔIND ≈ x/2000` | Magnetic Field Generators, Atmospheric Thickeners | Stellar Distance, Magnetic Field Strength, Atmospheric Thickness | High-energy particles |
| **Radiation** | UV Radiation Index | Index (0-15) | `ΔUH ≈ max(0, x - 5)` | `ΔIND ≈ max(0, x - 5)/2` | Ozone Generators, Atmospheric Thickeners | Solar Radiation Intensity, Ozone Layer Thickness, Stellar Distance | Ultraviolet exposure |
| **Radiation** | Gamma Ray Background | μSv/h | `ΔUH ≈ 0.5·x` | `ΔIND ≈ 0.2·x` | Radiation Shields, Magnetic Field Generators | Radioactive Decay Rate, Cosmic Ray Intensity, Stellar Activity | High-energy photons |
| **Radiation** | Neutron Flux | neutrons/cm²/s | `ΔUH ≈ 0.2·(x/100)` | `ΔIND ≈ 0.1·(x/100)` | Radiation Shields, Neutron Absorbers | Nuclear Reactors, Cosmic Ray Intensity, Radioactive Decay Rate | Neutron radiation |
| **Radiation** | Alpha Particle Flux | particles/cm²/s | `ΔUH ≈ 0.15·(x/100)` | `ΔIND ≈ 0.08·(x/100)` | Radiation Shields, Alpha Absorbers | Radioactive Decay Rate, Radon Mass | Alpha radiation |
| **Radiation** | Beta Particle Flux | particles/cm²/s | `ΔUH ≈ 0.1·(x/100)` | `ΔIND ≈ 0.05·(x/100)` | Radiation Shields, Beta Absorbers | Radioactive Decay Rate, Nuclear Reactors | Beta radiation |
| **Radiation** | X-Ray Background | μSv/h | `ΔUH ≈ 0.3·x` | `ΔIND ≈ 0.15·x` | Radiation Shields, X-Ray Absorbers | Solar Flare Frequency, Cosmic Ray Intensity | X-ray radiation |
| **Radiation** | Radioactive Decay Rate | Bq/kg | `ΔUH ≈ 0.01·x` | `ΔIND ≈ 0.005·x` | Radioactive Material Processors, Shielding | Core Composition, Geological Activity, Nuclear Fuel Availability | Natural radioactivity |
| **Magnetic Field** | Magnetic Field Strength | T (Tesla) | `ΔUH ≈ 10·I(x < 0.00003) + 10·I(x < 0.00001)` | `ΔIND ≈ -3·I(x < 0.00002) - 5·I(x < 0.00001)` | Magnetic Field Generators, Core Stimulators | Core Rotation Speed, Core Composition (Iron, Nickel), Core Temperature | Protects from radiation |
| **Magnetic Field** | Magnetic Field Stability | Index (0-100) | `ΔUH ≈ 3·I(x < 50) + 3·I(x < 30)` | `ΔIND ≈ -2·I(x < 40) - 3·I(x < 20)` | Magnetic Field Stabilizers, Core Stimulators | Core Rotation Speed, Magnetic Field Strength, Solar Wind Intensity | Field fluctuation |
| **Magnetic Field** | Magnetic Pole Strength | T | `ΔUH ≈ 5·I(x < 0.00002)` | `ΔIND ≈ -2·I(x < 0.000015)` | Magnetic Field Generators, Core Stimulators | Magnetic Field Strength, Core Composition | Pole magnetic strength |
| **Magnetic Field** | Magnetic Field Inclination | degrees | `ΔUH ≈ 1·I(x > 60) + 1·I(x > 80)` | `ΔIND ≈ -1·I(x < 30)` | Magnetic Field Generators | Magnetic Field Strength, Core Rotation Speed | Field angle |
| **Magnetic Field** | Magnetic Field Declination | degrees | `ΔUH ≈ 0.05·x` | `ΔIND ≈ -0.02·x` | Magnetic Field Generators | Magnetic Field Strength, Core Rotation Speed | Field orientation variation |
| **Magnetic Field** | Magnetic Reversal Frequency | events/million years | `ΔUH ≈ 2·I(x > 0.1) + 2·I(x > 1)` | `ΔIND ≈ -1·I(x > 0.5)` | Core Stimulators (Tier 6) | Core Rotation Speed, Core Temperature, Core Composition | Pole reversal events |
| **Gravity** | Surface Gravity | g (Earth = 1.0) | `ΔUH ≈ max(0, abs(x - 1.0)/0.067) + max(0, abs(x - 1.0)/0.143 - 3)` | `ΔIND ≈ max(0, (x - 1.2)/0.06) + max(0, (x - 1.5)/0.3)` | Gravity Manipulators (Tier 6) | Planetary Mass, Radius, Core Density | Optimal: 0.8–1.2 g |
| **Gravity** | Gravity Variation | % | `ΔUH ≈ x/5` | `ΔIND ≈ x/10` | Gravity Manipulators (Tier 6) | Geological Activity, Core Composition, Topography | Regional gravity differences |
| **Gravity** | Tidal Force Strength | m/s² | `ΔUH ≈ 1·I(x > 0.01) + 2·I(x > 0.1)` | `ΔIND ≈ 2·I(x > 0.05) + 3·I(x > 0.2)` | Gravity Manipulators (Tier 6) | Orbital Distance, Moon Presence, Stellar Distance | Tidal effects from moons/stars |
| **Orbital** | Orbital Eccentricity | Index (0-1) | `ΔUH ≈ 5·max(0, (x - 0.1)/0.1)` | `ΔIND ≈ 2·max(0, (x - 0.1)/0.1)` | Orbital Stabilizers (Tier 6) | Stellar Mass, Initial Conditions | Elliptical orbit = seasonal extremes |
| **Orbital** | Orbital Period | days | `ΔUH ≈ -2·I(x < 50) + 3·I(x > 500)` | `ΔIND ≈ 1·I(x < 100) + 2·I(x > 400)` | Orbital Stabilizers (Tier 6) | Stellar Distance, Stellar Mass | Year length |
| **Orbital** | Stellar Distance | AU | `ΔUH ≈ 10·I(x < 0.5) + 8·I(x > 2.0)` | `ΔIND ≈ 8·I(x < 0.7) + 3·I(x > 1.5)` | Orbital Stabilizers (Tier 6) | Initial Conditions, Stellar Mass | Distance from star, affects temperature |
| **Orbital** | Tidal Lock Status | Boolean (0/1) | `ΔUH ≈ 10·x` | `ΔIND ≈ 5·x` | Orbital Stabilizers (Tier 6) | Stellar Distance, Rotation Period, Tidal Force Strength | Extreme day/night sides |
| **Rotation** | Rotation Period | hours | `ΔUH ≈ -3·I(x < 12) + 5·I(x > 72) + 5·I(x > 168)` | `ΔIND ≈ 2·I(x < 12) + 3·I(x > 72) + 5·I(x > 168)` | Orbital Stabilizers (Tier 6) | Tidal Forces, Initial Conditions | Day length, affects temperature |
| **Rotation** | Rotation Stability | Index (0-100) | `ΔUH ≈ 2·I(x < 80) + 3·I(x < 60)` | `ΔIND ≈ -1·I(x < 70) - 2·I(x < 50)` | Orbital Stabilizers (Tier 6) | Tidal Forces, Core Composition | Rotation wobble |
| **Rotation** | Axial Tilt | degrees | `ΔUH ≈ 3·I(x > 30) + 3·I(x > 45)` | `ΔIND ≈ 2·I(x > 25) + 3·I(x > 40)` | Orbital Stabilizers (Tier 6) | Initial Conditions, Tidal Forces | Seasonal variation, affects temperature |
| **Geological** | Volcanic Activity Level | Index (0-100) | `ΔUH ≈ 0.15·x` | `ΔIND ≈ 0.2·x` | Volcanic Suppressors (Tier 6), Core Stimulators | Core Temperature, Crust Thickness, Core Composition (Sulfur) | Geothermal power, danger |
| **Geological** | Tectonic Activity Level | Index (0-100) | `ΔUH ≈ 0.1·x` | `ΔIND ≈ 0.15·x` | Tectonic Stabilizers (Tier 6) | Core Temperature, Mantle Viscosity, Crust Thickness | Earthquakes, mineral access |
| **Geological** | Seismic Activity Frequency | events/year | `ΔUH ≈ 0.5·x` | `ΔIND ≈ 0.3·x` | Seismic Dampeners (Tier 6) | Tectonic Activity Level, Crustal Stress Level | Earthquake frequency |
| **Geological** | Magma Chamber Depth | km | `ΔUH ≈ 10·I(x < 5) + 10·I(x < 2)` | `ΔIND ≈ 5·I(x < 10) + 5·I(x < 5)` | Core Stimulators, Volcanic Suppressors | Core Temperature, Crust Thickness, Volcanic Activity Level | Volcanic risk, geothermal |
| **Stellar** | Stellar Type | Index (O=0 to M=9) | `ΔUH ≈ 5·I(x < 3) + 3·I(x > 6)` | `ΔIND ≈ 8·I(x < 4) + 2·I(x > 7)` | N/A (Cannot modify) | Initial Conditions | Star classification, affects temperature |
| **Stellar** | Stellar Luminosity | L☉ (Solar units) | `ΔUH ≈ 5·I(x > 2.0) + 3·I(x < 0.5)` | `ΔIND ≈ 8·I(x > 1.5) + 2·I(x < 0.7)` | N/A (Cannot modify) | Stellar Type, Stellar Age | Star brightness, affects temperature |
| **Stellar** | Solar Flare Frequency | events/month | `ΔUH ≈ 1.5·x` | `ΔIND ≈ 0.8·x` | Solar Flare Collectors, EMP Dampeners | Stellar Type, Stellar Age, Stellar Rotation Speed | EMP, radiation bursts |
| **Stellar** | Solar Wind Intensity | particles/cm²/s | `ΔUH ≈ 0.2·(x/1000)` | `ΔIND ≈ 0.1·(x/1000)` | Magnetic Field Generators, Solar Wind Collectors | Stellar Type, Stellar Luminosity, Stellar Distance | Charged particle flux |
| **Electrical** | Atmospheric Charge Density | C/m³ | `ΔUH ≈ 0.5·(x/10⁻⁹)` | `ΔIND ≈ 0.3·(x/10⁻⁹)` | Electrical Field Generators, Charge Neutralizers | Ionization Level, Solar Wind Intensity, Thunderstorm Frequency | Lightning, electrical storms |
| **Electrical** | Static Electricity Level | kV | `ΔUH ≈ 0.1·x` | `ΔIND ≈ 0.05·x` | Charge Neutralizers, Grounding Systems | Atmospheric Charge Density, Surface Composition, Humidity | Surface charge buildup |
| **Electrical** | Electromagnetic Interference | Index (0-100) | `ΔUH ≈ 0.2·x` | `ΔIND ≈ 0.1·x` | EMP Dampeners, Faraday Cages | Solar Flare Frequency, Electrical Storms, Atmospheric Charge Density | Affects electronics |
| **Electrical** | Lightning Frequency | strikes/km²/year | `ΔUH ≈ 0.1·x` | `ΔIND ≈ 0.15·x` | Lightning Collectors, Charge Neutralizers | Atmospheric Charge Density, Atmospheric Instability, Humidity | Lightning activity |
| **Electrical** | Thunderstorm Frequency | events/month | `ΔUH ≈ 0.3·x` | `ΔIND ≈ 0.2·x` | Storm Controllers, Atmospheric Stabilizers | Atmospheric Instability, Humidity, Temperature Differences | Storm activity |
| **Biological** | Microbial Life Presence | Index (0-100) | `ΔUH ≈ -5·I(x > 50) - 5·I(x > 80)` | `ΔIND ≈ 3·I(x > 60) + 3·I(x > 90)` | Biological Systems, Ecosystem Generators | Water Coverage, Organic Matter Content, Temperature, Oxygen Mass | Ecosystem indicator |
| **Biological** | Organic Matter Content | % | `ΔUH ≈ 2·I(x < 1) - 3·I(x > 10)` | `ΔIND ≈ 2·I(x > 5) + 3·I(x > 15)` | Biological Systems, Soil Enrichment | Microbial Life Presence, Water Coverage, Biological Activity | Soil/organic material |
| **Biological** | Toxin Level | Index (0-100) | `ΔUH ≈ 0.3·x` | `ΔIND ≈ 0.1·x` | Toxin Neutralizers, Biological Processors | Industrial Processes, Volcanic Activity, Biological Activity | Natural toxins |
| **Biological** | Biomass Density | kg/m² | `ΔUH ≈ 1·I(x < 0.1) - 2·I(x > 10)` | `ΔIND ≈ 2·I(x > 5) + 3·I(x > 20)` | Biological Systems, Ecosystem Generators | Microbial Life Presence, Organic Matter Content, Water Coverage | Living matter per area |
| **Time** | Year Length | days | `ΔUH ≈ -1·I(x < 100) + 2·I(x > 1000)` | `ΔIND ≈ 1·I(x < 200) + 2·I(x > 800)` | Orbital Stabilizers (Tier 6) | Orbital Period, Stellar Distance | Orbital period |
| **Time** | Seasonal Cycle Length | days | `ΔUH ≈ 1·I(x < 30) + 2·I(x > 200)` | `ΔIND ≈ 1·I(x < 50) + 2·I(x > 150)` | Orbital Stabilizers (Tier 6) | Orbital Period, Axial Tilt | Season duration |
| **Energy** | Geothermal Energy Potential | MW/km² | `ΔUH ≈ 1·I(x < 10) - 2·I(x > 100)` | `ΔIND ≈ 5·I(x > 50) + 8·I(x > 200)` | Geothermal Extractors, Core Stimulators | Core Temperature, Geothermal Gradient, Crust Thickness | Geothermal power |
| **Energy** | Solar Energy Potential | W/m² | `ΔUH ≈ 2·I(x < 200) - 1·I(x > 1500)` | `ΔIND ≈ 3·I(x > 800) + 5·I(x > 1200)` | Orbital Mirrors, Solar Collectors | Solar Radiation Intensity, Cloud Coverage, Atmospheric Thickness | Solar power potential |
| **Energy** | Wind Energy Potential | W/m² | `ΔUH ≈ 1·I(x < 50) - 1·I(x > 500)` | `ΔIND ≈ 4·I(x > 200) + 6·I(x > 400)` | Wind Generators, Wind Farms | Wind Speed, Atmospheric Circulation Speed, Topography | Wind power potential |
| **Chemical** | Atmospheric Reactivity | Index (0-100) | `ΔUH ≈ 0.2·x` | `ΔIND ≈ 0.3·x` | Chemical Processors, Atmospheric Stabilizers | Gas Composition, Temperature, Ionization Level | Chemical reaction potential |
| **Chemical** | Oxidation Rate | Index (0-100) | `ΔUH ≈ 0.15·x` | `ΔIND ≈ 0.1·x` | Corrosion Inhibitors, Protective Coatings | Oxygen Mass, Humidity, Temperature | Rust, corrosion speed |
| **Chemical** | pH Level (Surface) | pH (0-14) | `ΔUH ≈ 3·I(x < 5 ∨ x > 9) + 3·I(x < 3 ∨ x > 11)` | `ΔIND ≈ 2·I(x < 4 ∨ x > 10) + 3·I(x < 2 ∨ x > 12)` | pH Controllers, Chemical Processors | SO₂ Mass, CO₂ Mass, Water pH, Geological Activity | Surface acidity/alkalinity |
| **Chemical** | Corrosion Rate | mm/year | `ΔUH ≈ 0.5·x` | `ΔIND ≈ 0.2·x` | Corrosion Inhibitors, Protective Coatings | Oxidation Rate, Humidity, SO₂ Mass, pH Level | Material degradation |
| **Optical** | Visibility Range | km | `ΔUH ≈ 5·I(x < 1) + 5·I(x < 0.1)` | `ΔIND ≈ -1·I(x < 5) - 2·I(x < 1)` | Atmospheric Processors, Scrubbers, Filters | Particulate Matter Density, Aerosol Concentration, Cloud Coverage, Humidity | Atmospheric clarity |
| **Optical** | Atmospheric Opacity | Index (0-100) | `ΔUH ≈ 0.15·x` | `ΔIND ≈ -0.1·x` | Atmospheric Processors, Scrubbers | Particulate Matter Density, Cloud Coverage, Aerosol Concentration | Light blocking |
| **Acoustic** | Noise Level | dB | `ΔUH ≈ 2·I(x > 80) + 2·I(x > 100)` | `ΔIND ≈ 1·I(x > 70) + 2·I(x > 90)` | Noise Dampeners, Sound Absorbers | Wind Speed, Geological Activity, Industrial Processes | Ambient sound level |

---

## 📚 Related Documentation

- **[ASEE Planetary Engineering](ASEE-Planetary-Engineering)** — How planet values are modified and used
- **[ASEE Engineering Progression](ASEE-Engineering-Progression)** — Technology tiers required for modification blocks
- **[What ASEE² Expands](What-ASEE-Expands)** — High-level overview of planetary engineering

---

> **Planet Values** form the foundation of planetary engineering. By understanding and modifying these values, players can transform worlds to optimize for habitability or industrial output.
