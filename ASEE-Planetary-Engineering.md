# 🌍 ASEE² Planetary Engineering

Planetary Engineering represents the ultimate expression of technological mastery in ASEE²—the ability to **reshape entire worlds** to serve your goals. Instead of simple tier classifications, planets are evaluated through two dynamic **index systems** that reflect their current environmental state: **Unhabitability Index** (also called Hazardous Index) and **Industrial Index**.

Both indices are calculated from a complex web of **planet values**—temperature measurements, atmospheric composition, pressure, radiation, and more. These values interact with each other, creating **planet features** (phenomena like storms, rain, and winds) that further modify the indices. Players can modify these values using specialized blocks, gradually transforming worlds toward Earth-like conditions or optimizing them for maximum industrial output.

---

## 🔹 Overview

### Unhabitability Index (Hazardous Index)

The **Unhabitability Index** measures how dangerous and hostile a planet is for players and standard grids. Lower values mean safer conditions:
- **0**: Paradise conditions—perfectly safe, no protection needed
- **10–30**: Earth-like conditions—safe with basic equipment
- **30–50**: Moderate hazards—require environmental protection
- **50–70**: Severe conditions—require advanced protection systems
- **70–90**: Extreme hazards—require specialized equipment
- **90–100**: Lethal environments—only survivable with endgame tech
- **100+**: Beyond lethal—artificial extreme conditions

**Target for Terraforming**: Reduce Unhabitability Index to **10–30** (Earth-like range).

### Industrial Index

The **Industrial Index** measures how efficiently production blocks operate on a planet. Higher values mean:
- **Faster production speeds** for refineries, assemblers, and other production blocks
- **Reduced power consumption** for industrial operations
- **Unique byproduct generation** from extreme conditions
- **Unlocking advanced production blocks** that require specific environmental conditions

**Target Range**: Standard planets have an Industrial Index of **50**. Values above 100 provide significant bonuses, and values above 150 unlock exotic production capabilities.

### Index Relationship

- **Unhabitability and Industrial indices are independent**—a planet can have low unhabitability and low industry, or vice versa
- **Some modifications decrease one while increasing the other** (e.g., extreme heat helps production but increases unhabitability)
- **Players choose their focus**: Terraforming (minimize Unhabitability) or Xenoforming (maximize Industrial)
- **Both indices can be optimized simultaneously** with careful engineering, but it requires more effort

---

## 📊 Planet Values

Planet values are the fundamental measurements that determine both Unhabitability and Industrial indices. Each value belongs to a **category** and has a specific **measurement name**. Values are modified by players using specialized blocks, and many values interact with each other.

> 📋 **Complete Planet Values Table**: See **[Planet Values](Planet-Values)** for the comprehensive list of all planet values, their measurement units, and their effects on both indices.

### Value Effect Equations

Each planet value affects the indices through specific equations. The format is:
- **Unhabitability Index Effect**: How the value changes the Unhabitability Index (positive = more dangerous, negative = safer)
- **Industrial Index Effect**: How the value changes the Industrial Index (positive = better for industry, negative = worse)

> **Note**: Equations use the actual measured value (e.g., temperature in °C, pressure in atm, gas mass in %). Effects are cumulative—all values contribute to the final indices.

### Key Planet Value Categories

The planet values are organized into the following categories:

- **Temperature** — Surface and atmospheric temperature measurements
- **Atmospheric** — Gas composition, pressure, density, and atmospheric properties
- **Surface Composition** — Surface materials, soil, and crust properties
- **Core Composition** — Planetary core and mantle characteristics
- **Water** — Liquid water, ice, and hydrological properties
- **Radiation** — Various forms of radiation exposure
- **Magnetic Field** — Magnetic field strength and stability
- **Gravity** — Surface gravity and gravitational variations
- **Orbital** — Orbital characteristics and stellar distance
- **Rotation** — Planetary rotation and axial properties
- **Geological** — Volcanic, tectonic, and seismic activity
- **Stellar** — Star properties and solar effects
- **Electrical** — Atmospheric electrical properties
- **Biological** — Life presence and organic matter
- **Time** — Temporal and seasonal characteristics
- **Energy** — Energy potential from various sources
- **Chemical** — Chemical reactivity and corrosion
- **Optical** — Visibility and light properties
- **Acoustic** — Sound propagation and noise

For detailed information on each value, including specific equations and optimal ranges, see the **[Planet Values](Planet-Values)** document.

---

## 🌪️ Planet Features

**Planet Features** are dynamic phenomena that appear or disappear based on the combination of **planet values**, **location**, **elevation**, **time of day**, **season**, and **time of year**. Features directly affect **players** and **grids**, while planet values themselves only create the conditions for features to emerge.

