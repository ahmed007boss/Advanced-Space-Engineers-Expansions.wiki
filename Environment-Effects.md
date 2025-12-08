# 🌍 ASEE² Environment Effects

This document defines the possible **environment effects** that can be applied to **players** and **grids** based on planet features. Each effect has multiple **levels** that determine the severity or intensity of the effect.

> **Note**: Environment effects are applied by **planet features** (see [Planet Features](Planet-Features)). Features trigger based on planet values and environmental conditions, then apply these effects to players and grids in the affected area.

---

## 📋 Environment Effects Table

| Effect Name | Level | Description | Effect |
|-------------|-------|-------------|--------|
| <a id="minor-damage"></a>Minor Damage | 1 | Continuous minor health drain | -0.5 Player HP/s |
| <a id="moderate-damage"></a>Moderate Damage | 2 | Continuous moderate health drain | -1 Player HP/s |
| <a id="significant-damage"></a>Significant Damage | 3 | Continuous significant health drain | -2 Player HP/s |
| <a id="severe-damage"></a>Severe Damage | 4 | Continuous severe health drain | -5 Player HP/s |
| <a id="critical-damage"></a>Critical Damage | 5 | Continuous critical health drain | -10 Player HP/s |
| <a id="slight-speed-reduction"></a>Slight Speed Reduction | 1 | Minor movement speed reduction | -5% Player movement speed|
| <a id="moderate-speed-reduction"></a>Moderate Speed Reduction | 2 | Moderate movement speed reduction | -10% Player movement speed |
| <a id="significant-speed-reduction"></a>Significant Speed Reduction | 3 | Significant movement speed reduction | -25% Player movement speed|
| <a id="severe-speed-reduction"></a>Severe Speed Reduction | 4 | Severe movement speed reduction | -50% Player movement speed|
| <a id="extreme-speed-reduction"></a>Extreme Speed Reduction | 5 | Extreme movement speed reduction | -75% Player movement speed |
| <a id="slight-thruster-reduction"></a>Slight Thruster Reduction | 1 | Minor thruster efficiency reduction | -5% thruster output |
| <a id="moderate-thruster-reduction"></a>Moderate Thruster Reduction | 2 | Moderate thruster efficiency reduction | -10% thruster output |
| <a id="significant-thruster-reduction"></a>Significant Thruster Reduction | 3 | Significant thruster efficiency reduction | -25% thruster output |
| <a id="severe-thruster-reduction"></a>Severe Thruster Reduction | 4 | Severe thruster efficiency reduction | -50% thruster output |
| <a id="extreme-thruster-reduction"></a>Extreme Thruster Reduction | 5 | Extreme thruster efficiency reduction | -75% thruster output |
| <a id="thruster-failure"></a>Thruster Failure | 6 | Complete thruster failure | thrusters disabled |
| <a id="slight-solar-boost"></a>Slight Solar Boost | 1 | Minor increase in solar power generation | +10% solar power output |
| <a id="moderate-solar-boost"></a>Moderate Solar Boost | 2 | Moderate increase in solar power generation | +25% solar power output |
| <a id="significant-solar-boost"></a>Significant Solar Boost | 3 | Significant increase in solar power generation | +50% solar power output |
| <a id="high-solar-boost"></a>High Solar Boost | 4 | High increase in solar power generation | +100% solar power output |
| <a id="extreme-solar-boost"></a>Extreme Solar Boost | 5 | Extreme increase in solar power generation | +200% solar power output |
| <a id="reduced-solar-light"></a>Reduced Solar Light | 1 | Minor reduction in solar illumination | -10% Player visibility range, -5% solar panel efficiency |
| <a id="reduced-solar-light"></a>Reduced Solar Light | 2 | Moderate reduction in solar illumination | -25% Player visibility range, -10% solar panel efficiency |
| <a id="reduced-solar-light"></a>Reduced Solar Light | 3 | Significant reduction in solar illumination | -50% Player visibility range, -25% solar panel efficiency |
| <a id="reduced-solar-light"></a>Reduced Solar Light | 4 | Severe reduction in solar illumination | -75% Player visibility range, -50% solar panel efficiency |
| <a id="reduced-solar-light"></a>Reduced Solar Light | 5 | Extreme reduction in solar illumination | -90% Player visibility range, -75% solar panel efficiency |
| <a id="enhanced-solar-light"></a>Enhanced Solar Light | 1 | Minor increase in solar illumination | +10% Player visibility range, +5% solar panel efficiency |
| <a id="enhanced-solar-light"></a>Enhanced Solar Light | 2 | Moderate increase in solar illumination | +25% Player visibility range, +10% solar panel efficiency |
| <a id="enhanced-solar-light"></a>Enhanced Solar Light | 3 | Significant increase in solar illumination | +50% Player visibility range, +25% solar panel efficiency |
| <a id="enhanced-solar-light"></a>Enhanced Solar Light | 4 | High increase in solar illumination | +75% Player visibility range, +50% solar panel efficiency |
| <a id="enhanced-solar-light"></a>Enhanced Solar Light | 5 | Extreme increase in solar illumination | +100% Player visibility range, +100% solar panel efficiency |
| <a id="solar-glare"></a>Solar Glare | 1 | Minor solar glare affecting vision | -5% Player visibility range, minor eye strain |
| <a id="solar-glare"></a>Solar Glare | 2 | Moderate solar glare affecting vision | -15% Player visibility range, moderate eye strain |
| <a id="solar-glare"></a>Solar Glare | 3 | Significant solar glare affecting vision | -30% Player visibility range, significant eye strain |
| <a id="solar-glare"></a>Solar Glare | 4 | Severe solar glare affecting vision | -50% Player visibility range, severe eye strain |
| <a id="solar-glare"></a>Solar Glare | 5 | Extreme solar glare affecting vision | -70% Player visibility range, extreme eye strain |
| <a id="slight-wind-boost"></a>Slight Wind Boost | 1 | Minor increase in wind power generation | +10% wind power output |
| <a id="moderate-wind-boost"></a>Moderate Wind Boost | 2 | Moderate increase in wind power generation | +25% wind power output |
| <a id="significant-wind-boost"></a>Significant Wind Boost | 3 | Significant increase in wind power generation | +50% wind power output |
| <a id="high-wind-boost"></a>High Wind Boost | 4 | High increase in wind power generation | +100% wind power output |
| <a id="extreme-wind-boost"></a>Extreme Wind Boost | 5 | Extreme increase in wind power generation | +200% wind power output |
| <a id="slight-crafting-speed"></a>Slight Crafting Speed | 1 | Minor increase in production speed | +5% Production Block production speed |
| <a id="moderate-crafting-speed"></a>Moderate Crafting Speed | 2 | Moderate increase in production speed | +10% Production Block production speed |
| <a id="significant-crafting-speed"></a>Significant Crafting Speed | 3 | Significant increase in production speed | +25% Production Block production speed |
| <a id="high-crafting-speed"></a>High Crafting Speed | 4 | High increase in production speed | +50% Production Block production speed |
| <a id="very-high-crafting-speed"></a>Very High Crafting Speed | 5 | Very high increase in production speed | +100% Production Block production speed |
| <a id="extreme-crafting-speed"></a>Extreme Crafting Speed | 6 | Extreme increase in production speed | +150% Production Block production speed |
| <a id="maximum-crafting-speed"></a>Maximum Crafting Speed | 7 | Maximum increase in production speed | +200% Production Block production speed |
| <a id="ultra-crafting-speed"></a>Ultra Crafting Speed | 8 | Ultra increase in production speed | +300% Production Block production speed |
| <a id="extreme-ultra-crafting-speed"></a>Extreme Ultra Crafting Speed | 9 | Extreme ultra increase in production speed | +400% Production Block production speed |
| <a id="maximum-ultra-crafting-speed"></a>Maximum Ultra Crafting Speed | 10 | Maximum ultra increase in production speed | +500% Production Block production speed |
| <a id="slight-resource-return"></a>Slight Resource Return | 1 | Minor resource return after production | +2% Production Block resource return |
| <a id="moderate-resource-return"></a>Moderate Resource Return | 2 | Moderate resource return after production | +5% Production Block resource return |
| <a id="significant-resource-return"></a>Significant Resource Return | 3 | Significant resource return after production | +10% Production Block resource return |
| <a id="high-resource-return"></a>High Resource Return | 4 | High resource return after production | +15% Production Block resource return |
| <a id="extreme-resource-return"></a>Extreme Resource Return | 5 | Extreme resource return after production | +20% Production Block resource return |
| <a id="reduced-warmup-time"></a>Reduced Warmup Time | 1 | Minor reduction in heat-based production block warmup time | -5% Heat-based Production Block warmup time |
| <a id="reduced-warmup-time"></a>Reduced Warmup Time | 2 | Moderate reduction in heat-based production block warmup time | -10% Heat-based Production Block warmup time |
| <a id="reduced-warmup-time"></a>Reduced Warmup Time | 3 | Significant reduction in heat-based production block warmup time | -25% Heat-based Production Block warmup time |
| <a id="reduced-warmup-time"></a>Reduced Warmup Time | 4 | High reduction in heat-based production block warmup time | -50% Heat-based Production Block warmup time |
| <a id="reduced-warmup-time"></a>Reduced Warmup Time | 5 | Extreme reduction in heat-based production block warmup time | -75% Heat-based Production Block warmup time |
| <a id="increased-warmup-time"></a>Increased Warmup Time | 1 | Minor increase in heat-based production block warmup time | +10% Heat-based Production Block warmup time |
| <a id="increased-warmup-time"></a>Increased Warmup Time | 2 | Moderate increase in heat-based production block warmup time | +25% Heat-based Production Block warmup time |
| <a id="increased-warmup-time"></a>Increased Warmup Time | 3 | Significant increase in heat-based production block warmup time | +50% Heat-based Production Block warmup time |
| <a id="increased-warmup-time"></a>Increased Warmup Time | 4 | High increase in heat-based production block warmup time | +100% Heat-based Production Block warmup time |
| <a id="increased-warmup-time"></a>Increased Warmup Time | 5 | Extreme increase in heat-based production block warmup time | +200% Heat-based Production Block warmup time |
| <a id="slight-block-damage"></a>Slight Block Damage | 1 | Minor damage to exposed blocks | -0.1 Outer Block HP/s |
| <a id="moderate-block-damage"></a>Moderate Block Damage | 2 | Moderate damage to exposed blocks | -0.5 Outer Block HP/s |
| <a id="significant-block-damage"></a>Significant Block Damage | 3 | Significant damage to exposed blocks | -1 Outer Block HP/s |
| <a id="severe-block-damage"></a>Severe Block Damage | 4 | Severe damage to exposed blocks | -2 Outer Block HP/s |
| <a id="extreme-block-damage"></a>Extreme Block Damage | 5 | Extreme damage to exposed blocks | -5 Outer Block HP/s |
| <a id="slight-efficiency-boost"></a>Slight Efficiency Boost | 1 | Minor increase in production efficiency | +5% Production Block efficiency |
| <a id="moderate-efficiency-boost"></a>Moderate Efficiency Boost | 2 | Moderate increase in production efficiency | +10% Production Block efficiency |
| <a id="significant-efficiency-boost"></a>Significant Efficiency Boost | 3 | Significant increase in production efficiency | +25% Production Block efficiency |
| <a id="high-efficiency-boost"></a>High Efficiency Boost | 4 | High increase in production efficiency | +50% Production Block efficiency |
| <a id="extreme-efficiency-boost"></a>Extreme Efficiency Boost | 5 | Extreme increase in production efficiency | +100% Production Block efficiency |
| <a id="slight-efficiency-reduction"></a>Slight Efficiency Reduction | 1 | Minor decrease in production efficiency | -5% Production Block efficiency |
| <a id="moderate-efficiency-reduction"></a>Moderate Efficiency Reduction | 2 | Moderate decrease in production efficiency | -10% Production Block efficiency |
| <a id="significant-efficiency-reduction"></a>Significant Efficiency Reduction | 3 | Significant decrease in production efficiency | -25% Production Block efficiency |
| <a id="severe-efficiency-reduction"></a>Severe Efficiency Reduction | 4 | Severe decrease in production efficiency | -50% Production Block efficiency |
| <a id="extreme-efficiency-reduction"></a>Extreme Efficiency Reduction | 5 | Extreme decrease in production efficiency | -75% Production Block efficiency |
| <a id="slight-combustion-boost"></a>Slight Combustion Boost | 1 | Minor increase in combustion efficiency | +5% combustion efficiency |
| <a id="moderate-combustion-boost"></a>Moderate Combustion Boost | 2 | Moderate increase in combustion efficiency | +10% combustion efficiency |
| <a id="significant-combustion-boost"></a>Significant Combustion Boost | 3 | Significant increase in combustion efficiency | +25% combustion efficiency |
| <a id="high-combustion-boost"></a>High Combustion Boost | 4 | High increase in combustion efficiency | +50% combustion efficiency |
| <a id="extreme-combustion-boost"></a>Extreme Combustion Boost | 5 | Extreme increase in combustion efficiency | +100% combustion efficiency |
| <a id="slight-combustion-reduction"></a>Slight Combustion Reduction | 1 | Minor decrease in combustion efficiency | -5% combustion efficiency |
| <a id="moderate-combustion-reduction"></a>Moderate Combustion Reduction | 2 | Moderate decrease in combustion efficiency | -10% combustion efficiency |
| <a id="significant-combustion-reduction"></a>Significant Combustion Reduction | 3 | Significant decrease in combustion efficiency | -25% combustion efficiency |
| <a id="severe-combustion-reduction"></a>Severe Combustion Reduction | 4 | Severe decrease in combustion efficiency | -50% combustion efficiency |
| <a id="extreme-combustion-reduction"></a>Extreme Combustion Reduction | 5 | Extreme decrease in combustion efficiency | -100% combustion efficiency (combustion failure) |
| <a id="slight-radiation-exposure"></a>Slight Radiation Exposure | 1 | Minor increase in radiation exposure | +10% radiation exposure |
| <a id="moderate-radiation-exposure"></a>Moderate Radiation Exposure | 2 | Moderate increase in radiation exposure | +25% radiation exposure |
| <a id="significant-radiation-exposure"></a>Significant Radiation Exposure | 3 | Significant increase in radiation exposure | +50% radiation exposure |
| <a id="high-radiation-exposure"></a>High Radiation Exposure | 4 | High increase in radiation exposure | +100% radiation exposure |
| <a id="extreme-radiation-exposure"></a>Extreme Radiation Exposure | 5 | Extreme increase in radiation exposure | +200% radiation exposure |
| <a id="slight-radiation-protection"></a>Slight Radiation Protection | 1 | Minor increase in radiation protection | -5% radiation exposure |
| <a id="moderate-radiation-protection"></a>Moderate Radiation Protection | 2 | Moderate increase in radiation protection | -10% radiation exposure |
| <a id="significant-radiation-protection"></a>Significant Radiation Protection | 3 | Significant increase in radiation protection | -25% radiation exposure |
| <a id="high-radiation-protection"></a>High Radiation Protection | 4 | High increase in radiation protection | -50% radiation exposure |
| <a id="extreme-radiation-protection"></a>Extreme Radiation Protection | 5 | Extreme increase in radiation protection | -75% radiation exposure |
| <a id="slight-aerodynamics-boost"></a>Slight Aerodynamics Boost | 1 | Minor improvement in aerodynamics | +5% aerodynamics efficiency |
| <a id="moderate-aerodynamics-boost"></a>Moderate Aerodynamics Boost | 2 | Moderate improvement in aerodynamics | +10% aerodynamics efficiency |
| <a id="significant-aerodynamics-boost"></a>Significant Aerodynamics Boost | 3 | Significant improvement in aerodynamics | +25% aerodynamics efficiency |
| <a id="high-aerodynamics-boost"></a>High Aerodynamics Boost | 4 | High improvement in aerodynamics | +50% aerodynamics efficiency |
| <a id="extreme-aerodynamics-boost"></a>Extreme Aerodynamics Boost | 5 | Extreme improvement in aerodynamics | +100% aerodynamics efficiency |
| <a id="slight-aerodynamics-reduction"></a>Slight Aerodynamics Reduction | 1 | Minor decrease in aerodynamics | -5% aerodynamics efficiency |
| <a id="moderate-aerodynamics-reduction"></a>Moderate Aerodynamics Reduction | 2 | Moderate decrease in aerodynamics | -10% aerodynamics efficiency |
| <a id="significant-aerodynamics-reduction"></a>Significant Aerodynamics Reduction | 3 | Significant decrease in aerodynamics | -25% aerodynamics efficiency |
| <a id="severe-aerodynamics-reduction"></a>Severe Aerodynamics Reduction | 4 | Severe decrease in aerodynamics | -50% aerodynamics efficiency |
| <a id="extreme-aerodynamics-reduction"></a>Extreme Aerodynamics Reduction | 5 | Extreme decrease in aerodynamics | -75% aerodynamics efficiency |
| <a id="slight-power-generation-reduction"></a>Slight Power Generation Reduction | 1 | Minor decrease in power generation | -5% power generation |
| <a id="moderate-power-generation-reduction"></a>Moderate Power Generation Reduction | 2 | Moderate decrease in power generation | -10% power generation |
| <a id="significant-power-generation-reduction"></a>Significant Power Generation Reduction | 3 | Significant decrease in power generation | -25% power generation |
| <a id="severe-power-generation-reduction"></a>Severe Power Generation Reduction | 4 | Severe decrease in power generation | -50% power generation |
| <a id="extreme-power-generation-reduction"></a>Extreme Power Generation Reduction | 5 | Extreme decrease in power generation | -75% power generation |
| <a id="comfortable"></a>Comfortable | 1 | Optimal comfort conditions | No negative effects, +1% Player stamina regeneration |
| <a id="minor-discomfort"></a>Minor Discomfort | 1 | Slight discomfort | -1% Player stamina regeneration |
| <a id="moderate-discomfort"></a>Moderate Discomfort | 2 | Moderate discomfort | -5% Player stamina regeneration |
| <a id="significant-discomfort"></a>Significant Discomfort | 3 | Significant discomfort | -10% Player stamina regeneration |
| <a id="severe-discomfort"></a>Severe Discomfort | 4 | Severe discomfort | -20% Player stamina regeneration |
| <a id="structural-stress"></a>Structural Stress | 1 | Minor structural stress on grids | -0.1 Grid structural integrity/s |
| <a id="moderate-structural-stress"></a>Moderate Structural Stress | 2 | Moderate structural stress on grids | -0.5 Grid structural integrity/s |
| <a id="significant-structural-stress"></a>Significant Structural Stress | 3 | Significant structural stress on grids | -1 Grid structural integrity/s |
| <a id="severe-structural-stress"></a>Severe Structural Stress | 4 | Severe structural stress on grids | -2 Grid structural integrity/s |
| <a id="extreme-structural-stress"></a>Extreme Structural Stress | 5 | Extreme structural stress on grids | -5 Grid structural integrity/s |
| <a id="wind-power-loss"></a>Wind Power Loss | 1 | Reduction in wind power generation | -10% wind power output |
| <a id="moderate-wind-power-loss"></a>Moderate Wind Power Loss | 2 | Moderate reduction in wind power generation | -25% wind power output |
| <a id="significant-wind-power-loss"></a>Significant Wind Power Loss | 3 | Significant reduction in wind power generation | -50% wind power output |
| <a id="equipment-failure-risk"></a>Equipment Failure Risk | 1 | Minor risk of equipment failure | 1% chance of equipment failure per minute |
| <a id="moderate-equipment-failure-risk"></a>Moderate Equipment Failure Risk | 2 | Moderate risk of equipment failure | 2% chance of equipment failure per minute |
| <a id="significant-equipment-failure-risk"></a>Significant Equipment Failure Risk | 3 | Significant risk of equipment failure | 5% chance of equipment failure per minute |
| <a id="severe-equipment-failure-risk"></a>Severe Equipment Failure Risk | 4 | Severe risk of equipment failure | 10% chance of equipment failure per minute |
| <a id="extreme-equipment-failure-risk"></a>Extreme Equipment Failure Risk | 5 | Extreme risk of equipment failure | 20% chance of equipment failure per minute |
| <a id="fire-hazard"></a>Fire Hazard | 1 | Minor fire risk | 1% chance of fire per minute |
| <a id="moderate-fire-hazard"></a>Moderate Fire Hazard | 2 | Moderate fire risk | 2% chance of fire per minute |
| <a id="significant-fire-hazard"></a>Significant Fire Hazard | 3 | Significant fire risk | 5% chance of fire per minute |
| <a id="severe-fire-hazard"></a>Severe Fire Hazard | 4 | Severe fire risk | 10% chance of fire per minute |
| <a id="extreme-fire-hazard"></a>Extreme Fire Hazard | 5 | Extreme fire risk | 20% chance of fire per minute |
| <a id="optimal-oxygen"></a>Optimal Oxygen | 1 | Optimal oxygen levels for breathing | No negative effects, +2% Player stamina regeneration |
| <a id="mild-oxygen-deprivation"></a>Mild Oxygen Deprivation | 1 | Slight oxygen deficiency | -2% Player stamina regeneration, minor breathing difficulty |
| <a id="moderate-oxygen-deprivation"></a>Moderate Oxygen Deprivation | 2 | Moderate oxygen deficiency | -5% Player stamina regeneration, breathing difficulty |
| <a id="significant-oxygen-deprivation"></a>Significant Oxygen Deprivation | 3 | Significant oxygen deficiency | -10% Player stamina regeneration, significant breathing difficulty, [Minor Damage](Environment-Effects#minor-damage) (Level 1) |
| <a id="severe-oxygen-deprivation"></a>Severe Oxygen Deprivation | 4 | Severe oxygen deficiency | -20% Player stamina regeneration, severe breathing difficulty, [Moderate Damage](Environment-Effects#moderate-damage) (Level 2) |
| <a id="extreme-oxygen-deprivation"></a>Extreme Oxygen Deprivation | 5 | Extreme oxygen deficiency | -50% Player stamina regeneration, extreme breathing difficulty, [Severe Damage](Environment-Effects#severe-damage) (Level 4), risk of unconsciousness |
| <a id="asphyxiation"></a>Asphyxiation | 6 | Complete lack of oxygen | [Critical Damage](Environment-Effects#critical-damage) (Level 5), immediate unconsciousness risk, lethal |
| <a id="oxygen-enrichment"></a>Oxygen Enrichment | 1 | Slightly elevated oxygen levels | +1% Player stamina regeneration, slight breathing enhancement |
| <a id="high-oxygen"></a>High Oxygen | 2 | High oxygen levels | +2% Player stamina regeneration, [Moderate Fire Hazard](Environment-Effects#moderate-fire-hazard) |
| <a id="extreme-oxygen"></a>Extreme Oxygen | 3 | Extreme oxygen levels | +3% Player stamina regeneration, oxygen toxicity symptoms, [Significant Fire Hazard](Environment-Effects#significant-fire-hazard) |
| <a id="slight-burn-machine-combustion-boost"></a>Slight Burn Machine Combustion Boost | 1 | Minor increase in burn-based machine combustion efficiency | +5% Burn-based Production Block combustion efficiency |
| <a id="moderate-burn-machine-combustion-boost"></a>Moderate Burn Machine Combustion Boost | 2 | Moderate increase in burn-based machine combustion efficiency | +10% Burn-based Production Block combustion efficiency |
| <a id="significant-burn-machine-combustion-boost"></a>Significant Burn Machine Combustion Boost | 3 | Significant increase in burn-based machine combustion efficiency | +25% Burn-based Production Block combustion efficiency |
| <a id="high-burn-machine-combustion-boost"></a>High Burn Machine Combustion Boost | 4 | High increase in burn-based machine combustion efficiency | +50% Burn-based Production Block combustion efficiency |
| <a id="extreme-burn-machine-combustion-boost"></a>Extreme Burn Machine Combustion Boost | 5 | Extreme increase in burn-based machine combustion efficiency | +100% Burn-based Production Block combustion efficiency |
| <a id="slight-burn-machine-combustion-reduction"></a>Slight Burn Machine Combustion Reduction | 1 | Minor decrease in burn-based machine combustion efficiency | -5% Burn-based Production Block combustion efficiency |
| <a id="moderate-burn-machine-combustion-reduction"></a>Moderate Burn Machine Combustion Reduction | 2 | Moderate decrease in burn-based machine combustion efficiency | -10% Burn-based Production Block combustion efficiency |
| <a id="significant-burn-machine-combustion-reduction"></a>Significant Burn Machine Combustion Reduction | 3 | Significant decrease in burn-based machine combustion efficiency | -25% Burn-based Production Block combustion efficiency |
| <a id="severe-burn-machine-combustion-reduction"></a>Severe Burn Machine Combustion Reduction | 4 | Severe decrease in burn-based machine combustion efficiency | -50% Burn-based Production Block combustion efficiency |
| <a id="extreme-burn-machine-combustion-reduction"></a>Extreme Burn Machine Combustion Reduction | 5 | Extreme decrease in burn-based machine combustion efficiency | -75% Burn-based Production Block combustion efficiency |
| <a id="burn-machine-combustion-failure"></a>Burn Machine Combustion Failure | 6 | Complete failure of burn-based machine combustion | Burn-based Production Blocks cannot operate, fuel consumption stops |
| <a id="slight-thruster-combustion-boost"></a>Slight Thruster Combustion Boost | 1 | Minor increase in thruster combustion efficiency | +5% Thruster combustion efficiency, +2% thruster output |
| <a id="moderate-thruster-combustion-boost"></a>Moderate Thruster Combustion Boost | 2 | Moderate increase in thruster combustion efficiency | +10% Thruster combustion efficiency, +5% thruster output |
| <a id="significant-thruster-combustion-boost"></a>Significant Thruster Combustion Boost | 3 | Significant increase in thruster combustion efficiency | +25% Thruster combustion efficiency, +10% thruster output |
| <a id="high-thruster-combustion-boost"></a>High Thruster Combustion Boost | 4 | High increase in thruster combustion efficiency | +50% Thruster combustion efficiency, +15% thruster output |
| <a id="extreme-thruster-combustion-boost"></a>Extreme Thruster Combustion Boost | 5 | Extreme increase in thruster combustion efficiency | +100% Thruster combustion efficiency, +25% thruster output |
| <a id="slight-thruster-combustion-reduction"></a>Slight Thruster Combustion Reduction | 1 | Minor decrease in thruster combustion efficiency | -5% Thruster combustion efficiency, -2% thruster output |
| <a id="moderate-thruster-combustion-reduction"></a>Moderate Thruster Combustion Reduction | 2 | Moderate decrease in thruster combustion efficiency | -10% Thruster combustion efficiency, -5% thruster output |
| <a id="significant-thruster-combustion-reduction"></a>Significant Thruster Combustion Reduction | 3 | Significant decrease in thruster combustion efficiency | -25% Thruster combustion efficiency, -10% thruster output |
| <a id="severe-thruster-combustion-reduction"></a>Severe Thruster Combustion Reduction | 4 | Severe decrease in thruster combustion efficiency | -50% Thruster combustion efficiency, -20% thruster output |
| <a id="extreme-thruster-combustion-reduction"></a>Extreme Thruster Combustion Reduction | 5 | Extreme decrease in thruster combustion efficiency | -75% Thruster combustion efficiency, -40% thruster output |
| <a id="thruster-combustion-failure"></a>Thruster Combustion Failure | 6 | Complete failure of thruster combustion | Thrusters cannot operate, fuel consumption stops, [Thruster Failure](Environment-Effects#thruster-failure) |

---

## 📚 Related Documentation

- **[Planet Features](Planet-Features)** — Features that trigger and apply these effects
- **[Environment Calculation](Environment-Calculation)** — Planet values and calculations that determine environmental conditions
- **[Planetary Engineering](Planetary-Engineering)** — How to modify planet values to control features and effects

---

> **Environment Effects** are the direct gameplay impacts of planet features. By understanding these effects, players can prepare appropriate protection systems and optimize their operations for different environmental conditions.

