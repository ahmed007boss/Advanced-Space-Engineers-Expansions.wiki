
The **Cost Index** is a key metric in ASEE² used to balance crafting, refining, and industrial progression.  
It represents the **relative economic weight** of ores and components, taking into account resource availability, processing complexity, and machine requirements.

---

## 🔹 Purpose

The Cost Index helps the mod to :

- Compare the value of different ores and components.
- Balance early-game vs late-game materials.
- Design recipes, crafting paths, and industrial scaling.
- Ensure that rare or hard-to-obtain materials remain appropriately impactful.

---

## 🔹 Calculation Overview

The **Cost Index** is composed of two separate parts:

1. **Input Cost** – value of the raw materials or components used to craft an item.  
2. **Processing Cost** – cost added by the machines and methods required to transform inputs into the final component.

**Total Cost Index** = Average(Input Cost of all recipes) + Average(Processing Cost of all processing paths)

---

### 1️⃣ Input Cost

#### **For Ores**
- Determined by:
  - **Availability:** Common ores (like Iron) have low cost (1), while exotic ores on specific planets have high cost.
  - **Extraction difficulty:** Surface mining is cheaper than deep asteroid mining.
  - **Environmental conditions:** Extreme planets or hazards increase effective cost.

#### **For Components**
- Calculated by summing the **Cost Index of all input materials**.
- If multiple recipes exist, calculate the cost of each recipe and take the **average**.
  
**Example: Steel Ingot**
- Recipe 1: 3 Iron (1 each) + 2 Coal (1.2 each) → Total = 5.4  
- Recipe 2: 5 Iron (1 each) + 1 Refined Coal (2) → Total = 7  
- **Mean Input Cost** = (5.4 + 7)/2 = 6.2

---

### 2️⃣ Processing Cost
- Determined by the **machine(s) used**:
  - **Machine Tier:** Higher-tier machines cost more to operate.  
  - **Processing Time:** Longer processing adds cost.  
  - **Power Consumption:** High-power machines increase cost.
- **Processing cost impact is smaller** than input cost, ensuring that component value mostly reflects material difficulty.

**Example: Steel Ingot**
- Smelter + Advanced Refinery → Processing cost = 1.8  
- Total Cost Index = 6.2 (input) + 1.8 (processing) = 8

---

## 🔹 Key Principles

- **Separate Ore & Component Calculation:**  
  - Ore cost reflects rarity and extraction.  
  - Component cost reflects input materials plus processing.

- **Multi-Recipe Averaging:**  
  - If an item can be crafted in multiple ways, the average of all paths is used.

- **Processing Cost Secondary:**  
  - Main driver of Cost Index is input materials.  
  - Machines influence the cost slightly to reflect complexity and resource consumption.

- **Byproducts:**  
  - Low-tier outputs like Slag or leftover materials have minimal cost (e.g., 5), serving as filler or minor crafting resources.

---

This system ensures that ASEE² maintains **balanced industrial progression**, giving meaning to resource collection, refining, and crafting at every stage of the game.