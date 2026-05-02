# 🔬 ASEE² Science and Research

The **ASEE² Measurement System** simulates real scientific research in-game while keeping it engaging and strategic. It relies on three main components: **Blocks**, **Metrics**, and **Dataslates**.

---

## 🔹 Overview

This system is designed to simulate real scientific research in-game while keeping it engaging and strategic. Players deploy specialized blocks to collect measurements of **planet values**, which are recorded as logs in **Dataslates**. These logs can be merged and improved in accuracy through strategic deployment across different locations, times, and environmental conditions.

> **Important**: The data collected by research blocks are **planet values**—the fundamental measurements that define planetary environments (temperature, atmospheric composition, radiation, etc.). See [Environment Calculation](4.1.-Environment-Calculation) for the complete list of all planet values.

---

## 1️⃣ Science Blocks

**Blocks** are the tools or instruments players build to collect Science data (planet values). Each block has:

- **Tier / Complexity**: Determines which metrics (planet values) it can measure and in what environments. Each category has **5 tiers of blocks** (Tier 1–5).
- **Operating Conditions per Metric**: The conditions that must be met for the block to take a valid measurement. This includes:
  - **Coverage**: Some blocks can scan from orbit, some only in low atmosphere, some require surface placement, and some are deep/subsurface
  - **Environmental conditions**: Weather, temperature ranges, pressure levels, etc.
  - **Power and stability requirements**: Some blocks require stable power supply, anchoring, or calibration

> **Key**: Blocks define what is measurable and where/how, but do not control accuracy improvement rules.

> 📋 **Complete Documentation**: See **[Science Blocks](5.2-Science-Blocks)** for detailed information about all science blocks, their tiers, operating conditions, and capabilities.

---

## 2️⃣ Metrics (Data Types)

**Metrics** are the **planet values** being measured. Each metric represents an actual physical quantity from the planet value categories, e.g., Average Surface Temperature, Oxygen Percentage, Surface Radiation Level. Each metric has:

### Accuracy Improvement Conditions

(Independent of block or log):

- **Spatial coverage**: Measuring from widely spaced locations improves accuracy
- **Temporal coverage**: Measuring at different times of day, cycles, or seasons
- **Environmental variation**: Measuring under varying weather, radiation events, or atmospheric states
- **Repetition**: Multiple independent measurements

### Example: Temperature Metrics

| Metric | Accuracy Improvement Conditions |
|--------|--------------------------------|
| **Average Surface Temperature** | Multiple locations; different times of day; repeated cycles |
| **Surface Temperature Deviation** | Multiple latitudes; repeated readings over short intervals |
| **Day/Night Temperature Swing** | At least one full day/night cycle; multiple sites improve precision |
| **Geothermal Gradient** | Multiple boreholes; measure at different depths; seasonal calibration |

> **Key**: Any block measuring this metric produces logs that can benefit from these improvement conditions. Multiple logs from different blocks or times are merged to improve final accuracy.

---

## 3️⃣ Dataslates

**Dataslates** are advanced storage systems that contain logs produced by research blocks. These devices efficiently store and merge measurement data from multiple sources.

> 📋 **Complete Documentation**: See **[Dataslate](5.1-Dataslate)** for detailed information on log storage, merging rules, and accuracy improvement.

---

## 4️⃣ How it Works Together

### Block Deployment

Players build blocks (tiered) based on the metric they want to measure and the environmental tier of the planet/region.

### Operating Conditions Check

Each block checks its per-metric operating conditions. Only if conditions are met does it produce a valid log.

### Data Logging

Each successful measurement creates a log entry in a Dataslate: block, value, time/cycle, location, altitude.

### Accuracy Improvement

- Metric-based improvement rules are applied to all logs of that metric
- Multiple logs from different blocks/cycles contribute cumulatively to improve accuracy

### Data Merging

After a period, all logs for a metric are merged to produce a final accurate dataset, which can then be used for:
- Research
- Contracts
- Terraforming/Xenoforming
- Trading with other players

