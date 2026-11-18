# <img src="images/items/gas_derrick_controller.png" width="32" alt=""> Natural Gas and the Gas Derrick

<p align="center"><img src="images/items/gas_derrick_controller.png" width="96" alt=""></p>

![The Gas Flare window: (5) energy and tank bars, (6) value, status and redstone lines, (7) buttons (redstone mode, telemetry, codex).](images/shots/gas_flare-en_us.png)

*The Gas Flare window: (5) energy and tank bars, (6) value, status and redstone lines, (7) buttons (redstone mode, telemetry, codex).*

Natural gas is a fuel gas you do not make but extract: from gas fields deep below the world, with a Gas Derrick. You find the fields with the <img src="images/items/gas_prospector.png" width="20" alt=""> **Gas Prospector**. Natural gas carries twice the heat of syngas and needs nothing but a little energy to get out of the ground. The derrick is a tier I plant.

## Gas fields

The world is divided into regions of 128 × 128 blocks, counted from block 0 (one region runs from x 0 to 127, the next from 128, the one to the west from −128 to −1, the same along z). A region holds at most one field, over its full height.

| Field | Share of the regions | Content | Highest rate |
|---|---|---|---|
| none | the rest | – | – |
| Small field | `terrain.naturalGasSmallFieldChance` (default 0.32, allowed 0.0–1.0) | 5,000,000 to 15,000,000 mB | 120 mB/t |
| Large field | `terrain.naturalGasLargeFieldChance` (default 0.08, allowed 0.0–1.0) | 50,000,000 to 150,000,000 mB | 480 mB/t |

- **Nothing is generated in the world.** Whether a region has a field, its kind and size follow from the world seed, the dimension and the region's position alone. No blocks are placed and nothing is searched, so the fields work with every world generator, and the same seed always gives the same fields.
- **Dimensions:** only the dimensions in `terrain.naturalGasDimensions` (default minecraft:overworld, allowed comma-separated ids) have natural gas.
- **Content and rate** scale with `terrain.naturalGasFieldSizeMultiplier` (default 1.0, allowed 0.01–100.0) and `terrain.naturalGasFieldRateMultiplier` (default 1.0, allowed 0.01–100.0).

### Pressure and depletion A field gives the most at the start. Its rate falls in a straight line with what is left, down to a quarter (0.25) of the highest rate when it is nearly empty: rate = highest rate × (0.25 + 0.75 × share left).

A field never runs completely dry. Once its content is used up, the rate keeps falling slowly: a quarter of the highest rate times content / extracted, at least 1 mB/t. A field that has given twice its content still gives an eighth of its highest rate.

- **What was taken stays taken.** The extracted amount of each region is stored with the world (per dimension), not in the derrick. Breaking or rebuilding a derrick changes nothing.
- **One field, one rate.** Every derrick in the same region takes from the same field rate. Two derricks on one field share it; they do not double it.

## The Gas Prospector

<p align="center"><img src="images/items/gas_prospector.png" width="96" alt=""></p>

A hand tool that needs no energy and never wears out. Right-click any block with it; it reports the field of the region that block lies in, as chat messages:

| Message | Meaning |
|---|---|
| Small field here: … % left (…), … now | Kind of the field, the share and amount left, and the field's rate right now (shared by all derricks of the region). |
| No natural gas in this region | This region has no field. |
| Nearest other field: north-east | The direction of the nearest field among the eight neighbouring regions. |
| No field in the neighbouring regions either | Neither this region nor its neighbours have gas. |
| Region from …, … to …, … | The x and z coordinates of the region's corners: build the derrick inside them. |
| There is no natural gas in this dimension | The dimension is not in the server's list. |

Finding a field for the first time earns an advancement.

| | | | | |
|---|---|---|---|---|
|  | Compass |  |  |
| Iron Ingot | Redstone Dust | Iron Ingot | → <img src="images/items/gas_prospector.png" width="32" alt=""> Gas Prospector |
|  | Iron Ingot |  |  |

## How the derrick works

1. It extracts natural gas from the field of the region its controller stands in.
2. Its own rate grows with the height of its mast: 60 mB/t at the lowest height of 6 blocks, 40 mB/t more for every further block, up to 12 blocks.
3. What it really gets is limited by the field's rate, which all derricks of the region share, by room in its gas tank and by its energy.
4. Extraction costs energy: 1 E for every 2 mB.

| Mast height | Derrick capacity (mB/t) | Energy (E/t at full rate) |
|---|---|---|
| 6 | 60 | 30 |
| 8 (example) | 140 | 70 |
| 10 | 220 | 110 |
| 12 | 300 | 150 |

A small field (at most 120 mB/t) is used fully by a derrick of height 8; a large field (480 mB/t at the start) needs two tall derricks in the same region.

