# <img src="images/items/heat_port.png" width="32" alt=""> Process Heat

<p align="center"><img src="images/items/heat_port.png" width="96" alt=""></p>

Many QNet plants make heat as a by-product, and many others can use heat instead of energy. **Process heat** moves between them through **Heat Ports**, measured in **heat units (HU)**. This page explains how heat flows, who gives and who takes it, and how to set the order when a plant can send its heat two ways.

## Heat units

- One HU is about one E on the steam path: a boiler turns 1 HU into 1 mB of steam, a steam turbine turns 1 mB of steam into 1 E.
- Hot Coolant carries 10 HU per mB. A [Heat Exchanger](Codex-Energy-Heaters) turns it into steam.
- Heat cannot be stored in a tank or sent through fluid pipes. It moves from block to block, every tick, or over a distance through a [Copper Heat Line](Codex-Energy-Heat-Line), which loses a little on the way.

## How heat moves

1. A **heat source** offers the heat it has this tick.
2. Its Heat Port hands it to the block right in front of the port's outer face: the Heat Port of another plant, a Stirling Generator, or a block of another mod that takes heat.
3. The receiving plant takes what it can use; the rest stays with the source (or, for some sources, is lost or turned back).

A <img src="images/items/heat_port.png" width="20" alt=""> **Heat Port** works only on its outer face; how to build it into a plant is explained in [Building plants](Codex-Getting-Started-Building-Plants). Two plants exchange heat when a Heat Port of one touches a Heat Port of the other, face to face.

*Recipe: see JEI, REI or EMI.*

## Heat sources

| Source | Where the heat comes from |
|---|---|
| [Electric Heater](Codex-Energy-Heaters) | Turns energy into heat for the port in front of it. |
| [Geothermal Heat Exchanger](Codex-Energy-Geothermal-Exchanger) | Earth heat. |
| [Solar thermal field](Codex-Energy-Solar-Thermal) | Sunlight on the heliostats, through the receiver's Heat Ports. |
| [Gas Turbine](Codex-Energy-Gas-Turbine) | Part of the exhaust heat. |
| [Gas Engine](Codex-Energy-Gas-Engine) | Exhaust and cooling heat. |
| [Tokamak](Codex-Energy-Tokamak) | The heat buffer (blanket and divertors). |
| [Little Star](Codex-Energy-Little-Star) | The heat of the glass shell above 100 °C. |
| [Molten-Salt Store](Codex-Energy-Molten-Salt-Store) | Stored heat, up to its output limit. |
| [SMES](Codex-Energy-Smes) | The dump heat of a protected quench. |

## Heat consumers

| Consumer | What it does with the heat |
|---|---|
| [Industrial Boiler](Codex-Energy-Industrial-Boiler) | Boils water with it, up to 40 HU per tick for every heat exchanger tube. |
| [Stirling Generator](Codex-Energy-Stirling-Generator) | Takes heat directly from a port or heater next to it. |
| [Foundry](Codex-Processing-Foundry) | Uses heat instead of energy: 1 HU replaces 1 E. |
| <img src="images/items/tunnel_furnace_controller.png" width="20" alt=""> **Tunnel Furnace** | Runs on heat only: 3,000 HU per item. |
| <img src="images/items/chemical_plant_controller.png" width="20" alt=""> **Chemical Plant** | Covers part of its energy with heat. |
| [Molten-Salt Store](Codex-Energy-Molten-Salt-Store) | Stores it. |

Consumers never hoard heat: each takes only as much as it can use in the next ticks.

## Heat order

The Tokamak and the Little Star can send their heat two ways: through the Heat Ports or into their coolant (Hot Coolant or steam). Their windows have the switch **Heat first to**:

- **Ports** (default): the coolant only gets what the Heat Ports cannot take this tick. Use this when a boiler or a store next to the plant should get as much as possible.
- **Cooling**: the coolant takes the heat first; the Heat Ports get what is left.

The line **Heat last tick** shows both shares: "To the HEAT ports: …" and "To the coolant: …".

> [!TIP]
> **Heat for the night**
> Put a [Molten-Salt Store](Codex-Energy-Molten-Salt-Store) between a solar thermal field and a boiler: by day the receiver charges the salt, at night the salt keeps the boiler running.

## Other mods

Blocks of other mods that take heat through QNet's heat interface receive heat from QNet's sources, and QNet's Heat Ports accept heat from their sources. The rules are the same: face to face, every tick.

> [!NOTE]
> **Heat is not energy**
> Heat Ports never take or give energy, and energy ports never take heat. A plant that uses heat still needs its energy ports for everything else.