---


## 6️⃣ Planet Value Categories

The measurement system applies to all **planet value categories**. Each category has **5 tiers of blocks** (Tier 1–5) that can measure the planet values within that category. Click on any category or planet value to view detailed information:

### [Temperature](4.1.-Environment-Calculation#planet-values)
- [Average Surface Temperature](4.1.-Environment-Calculation#average-surface-temperature), [Surface Temperature Deviation](4.1.-Environment-Calculation#surface-temperature-deviation), [Low Atmospheric Temperature](4.1.-Environment-Calculation#low-atmospheric-temperature), [High Atmospheric Temperature](4.1.-Environment-Calculation#high-atmospheric-temperature), [Day/Night Temperature Swing](4.1.-Environment-Calculation#day-night-temperature-swing), [Seasonal Temperature Variation](4.1.-Environment-Calculation#seasonal-temperature-variation), [Geothermal Gradient](4.1.-Environment-Calculation#geothermal-gradient), [Temperature Inversion Frequency](4.1.-Environment-Calculation#temperature-inversion-frequency), [Heat Capacity](4.1.-Environment-Calculation#heat-capacity), [Thermal Conductivity](4.1.-Environment-Calculation#thermal-conductivity)

### [Atmospheric](4.1.-Environment-Calculation#planet-values)
- Gas composition: [Oxygen Percentage](4.1.-Environment-Calculation#oxygen-percentage), [Carbon Dioxide Percentage](4.1.-Environment-Calculation#carbon-dioxide-percentage), [Nitrogen Percentage](4.1.-Environment-Calculation#nitrogen-percentage), [Argon Percentage](4.1.-Environment-Calculation#argon-percentage), [Helium Percentage](4.1.-Environment-Calculation#helium-percentage), [Hydrogen Percentage](4.1.-Environment-Calculation#hydrogen-percentage), [Chlorine Percentage](4.1.-Environment-Calculation#chlorine-percentage), [Greenhouse Gases](4.1.-Environment-Calculation#greenhouse-gases)
- Atmospheric properties: [Surface Atmospheric Pressure](4.1.-Environment-Calculation#surface-atmospheric-pressure), [Atmospheric Thickness](4.1.-Environment-Calculation#atmospheric-thickness), [Atmospheric Turbulence](4.1.-Environment-Calculation#atmospheric-turbulence), [Atmospheric Stability](4.1.-Environment-Calculation#atmospheric-stability), [Ozone Layer Thickness](4.1.-Environment-Calculation#ozone-layer-thickness), [Ionization Level](4.1.-Environment-Calculation#ionization-level), [Particulate Matter Density](4.1.-Environment-Calculation#particulate-matter-density), [Aerosol Concentration](4.1.-Environment-Calculation#aerosol-concentration), [Cloud Coverage](4.1.-Environment-Calculation#cloud-coverage), [Cloud Altitude](4.1.-Environment-Calculation#cloud-altitude), [Atmospheric Viscosity](4.1.-Environment-Calculation#atmospheric-viscosity)

### [Surface Composition](4.1.-Environment-Calculation#planet-values)
- [Rock Density](4.1.-Environment-Calculation#rock-density), [Metallic Content](4.1.-Environment-Calculation#metallic-content), [Ice Coverage](4.1.-Environment-Calculation#ice-coverage), [Soil Quality](4.1.-Environment-Calculation#soil-quality), [Surface Albedo](4.1.-Environment-Calculation#surface-albedo), [Surface Hardness](4.1.-Environment-Calculation#surface-hardness), [Erosion Rate](4.1.-Environment-Calculation#erosion-rate)

### [Core Composition](4.1.-Environment-Calculation#planet-values)
- [Core Temperature](4.1.-Environment-Calculation#core-temperature), [Core Pressure](4.1.-Environment-Calculation#core-pressure), [Core Density](4.1.-Environment-Calculation#core-density), [Core Rotation Speed](4.1.-Environment-Calculation#core-rotation-speed), [Mantle Temperature](4.1.-Environment-Calculation#mantle-temperature)

### [Water](4.1.-Environment-Calculation#planet-values)
- [Liquid Water Coverage](4.1.-Environment-Calculation#liquid-water-coverage), [Ice Coverage](4.1.-Environment-Calculation#ice-coverage), [Water Salinity](4.1.-Environment-Calculation#water-salinity), [Water pH](4.1.-Environment-Calculation#water-ph), [Water Temperature](4.1.-Environment-Calculation#water-temperature), [Water Flow Rate](4.1.-Environment-Calculation#water-flow-rate)

### [Radiation](4.1.-Environment-Calculation#planet-values)
- [Surface Radiation Level](4.1.-Environment-Calculation#surface-radiation-level), [Solar Radiation Intensity](4.1.-Environment-Calculation#solar-radiation-intensity), [Cosmic Ray Intensity](4.1.-Environment-Calculation#cosmic-ray-intensity), [UV Radiation Index](4.1.-Environment-Calculation#uv-radiation-index), [Gamma Ray Background](4.1.-Environment-Calculation#gamma-ray-background), [Neutron Flux](4.1.-Environment-Calculation#neutron-flux), [Alpha Particle Flux](4.1.-Environment-Calculation#alpha-particle-flux), [Beta Particle Flux](4.1.-Environment-Calculation#beta-particle-flux), [X-Ray Background](4.1.-Environment-Calculation#x-ray-background), [Radioactive Decay Rate](4.1.-Environment-Calculation#radioactive-decay-rate)

### [Magnetic Field](4.1.-Environment-Calculation#planet-values)
- [Magnetic Field Strength](4.1.-Environment-Calculation#magnetic-field-strength), [Magnetic Field Stability](4.1.-Environment-Calculation#magnetic-field-stability), [Magnetic Pole Strength](4.1.-Environment-Calculation#magnetic-pole-strength), [Magnetic Field Inclination](4.1.-Environment-Calculation#magnetic-field-inclination), [Magnetic Field Declination](4.1.-Environment-Calculation#magnetic-field-declination), [Magnetic Reversal Frequency](4.1.-Environment-Calculation#magnetic-reversal-frequency)

### [Gravity](4.1.-Environment-Calculation#planet-values)
- [Surface Gravity](4.1.-Environment-Calculation#surface-gravity), [Gravity Variation](4.1.-Environment-Calculation#gravity-variation), [Tidal Force Strength](4.1.-Environment-Calculation#tidal-force-strength)

### [Orbital](4.1.-Environment-Calculation#planet-values)
- [Orbital Eccentricity](4.1.-Environment-Calculation#orbital-eccentricity), [Orbital Period](4.1.-Environment-Calculation#orbital-period), [Stellar Distance](4.1.-Environment-Calculation#stellar-distance), [Tidal Lock Status](4.1.-Environment-Calculation#tidal-lock-status)

### [Rotation](4.1.-Environment-Calculation#planet-values)
- [Rotation Period](4.1.-Environment-Calculation#rotation-period), [Rotation Stability](4.1.-Environment-Calculation#rotation-stability), [Axial Tilt](4.1.-Environment-Calculation#axial-tilt)

### [Geological](4.1.-Environment-Calculation#planet-values)
- [Volcanic Activity Level](4.1.-Environment-Calculation#volcanic-activity-level), [Tectonic Activity Level](4.1.-Environment-Calculation#tectonic-activity-level), [Seismic Activity Frequency](4.1.-Environment-Calculation#seismic-activity-frequency), [Magma Chamber Depth](4.1.-Environment-Calculation#magma-chamber-depth)

### [Stellar](4.1.-Environment-Calculation#planet-values)
- [Stellar Type](4.1.-Environment-Calculation#stellar-type), [Stellar Luminosity](4.1.-Environment-Calculation#stellar-luminosity), [Solar Flare Frequency](4.1.-Environment-Calculation#solar-flare-frequency), [Solar Wind Intensity](4.1.-Environment-Calculation#solar-wind-intensity)

### [Electrical](4.1.-Environment-Calculation#planet-values)
- [Atmospheric Charge Density](4.1.-Environment-Calculation#atmospheric-charge-density), [Static Electricity Level](4.1.-Environment-Calculation#static-electricity-level), [Electromagnetic Interference](4.1.-Environment-Calculation#electromagnetic-interference), [Lightning Frequency](4.1.-Environment-Calculation#lightning-frequency), [Thunderstorm Frequency](4.1.-Environment-Calculation#thunderstorm-frequency)

### [Biological](4.1.-Environment-Calculation#planet-values)
- [Microbial Life Presence](4.1.-Environment-Calculation#microbial-life-presence), [Organic Matter Content](4.1.-Environment-Calculation#organic-matter-content), [Toxin Level](4.1.-Environment-Calculation#toxin-level), [Biomass Density](4.1.-Environment-Calculation#biomass-density)

### [Time](4.1.-Environment-Calculation#planet-values)
- [Year Length](4.1.-Environment-Calculation#year-length), [Seasonal Cycle Length](4.1.-Environment-Calculation#seasonal-cycle-length)

### [Energy](4.1.-Environment-Calculation#planet-values)
- [Geothermal Energy Potential](4.1.-Environment-Calculation#geothermal-energy-potential), [Solar Energy Potential](4.1.-Environment-Calculation#solar-energy-potential), [Wind Energy Potential](4.1.-Environment-Calculation#wind-energy-potential)

### [Chemical](4.1.-Environment-Calculation#planet-values)
- [Atmospheric Reactivity](4.1.-Environment-Calculation#atmospheric-reactivity), [Oxidation Rate](4.1.-Environment-Calculation#oxidation-rate), [pH Level (Surface)](4.1.-Environment-Calculation#ph-level-surface), [Corrosion Rate](4.1.-Environment-Calculation#corrosion-rate)

### [Optical](4.1.-Environment-Calculation#planet-values)
- [Visibility Range](4.1.-Environment-Calculation#visibility-range), [Atmospheric Opacity](4.1.-Environment-Calculation#atmospheric-opacity)

### [Acoustic](4.1.-Environment-Calculation#planet-values)
- [Noise Level](4.1.-Environment-Calculation#noise-level)

### Rules are the same for all categories:

- **Blocks** → determine what can be measured and where/how (5 tiers per category)
- **Metrics** → determine how accuracy improves (spatial, temporal, environmental repetition)
- **Logs** → individual recordings with block, location, cycle
- **Dataslates** → stores multiple logs for all metrics, used for final merged datasets

---

## ✅ Advantages of this System

- **Flexible and expandable** for future metrics or blocks
- **Encourages strategic deployment** of blocks across planets and cycles
- **Creates natural multiplayer interactions**: sharing logs, trading high-accuracy datasets
- **Realistic "research" feel** with measurable, improvable accuracy

---

## 🔗 Related Documentation

- **[Science Blocks](5.2-Science-Blocks)** — Detailed information about all science blocks, tiers, and operating conditions
- **[Dataslate](5.1-Dataslate)** — Advanced storage systems for research data
- **[Engineering Progression](1.3-Engineering-Progression)** — Technology tiers required for building research blocks
- **[Blocks](3.-Blocks)** — Production blocks and specialized blocks
- **[Planetary Engineering](4.-Planetary-Engineering)** — How research data is used for terraforming and xenoforming
- **[Environment Calculation](4.1.-Environment-Calculation)** — The planet values that can be measured
- **[What ASEE² Expands](1.2-What-ASEE-Expands)** — High-level overview of the science and research system

---

> **Science and Research** transforms data collection from a passive activity into an active, strategic process. By deploying blocks across different locations and times, players can build comprehensive datasets that unlock advanced research, fulfill contracts, and enable planetary engineering projects.

