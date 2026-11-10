# <img src="images/items/industrial_casing.png" width="32" alt=""> Tiers and Components

QNet has five tiers. Each tier has its own casing and its own components, and from tier II on a control part that its machines need.

- **Tier I, Industrial**: <img src="images/items/industrial_casing.png" width="20" alt=""> **Industrial Casing**; steel plates, rods and gears, copper wire and coils, the <img src="images/items/machine_frame.png" width="20" alt=""> **Machine Frame**.
- **Tier II, Reinforced**: <img src="images/items/reinforced_casing.png" width="20" alt=""> **Reinforced Casing**; the <img src="images/items/basic_circuit.png" width="20" alt=""> **Basic Circuit** as control part, silicon, polymer sheets, the Industrial Frame, raw quantum crystals.
- **Tier III, Precision**: <img src="images/items/precision_casing.png" width="20" alt=""> **Precision Casing**; the <img src="images/items/advanced_circuit.png" width="20" alt=""> **Advanced Circuit**, precision alloy, superconductor wire, the Precision Frame, the Laser Optic.
- **Tier IV, Resonant**: <img src="images/items/resonant_casing.png" width="20" alt=""> **Resonant Casing**; <img src="images/items/exotic_matter.png" width="20" alt=""> **Exotic Matter** as control part, charged quantum crystals.
- **Tier V, Quantum**: <img src="images/items/quantum_casing.png" width="20" alt=""> **Quantum Casing**; the <img src="images/items/quantum_processor.png" width="20" alt=""> **Quantum Processor**, the Quantum Frame, field emitters and field stabilizers.

## How tiers work

- A block never needs a component above its own tier.
- A machine runs only recipes up to its own tier. The recipe viewers (JEI, REI, EMI) show the tier of each recipe.
- Where a recipe would take plain metal, QNet uses the matching part instead: plates in place of iron ingots, wire in place of copper ingots.

## The way up

Start with the [first machines](Codex-Getting-Started-First-Machines). The Induction Furnace makes steel, and the Metal Former turns it into plates, rods and gears. From these you make the Machine Frame and the Industrial Casing, and with them the tier I machines and plants. The parts of each tier come from the machines of the tier before it.

| | | | | |
|---|---|---|---|---|
| <img src="images/items/steel_plate.png" width="32" alt=""> | <img src="images/items/steel_ingot.png" width="32" alt=""> | <img src="images/items/steel_plate.png" width="32" alt=""> |  |
| <img src="images/items/steel_ingot.png" width="32" alt=""> |  | <img src="images/items/steel_ingot.png" width="32" alt=""> | → <img src="images/items/industrial_casing.png" width="32" alt=""> Industrial Casing |
| <img src="images/items/steel_plate.png" width="32" alt=""> | <img src="images/items/steel_ingot.png" width="32" alt=""> | <img src="images/items/steel_plate.png" width="32" alt=""> |  |
