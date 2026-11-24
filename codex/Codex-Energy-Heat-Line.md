# Copper Heat Line

<p align="center"></p>

The **Copper Heat Line** carries process heat over a distance: from a heat source to plants that use heat, without building them face to face. How heat moves in general: see [Process Heat](Codex-Energy-Process-Heat).

## Laying it

- Line blocks that touch each other form one line, up to **256 blocks**. A longer line carries nothing; the measuring device says "too long".
- **Taking heat:** put an end of the line against a heat source: the outer face of a Heat Port, the front of an [Electric Heater](Codex-Energy-Heaters) or a [Geothermal Heat Exchanger](Codex-Energy-Geothermal-Exchanger). The line takes heat there like a Stirling Generator would.
- **Giving heat:** the line hands the heat to every consumer it touches: a plant's Heat Port, a Stirling Generator, a block of another mod that takes heat. Several consumers share the heat by what each of them can still take.
- Heat ports and plants work as before; the line only sits between them.

## Loss and limit

Every block on the way keeps most of the heat that passes it and loses a small share:

| Line | Loss per block | Arrives after 20 blocks | Arrives after 100 blocks |
|---|---|---|---|
| Bare | 1 % | 82 % | 37 % |
| With insulation mat | 0.1 % | 98 % | 90 % |
| With high-temperature mantle | 0.02 % | 99.6 % | 98 % |

A line carries at most **4,000 HU per tick** (ten Electric Heaters). When every block wears the high-temperature mantle it carries **16,000 HU per tick**, enough for a Tokamak or a Little Star.

## Heat and glow

A bare line glows by its load: stage 1 from 25 %, stage 2 from 50 %, stage 3 from 80 % of its limit, and gives light. From stage 2 it burns whatever touches it: 1 damage a second, 2 at stage 3. Fire resistance protects. Insulated lines stay cool to the touch and do not glow.

## Insulating

- Right-click a line with an **insulation mat** or a **high-temperature mantle** to insulate that block.
- Sneak and right-click to insulate the whole touching run, up to 64 blocks, as long as you have items.
- A mantle replaces a mat; the mat comes back.
- Shears take the insulation off again. Breaking a line gives back the line and its insulation.

## Measuring

Right-click a line with the [measuring device](Codex-Reference-Tools): flow and limit, heat in and out, length and insulated blocks, loss and glow stage.

| | | | | |
|---|---|---|---|---|
| <img src="images/items/copper_wire.png" width="32" alt=""> | <img src="images/items/copper_wire.png" width="32" alt=""> | <img src="images/items/copper_wire.png" width="32" alt=""> |  |
|  |  |  | →  Copper Heat Line |
| <img src="images/items/copper_wire.png" width="32" alt=""> | <img src="images/items/copper_wire.png" width="32" alt=""> | <img src="images/items/copper_wire.png" width="32" alt=""> |  |

| | | | | |
|---|---|---|---|---|
| <img src="images/items/plant_fiber.png" width="32" alt=""> | <img src="images/items/plant_fiber.png" width="32" alt=""> | <img src="images/items/plant_fiber.png" width="32" alt=""> |  |

*Recipe: see JEI, REI or EMI.*

*Recipe: see JEI, REI or EMI.*