> 📋 **Complete Planet Features Table**: See **[Planet Features](Planet-Features)** for the comprehensive list of all features, their trigger conditions, and their effects on players and grids.

### How Features Work

1. **Planet Values** are measured across the planet (temperature, pressure, atmospheric composition, etc.)
2. **Conditions are evaluated** based on planet values, location, elevation, time of day, season, and time of year
3. **Features activate** when trigger conditions are met
4. **Features apply effects** to players and grids in the affected area
5. **Features disappear** when conditions no longer meet the trigger requirements

### Feature Categories

- **Wind Features** — Light wind, heavy wind, storms, tornados
- **Precipitation Features** — Water rain, acid rain, molten gold rain, metallic rain, hail/ice storms
- **Electrical Features** — Thunder/lightning, electrical storms, aurora
- **Thermal Features** — Heat waves, cold snaps, thermal inversions, scorch temperature
- **Geological Features** — Geysers, lava flows, fumaroles
- **Exotic Features** — Quantum fluctuations, antimatter storms, spacetime distortions, plasma storms (Tier 5–6)

For detailed information on each feature, including specific trigger conditions and effects, see the **[Planet Features](Planet-Features)** document.

---

## 🔧 Modifying Planet Values

Players modify planet values using **specialized blocks** that adjust environmental conditions. These blocks can operate at different scales: **localized** (affects immediate area), **regional** (affects large area around block), or **planetary** (affects entire planet, requires massive infrastructure).

### Modification Block Types

#### Temperature Control
- **Temperature Regulators** — Adjust local/regional temperature
- **Orbital Mirrors** — Reflect or concentrate solar energy (planetary scale)
- **Heat Sinks** — Dissipate excess heat into space
- **Greenhouse Gas Injectors** — Increase temperature through atmospheric modification
- **Cryo Coolers** — Reduce temperature in local/regional areas

#### Atmospheric Processing
- **Atmospheric Processors** — Remove or add specific gases
- **Chemical Refineries** — Convert gases (e.g., CO₂ → O₂)
- **Gas Injectors** — Add specific gases to atmosphere
- **Scrubbers** — Remove toxic or unwanted gases
- **Atmospheric Stabilizers** — Maintain optimal gas ratios

#### Pressure Control
- **Pressure Regulators** — Adjust local/regional pressure
- **Atmospheric Compressors** — Increase pressure
- **Pressure Release Valves** — Decrease pressure
- **Gravity Manipulators** — Indirectly affect pressure (Tier 6)

#### Radiation Management
- **Radiation Shields** — Block or reduce radiation
- **Magnetic Field Generators** — Deflect charged particles
- **Atmospheric Thickeners** — Increase shielding through atmosphere
- **Radiation Absorbers** — Convert radiation to energy

#### Water Management
- **Water Extractors** — Extract water from ice or atmosphere
- **Water Injectors** — Add water to environment
- **Humidity Controllers** — Manage water vapor levels
- **Ice Melters** — Convert ice to liquid water

#### Feature Control
- **Wind Generators/Suppressors** — Create or reduce wind
- **Storm Controllers** — Manage storm formation
- **Precipitation Regulators** — Control rain/snow formation
- **Atmospheric Stabilizers** — Prevent extreme feature formation

### Multi-Stage Modification

Complex modifications require **multi-stage block systems**:

1. **Analysis Stage** — Environmental sensors identify current values
2. **Planning Stage** — Calculate required modifications
3. **Implementation Stage** — Deploy modification blocks
4. **Stabilization Stage** — Maintain new conditions
5. **Optimization Stage** — Fine-tune for target indices

### Production Block Side Effects

Some **production blocks modify planet values by default** as part of their operation:

- **Heating-based production blocks** (Smelters, Furnaces) → Produce CO₂, increase temperature
- **Chemical Refineries** → May release toxic gases, modify atmospheric composition
- **Nuclear Reactors** → Increase radiation levels, produce heat
- **Fusion Reactors** → Produce extreme heat, modify electromagnetic fields
- **Exotic Matter Processors** → Create quantum fluctuations, modify spacetime

Players must account for these side effects when planning industrial operations.

---

## 👤 Player Survivability Problems & Solutions

Environmental hazards create **player survivability problems** that must be solved through equipment and infrastructure.

### Problem Categories

#### Temperature Extremes
- **Problem**: Extreme heat or cold damages player health
- **Suit Module Solution**: **Thermal Regulators** (time-limited by suit power, more advanced = longer duration, up to unlimited)
- **Grid-Wide Solution**: **Climate Control Blocks** (provide basic survivability inside sealed grid rooms, consume power/resources)
- **Area-Wide Solution**: **Atmospheric Stabilizers** (create safe zones around grid, consume power/resources, no sealed room required)

