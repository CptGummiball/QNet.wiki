# <img src="images/items/uranium_fuel_rod.png" width="32" alt=""> Nuclear Fuel Cycle

<p align="center"><img src="images/items/uranium_fuel_rod.png" width="96" alt=""></p>

A [Fission Reactor](Codex-Energy-Fission-Reactor) burns Uranium Fuel Rods. This page follows the uranium from the ore to the rod, through the reactor and back: reprocessing recovers part of a spent rod, and what is left is nuclear waste.

## The chain at a glance

1. **Ore:** mine <img src="images/items/uranium_ore.png" width="20" alt=""> **Uranium Ore** (deep in the overworld, from Y -48 to Y 32) and get <img src="images/items/raw_uranium.png" width="20" alt=""> **Raw Uranium**.
2. **Dust:** the [Crusher](Codex-Processing-Crusher) turns one Raw Uranium into two <img src="images/items/uranium_dust.png" width="20" alt=""> **Uranium Dust**.
3. **Yellowcake:** the <img src="images/items/chemical_reactor.png" width="20" alt=""> **Chemical Reactor** turns one Uranium Dust and water into one <img src="images/items/yellowcake.png" width="20" alt=""> **Yellowcake**.
4. **Enrichment:** the [Centrifuge Cascade](Codex-Energy-Centrifuge-Cascade) turns 4 Yellowcake into one <img src="images/items/enriched_uranium.png" width="20" alt=""> **Enriched Uranium** and the rest into <img src="images/items/depleted_uranium.png" width="20" alt=""> **Depleted Uranium**.
5. **Pellets and rods:** the Fuel Fabricator presses Enriched Uranium into <img src="images/items/uranium_pellet.png" width="20" alt=""> **Uranium Fuel Pellets** and fills them into <img src="images/items/empty_fuel_rod.png" width="20" alt=""> **Empty Fuel Rods**.
6. **Reactor:** a <img src="images/items/uranium_fuel_rod.png" width="20" alt=""> **Uranium Fuel Rod** burns in a Fuel Assembly and comes out as a <img src="images/items/depleted_fuel_rod.png" width="20" alt=""> **Depleted Fuel Rod**.
7. **Reprocessing:** the <img src="images/items/chemical_plant_controller.png" width="20" alt=""> **Chemical Plant** splits a Depleted Fuel Rod into an Empty Fuel Rod, pellets and <img src="images/items/nuclear_waste.png" width="20" alt=""> **Nuclear Waste**.

## Ore to yellowcake

These two steps run in ordinary machines; their recipes show in the recipe viewer (JEI, REI or EMI) and on the pages of the machines. One ore gives two dusts and so two Yellowcake.

## Enrichment

The [Centrifuge Cascade](Codex-Energy-Centrifuge-Cascade) enriches in batches:

- 4 Yellowcake and 2,400 units of separative work give one Enriched Uranium and three Depleted Uranium.
- When there is no Yellowcake, the cascade re-enriches its tails: 6 Depleted Uranium and 4,800 units of separative work give one more Enriched Uranium.

> [!TIP]
> **Nothing is thrown away**
> Feed the Depleted Uranium back into the cascade. Over time four Yellowcake give one and a half Enriched Uranium instead of one.

## The Fuel Fabricator

<p align="center"><img src="images/items/fuel_fabricator.png" width="96" alt=""></p>

A single machine with two input slots, one output slot and an energy buffer. It takes energy on every side and knows two recipes:

| Inputs | Product | Time | Energy |
|---|---|---|---|
| 1 Enriched Uranium | 4 Uranium Fuel Pellets | 5 seconds | 40 E per tick |
| 4 Uranium Fuel Pellets + 1 Empty Fuel Rod | 1 Uranium Fuel Rod | 10 seconds | 40 E per tick |

- A run takes its inputs at the start and waits with the product while the output slot has no room for it.
- With too little energy for the next tick the run pauses and keeps its progress.
- Pipes can put inputs in from every side (only items of these two recipes) and take the product out of the output slot.
- The screen shows the energy bar and the progress in ticks.