## Building

<p align="center"><img src="images/guides/gas_derrick/build.gif" alt="Shown size: 3 wide, 8 high, 3 deep (adjustable: Height 6–12)."></p>

Shown size: 3 wide, 8 high, 3 deep (adjustable: Height 6–12).

*One example of many: within the rules on this page, size and arrangement are up to you; the Build Projector shows the plan in every allowed size.*

| | Key | Block | Count |
|---|---|---|---|
| <img src="images/items/derrick_frame.png" width="24" alt=""> | A | Derrick Frame | 63 |
| <img src="images/items/drill_pipe.png" width="24" alt=""> | E | Drill Pipe | 5 |
| <img src="images/items/energy_input_hatch_t1.png" width="24" alt=""> | D | Energy Input Hatch (Tier 1) | 1 |
| <img src="images/items/gas_output_port.png" width="24" alt=""> | B | Gas Output Port | 1 |
| <img src="images/items/wellhead.png" width="24" alt=""> | C | Wellhead | 1 |
| <img src="images/items/gas_derrick_controller.png" width="24" alt=""> | 0 | Gas Derrick Controller | 1 |

### Step by step

Each picture adds one layer, from the bottom up; the newest layer is bright. The controller wall faces you on the left.

#### Step 1: Layer 1

<img src="images/guides/gas_derrick/step_01.png" alt=""> <img src="images/guides/gas_derrick/grid_01.png" alt="Top-down map of the layer: the yellow bar marks the controller wall.">

Parts in this step: Derrick Frame (A) ×9

#### Step 2: Layer 2

<img src="images/guides/gas_derrick/step_02.png" alt=""> <img src="images/guides/gas_derrick/grid_02.png" alt="Top-down map of the layer: the yellow bar marks the controller wall.">

Parts in this step: Derrick Frame (A) ×5, Energy Input Hatch (Tier 1) (D) ×1, Gas Derrick Controller (0) ×1, Gas Output Port (B) ×1, Wellhead (C) ×1

#### Step 3: Layers 3–7 (identical)

<img src="images/guides/gas_derrick/step_03.png" alt=""> <img src="images/guides/gas_derrick/grid_03.png" alt="Top-down map of the layer: the yellow bar marks the controller wall.">

Place this layer 5 times on top of each other.

Parts in this step: Derrick Frame (A) ×8, Drill Pipe (E) ×1

#### Step 4: Layer 8

<img src="images/guides/gas_derrick/step_04.png" alt=""> <img src="images/guides/gas_derrick/grid_04.png" alt="Top-down map of the layer: the yellow bar marks the controller wall.">

Parts in this step: Derrick Frame (A) ×9

## Rules

- **Size:** 3 wide and 3 deep, 6 to 12 high.
- **Shell:** <img src="images/items/derrick_frame.png" width="20" alt=""> **Derrick Frame** on all edges and walls; <img src="images/items/inspection_hatch.png" width="20" alt=""> **Inspection Hatches** may replace wall blocks.
- **Mast:** the middle column of the inside: a <img src="images/items/wellhead.png" width="20" alt=""> **Wellhead** on the lowest layer, <img src="images/items/drill_pipe.png" width="20" alt=""> **Drill Pipe** above it up to the roof.
- **Controller:** in the middle of a side face, front facing out, with the mast directly behind it. The example has it in the lowest layer of the inside, beside the wellhead.
- **Ports:** <img src="images/items/gas_output_port.png" width="20" alt=""> **Gas Output Port** (natural gas out) and an Energy Input Hatch of any tier (energy in), in the middle column of a side face or in the middle of the roof. A tier 1 hatch with 1,000 E/t is more than enough.

## The screen