#### Toxic Atmospheres
- **Problem**: Toxic gases damage player health
- **Suit Module Solution**: **Atmospheric Recyclers/Filters** (time-limited by suit power)
- **Grid-Wide Solution**: **Air Scrubbers** (clean air in sealed rooms, consume power/resources)
- **Area-Wide Solution**: **Atmospheric Purifiers** (create safe zones, consume power/resources)

#### Radiation Exposure
- **Problem**: Radiation damages player health over time
- **Suit Module Solution**: **Radiation Shielding Modules** (time-limited by suit power)
- **Grid-Wide Solution**: **Radiation Shields** (protect sealed rooms, consume power)
- **Area-Wide Solution**: **Magnetic Field Generators** (deflect radiation in area, consume power)

#### Pressure Extremes
- **Problem**: Low or high pressure damages player health
- **Suit Module Solution**: **Pressure Regulators** (time-limited by suit power)
- **Grid-Wide Solution**: **Pressure Stabilizers** (maintain pressure in sealed rooms, consume power)
- **Area-Wide Solution**: **Atmospheric Pressure Controllers** (adjust pressure in area, consume power/resources)

#### Electrical Hazards
- **Problem**: Lightning/EMP damage player electronics and health
- **Suit Module Solution**: **EMP Dampeners** (time-limited by suit power)
- **Grid-Wide Solution**: **Faraday Cages** (protect sealed rooms, consume power)
- **Area-Wide Solution**: **EMP Field Generators** (neutralize electrical hazards in area, consume power)

### Solution Progression

- **Basic Suit Modules**: Provide 5–15 minutes of protection (Tier 2–3)
- **Advanced Suit Modules**: Provide 30–60 minutes of protection (Tier 4–5)
- **Exotic Suit Modules**: Provide unlimited protection (Tier 6)
- **Grid-Wide Blocks**: Require sealed rooms, consume moderate power/resources
- **Area-Wide Blocks**: No sealed room required, consume significant power/resources

---

## 🏗️ Grid Survivability Problems & Solutions

Environmental hazards create **grid survivability problems** that damage or destroy blocks over time.

### Problem Categories

#### Rust/Corrosion
- **Problem**: Water/humidity causes grids to rust, especially stationary grids
- **Solution**: **Special Grid Materials** (Titanium, Ceramic-composite blocks resist rust)
- **Solution**: **Corrosion Inhibitors** (function blocks that protect nearby blocks, consume resources)
- **Solution**: **Humidity Controllers** (reduce humidity in area, prevent rust formation)

#### Heat Damage
- **Problem**: Extreme heat damages or melts blocks
- **Solution**: **Heat-Resistant Materials** (Ceramic-composite, Refractory blocks)
- **Solution**: **Cooling Systems** (function blocks that cool nearby blocks, consume power)
- **Solution**: **Thermal Shields** (protect blocks from heat, consume power)

#### Cold Damage
- **Problem**: Extreme cold causes materials to become brittle, crack
- **Solution**: **Cold-Resistant Materials** (Alloy-composite blocks, specialized structural materials)
- **Solution**: **Heating Systems** (function blocks that heat nearby blocks, consume power)
- **Solution**: **Thermal Insulation** (protect blocks from cold, consume power)

#### Acid/Erosion
- **Problem**: Acid rain or corrosive atmospheres erode blocks
- **Solution**: **Acid-Resistant Materials** (Ceramic-composite, specialized coatings)
- **Solution**: **Corrosion Shields** (function blocks that protect from acid, consume resources)
- **Solution**: **Atmospheric Neutralizers** (remove corrosive gases, consume power/resources)

#### Radiation Damage
- **Problem**: Radiation damages electronics and structural integrity
- **Solution**: **Radiation-Shielded Blocks** (specialized materials block radiation)
- **Solution**: **Radiation Shields** (function blocks that protect nearby blocks, consume power)
- **Solution**: **Magnetic Field Generators** (deflect radiation, protect area, consume power)

#### Pressure Stress
- **Problem**: Extreme pressure crushes or damages blocks
- **Solution**: **Pressure-Resistant Materials** (Reinforced structural blocks, specialized alloys)
- **Solution**: **Pressure Equalizers** (function blocks that equalize pressure, consume power)
- **Solution**: **Structural Reinforcements** (strengthen grid structure, consume resources)

#### Wind/Storm Damage
- **Problem**: High winds or storms damage exposed blocks
- **Solution**: **Aerodynamic Designs** (reduce wind resistance)
- **Solution**: **Structural Reinforcements** (strengthen against wind stress)
- **Solution**: **Storm Shields** (function blocks that protect from wind/storm damage, consume power)

### Solution Progression