| | | | | |
|---|---|---|---|---|
| <img src="images/items/steel_plate.png" width="32" alt=""> | <img src="images/items/servo_motor.png" width="32" alt=""> | <img src="images/items/steel_plate.png" width="32" alt=""> |  |
| Anvil | Crafter | Anvil | → <img src="images/items/fuel_fabricator.png" width="32" alt=""> Fuel Fabricator |
| <img src="images/items/steel_plate.png" width="32" alt=""> | <img src="images/items/basic_circuit.png" width="32" alt=""> | <img src="images/items/steel_plate.png" width="32" alt=""> |  |

Empty Fuel Rods are crafted from structural steel and glass:

| | | | | |
|---|---|---|---|---|
| <img src="images/items/steel_ingot.png" width="32" alt=""> |  |  |  |
| Glass |  |  | → <img src="images/items/empty_fuel_rod.png" width="32" alt=""> Empty Fuel Rod |
| <img src="images/items/steel_ingot.png" width="32" alt=""> |  |  |  |

> [!IMPORTANT]
> **Pellets come out, then go back in**
> Both recipes share the one output slot. The pellets of the first recipe land there and must go back into an input slot, next to the Empty Fuel Rods. While pellets fill the output, no fuel rod can be finished: take them out, or pipe them back in.

## In the reactor

- Every Uranium Fuel Rod gives 10,000,000 HU of heat, divided by `volt.fuelConsumptionMultiplier` (default 1.0, allowed 0.01–100.0).
- A rod leaves the core as a Depleted Fuel Rod when its share of the fuel is burned.
- A failed reactor destroys all loaded fuel: no Depleted Fuel Rods come back from a meltdown.

## Reprocessing

The <img src="images/items/chemical_plant_controller.png" width="20" alt=""> **Chemical Plant** reprocesses Depleted Fuel Rods with Nitric Acid:

| In | Out | E/t | Ticks |
|---|---|---|---|
| 2000 mB Nitrogen, 6000 mB Hydrogen | 4000 mB Ammonia | 8000 | 200 |
| 1000 mB Plant Oil | 200 mB Ethanol, 600 mB Ethylene | 6000 | 200 |
| Depleted Fuel Rod, 500 mB Nitric Acid | Empty Fuel Rod, 2 × Uranium Fuel Pellet, Nuclear Waste | 6000 | 400 |

Every Depleted Fuel Rod gives back its Empty Fuel Rod, two pellets (half a new rod) and one Nuclear Waste.

## Nuclear waste

Nuclear Waste has no further use; store it safely.

- **Carried waste radiates.** Every piece in a player's inventory deals 0.05 damage per second, added up over all pieces (at most 8). Below 0.25 per second nothing happens, so a few pieces are harmless.
- The [radiation suit](Codex-Energy-Radiation) protects: every worn piece takes a quarter of it.
- Mobs that hold waste in their hands are hurt the same way (looked at within 16 blocks of a player).
- **Waste in a chest, barrel or any other container does nothing.**
- A held <img src="images/items/geiger_counter.png" width="20" alt=""> **Geiger Counter** shows the waste you carry.

> [!WARNING]
> **Do not stockpile it in your inventory**
> Twenty pieces already deal one damage (half a heart) per second at the default `radiation.strengthScale` (default 1.0, allowed 0.0–4.0). Put waste into a container as soon as it comes out of the Chemical Plant, best by pipe.

## Fuel per rod

| Step | In | Out |
|---|---|---|
| Crusher | 1 Raw Uranium | 2 Uranium Dust |
| Chemical Reactor | 1 Uranium Dust | 1 Yellowcake |
| Centrifuge Cascade | 4 Yellowcake | 1 Enriched Uranium + 3 Depleted Uranium |
| Centrifuge Cascade (tails) | 6 Depleted Uranium | 1 Enriched Uranium |
| Fuel Fabricator | 1 Enriched Uranium | 4 pellets |
| Fuel Fabricator | 4 pellets + 1 Empty Fuel Rod | 1 Uranium Fuel Rod |
| Chemical Plant | 1 Depleted Fuel Rod | 1 Empty Fuel Rod + 2 pellets + 1 Nuclear Waste |

So one Enriched Uranium makes one fresh rod, and every spent rod brings half a rod back.