- **Status:** "Extracting", "Idle", "No natural gas in this region", "No energy", "Output full" or the structure error.
- **Gas field:** "Small field", "Large field" or "No field in this region".
- **Field content:** the gas left in the field; **Field pressure:** the share left.
- **Field rate:** what the field gives now (shared by the region's derricks); **Derrick capacity:** the derrick's own highest rate.
- **Extraction:** what it took in the last tick.
- Bars for **Natural gas** and **Energy**.

## Automation

- Energy comes in through the Energy Input Hatch, natural gas must be pulled from the Gas Output Port.
- With a full gas tank the derrick waits ("Output full") and uses no energy.

## Error messages

| Message | What to do |
|---|---|
| The controller must sit in a wall, front facing out | Put the controller into the middle of a side face, front outwards. |
| Structure too small (…) / Structure too large or not closed near … | Build 3 × 3 and 6 to 12 high, closed all round. |
| Wrong block at … (expected: Derrick Frame) | Only Derrick Frame on the edges. |
| Wrong block at … (expected: Wellhead) / (expected: Drill Pipe) | The wellhead goes on the lowest layer of the mast, drill pipe everywhere above it. |
| Missing parts: Wellhead ×1 | Place the wellhead. |
| Port not allowed here: … | Only the Gas Output Port and Energy Input Hatches work. |

## Building the parts

| | | | | |
|---|---|---|---|---|
|  | Redstone Dust |  |  |
| <img src="images/items/derrick_frame.png" width="32" alt=""> | Redstone Comparator | <img src="images/items/derrick_frame.png" width="32" alt=""> | → <img src="images/items/gas_derrick_controller.png" width="32" alt=""> Gas Derrick Controller |
|  | <img src="images/items/derrick_frame.png" width="32" alt=""> |  |  |

| | | | | |
|---|---|---|---|---|
| <img src="images/items/steel_plate.png" width="32" alt=""> | Lever | <img src="images/items/steel_plate.png" width="32" alt=""> |  |
| <img src="images/items/steel_gear.png" width="32" alt=""> | <img src="images/items/gas_tank.png" width="32" alt=""> | <img src="images/items/steel_gear.png" width="32" alt=""> | → <img src="images/items/wellhead.png" width="32" alt=""> Wellhead |
| <img src="images/items/steel_plate.png" width="32" alt=""> | <img src="images/items/steel_gear.png" width="32" alt=""> | <img src="images/items/steel_plate.png" width="32" alt=""> |  |

| | | | | |
|---|---|---|---|---|
| <img src="images/items/steel_plate.png" width="32" alt=""> |  |  |  |
| <img src="images/items/steel_plate.png" width="32" alt=""> |  |  | → <img src="images/items/drill_pipe.png" width="32" alt=""> Drill Pipe |
| <img src="images/items/steel_plate.png" width="32" alt=""> |  |  |  |

| | | | | |
|---|---|---|---|---|
| <img src="images/items/steel_plate.png" width="32" alt=""> |  | <img src="images/items/steel_plate.png" width="32" alt=""> |  |
|  | Iron Bars |  | → <img src="images/items/derrick_frame.png" width="32" alt=""> Derrick Frame |
| <img src="images/items/steel_plate.png" width="32" alt=""> |  | <img src="images/items/steel_plate.png" width="32" alt=""> |  |

The derrick keeps its gas and energy in the controller; breaking the controller loses them. The field's content is not affected.

## In the world

While the derrick extracts, the drill pipe blocks are hidden and a turning drill string is drawn in their place, faster at a higher rate. A flare burns on top while gas flows. The first gas earns an advancement.

## The Gas Flare

<p align="center"><img src="images/items/gas_flare.png" width="96" alt=""></p>

The Gas Flare burns surplus fuel gas without using its energy, so a derrick or gasifier never backs up when the consumers take less. It takes every gas that burns: natural gas, syngas, hydrogen, also compressed; oxygen, helium, deuterium and tritium are refused.

- **Rate:** up to 500 mB/t. Its small buffer holds 2,000 mB.
- **Pipes:** gas goes in on every side.
- **Redstone:** the **>** button switches between "Always", "With a redstone signal" and "Without a redstone signal". While it may not burn, the buffer fills and then the flare takes nothing more, so the gas backs up instead of being lost.
- **Screen:** status ("Burning", "Waiting for gas", "Held by redstone"), redstone mode, the gas in the buffer, **Burning** (the rate of the last tick), **Burnt in total**, and a bar of the contents.
- When you break it, it keeps its gas, its mode and its total.
- While it burns, a flame dances on its tip, smoke rises above it and the tip glows.

| | | | | |
|---|---|---|---|---|
|  | Flint and Steel |  |  |
|  | <img src="images/items/drill_pipe.png" width="32" alt=""> |  | → <img src="images/items/gas_flare.png" width="32" alt=""> Gas Flare |
| <img src="images/items/iron_plate.png" width="32" alt=""> | <img src="images/items/gas_tank.png" width="32" alt=""> | <img src="images/items/iron_plate.png" width="32" alt=""> |  |

> [!TIP]
> **Flare only when needed**
> Set the flare to "With a redstone signal" and put a lever or your own redstone logic next to it. Without the signal it holds its small buffer and lets the gas back up to your consumers; with the signal it burns whatever comes.

> [!NOTE]
> **What to do with natural gas**
> Natural gas gives 2 HU per mB in an [Industrial Boiler](Codex-Energy-Industrial-Boiler), but 8 in a [Gas Turbine](Codex-Energy-Gas-Turbine) or a [Gas Engine](Codex-Energy-Gas-Engine). With a Gas Compressor it becomes compressed natural gas, which gives a quarter more heat in a Gas Turbine.