- **Basic Protection**: Standard blocks with minor resistance (Tier 2–3)
- **Advanced Protection**: Specialized materials and function blocks (Tier 4–5)
- **Exotic Protection**: Ultimate resistance and protection systems (Tier 6)

---

## 🎯 Terraforming vs. Xenoforming

### Terraforming (Minimize Unhabitability Index)

**Goal**: Adjust planet values toward Earth-like conditions to minimize Unhabitability Index (target: 10–30).

**Approach**:
- Reduce extreme temperatures to -20°C to 50°C range
- Optimize atmospheric composition (increase O₂ to 15–25%, reduce toxic gases)
- Adjust pressure to 0.8–1.2 atm range
- Ensure water availability
- Reduce radiation, solar flares
- Strengthen magnetic field
- Eliminate dangerous planet features (storms, acid rain, etc.)

**Benefits**:
- Easier survival with basic equipment
- Standard blocks function without specialized protection
- Lower maintenance costs
- Reduced power consumption for environmental systems
- Prime real estate for colonization

**Challenges**:
- Requires massive infrastructure
- Long-term commitment
- May reduce Industrial Index (losing production bonuses)

### Xenoforming (Maximize Industrial Index)

**Goal**: Adjust planet values to maximize Industrial Index, even if it increases Unhabitability.

**Approach**:
- Create extreme temperatures for production bonuses
- Modify atmospheric composition for industrial benefits (high CO₂, methane, etc.)
- Increase pressure for reactor cooling benefits
- Harness dangerous features (storms, radiation, etc.) for power
- Create conditions that unlock advanced production blocks

**Benefits**:
- Massive production speed bonuses
- Reduced power consumption for industrial operations
- Unique byproduct generation
- Unlocks exotic production blocks
- Economic dominance

**Challenges**:
- Requires advanced protection systems
- Dangerous for players and grids (high Unhabitability Index)
- High maintenance costs
- May increase Unhabitability Index significantly

### Balanced Approach

Players can **optimize both indices simultaneously** with careful engineering:
- Optimize for moderate Unhabitability (30–50) while maximizing Industrial (100+)
- Use advanced protection to operate in optimized industrial zones
- Create safe zones (low Unhabitability) within industrial zones (high Industrial)

---

## 📋 Contract Integration

Planetary engineering projects are advanced through **contract missions**:

### Early-Stage Contracts
- Deploy environmental sensors
- Install basic modification blocks
- Collect baseline data
- Deliver modification materials

### Mid-Stage Contracts
- Build modification infrastructure
- Defend modification facilities
- Validate environmental changes
- Maintain modification systems

### Late-Stage Contracts
- Coordinate large-scale projects
- Defend critical infrastructure
- Validate complete transformations
- Establish self-sustaining systems

### Contract Rewards
- **Blueprints**: Unlock modification blocks
- **Rare Materials**: Receive exotic components
- **Intel**: GPS coordinates for optimal sites
- **Faction Standing**: Gain reputation
- **Temporary Access**: Use advanced tools

---

## ⚙️ Server Settings & Scalability

Planetary engineering scales based on server configuration:

- **Solo/Small Group**: Localized modifications, days to weeks
- **Medium Group**: Regional modifications, weeks to months
- **Large Group**: Planetary modifications, months of effort

Server admins can configure:
- Modification block effectiveness
- Resource costs
- Time requirements
- Maintenance needs
- Index calculation formulas

---

## 🔗 Integration with Other Systems

### Environmental Systems
- Planetary engineering directly modifies planet values
- Changes affect Unhabitability and Industrial indices
- Modified environments provide bonuses/penalties

### Production Blocks
- Industrial Index affects production speed and efficiency
- Some production blocks require specific planet values
- Production blocks modify planet values as side effects

### Survivability Systems
- Unhabitability Index affects required protection levels
- Modified environments change suit module requirements
- Grid protection needs change with environmental modifications

### Contracts & Colonization
- Engineering projects advanced through contracts
- Completed projects increase colonization index
- Different contract paths unlock different capabilities

### Research & Science
- Environmental modifications create research opportunities
- Modified planets provide unique data collection conditions
- Engineering projects require research data

---

## 📚 Related Documentation

- **[ASEE Engineering Progression](ASEE-Engineering-Progression)** — Technology tiers required for modification blocks
- **[What ASEE² Expands](What-ASEE-Expands)** — High-level overview of planetary engineering
- **[ASEE Production Blocks](ASEE-Production-Blocks)** — Machines that benefit from Industrial Index
- **[ASEE Components](ASEE-Components)** — Materials required for modification blocks

---

> **Planetary Engineering** transforms planets from simple resource sources into strategic assets defined by **Unhabitability** and **Industrial** indices. Whether you choose to create safe, Earth-like worlds or optimize for maximum industrial output, reshaping planets represents the pinnacle of engineering achievement in ASEE².
