# Biogas Fermenter

<p align="center"></p>

The Biogas Fermenter lets plant waste, biomass, rotten flesh and bio slurry ferment in a closed tank. Out come **methane**, a fuel gas for the Gas Turbine, Gas Engine, Boiler and Gas Flare, and **bio fertilizer**.

## Building it

The fermenter is a cube from 3 × 3 × 3 to 7 × 7 × 7 of fermenter walls, hollow inside.

- **Walls:** fermenter wall. The gas dome membrane fits on any face, usually the roof. Sight glass goes in the walls.
- **Ports:** item input (plants and biomass), fluid input (bio slurry), gas output (methane), item output (fertilizer), up to two energy hatches, up to two heat ports (optional).
- The Build Projector shows the plan in every size.

## What it does

Every interior block holds two batches. A batch ferments for 1,200 ticks, warm for only 800. Then its methane goes to the gas tank. Every 10,000 mB of methane leave one bio fertilizer. With the gas tank or the output full the batches wait; nothing is lost.

| Input | Methane (mB) |
|---|---|
| 1 biomass | 2,500 |
| 1,000 mB bio slurry | 3,000 |
| 1 plant fibre | 800 |
| 1 rotten flesh | 600 |
| 1 crop | 400 |
| 1 sapling, 1 kelp | 300 |
| 1 leaves | 100 |

Methane holds 8 HU per mB, like natural gas, and burns wherever natural gas burns. The Gas Compressor compresses it too.

## Energy and heat

While something ferments the fermenter needs 20 E/t plus 1 E/t per interior block. A heat port bringing 2 HU/t per interior block makes it work half as fast again; one Electric Heater is enough for any size.

| Size | Interior blocks | Batches | Methane from biomass (mB/t) | Power (E/t) |
|---|---|---|---|---|
| 3 × 3 × 3 | 1 | 2 | 4 | 21 |
| 5 × 4 × 5 | 18 | 36 | 75 | 38 |
| 7 × 7 × 7 | 125 | 250 | 520 | 145 |

| | | | | |
|---|---|---|---|---|
|  | Redstone Dust |  |  |
| Fermenter Wall | Redstone Comparator | Fermenter Wall | →  Biogas Fermenter Controller |
|  | Fermenter Wall |  |  |

| | | | | |
|---|---|---|---|---|
| <img src="images/items/steel_plate.png" width="32" alt=""> | <img src="images/items/iron_plate.png" width="32" alt=""> | <img src="images/items/steel_plate.png" width="32" alt=""> |  |
| <img src="images/items/iron_plate.png" width="32" alt=""> | Green Dye | <img src="images/items/iron_plate.png" width="32" alt=""> | →  Fermenter Wall |
| <img src="images/items/steel_plate.png" width="32" alt=""> | <img src="images/items/iron_plate.png" width="32" alt=""> | <img src="images/items/steel_plate.png" width="32" alt=""> |  |

| | | | | |
|---|---|---|---|---|
| <img src="images/items/polymer_sheet.png" width="32" alt=""> | <img src="images/items/polymer_sheet.png" width="32" alt=""> | <img src="images/items/polymer_sheet.png" width="32" alt=""> |  |
| <img src="images/items/polymer_sheet.png" width="32" alt=""> | Green Dye | <img src="images/items/polymer_sheet.png" width="32" alt=""> | →  Gas Dome Membrane |
| <img src="images/items/polymer_sheet.png" width="32" alt=""> | <img src="images/items/polymer_sheet.png" width="32" alt=""> | <img src="images/items/polymer_sheet.png" width="32" alt=""> |  |
