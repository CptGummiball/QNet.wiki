# <img src="images/items/hawking_controller.png" width="32" alt=""> Hawking Reactor

<p align="center"><img src="images/items/hawking_controller.png" width="96" alt=""></p>

The Hawking Reactor takes its power straight from the evaporation of a tiny singularity: the lighter it is, the faster it evaporates and the more power it gives. To keep it alive, exactly the evaporated mass must be fed back as matter. That balance is unstable, so the reactor always needs Gravimetry, which runs the control. It starts from a <img src="images/items/singularity_capsule.png" width="20" alt=""> **Singularity Capsule** split off a [Micro Black Hole Plant](Codex-Energy-Singularity-Plant).

## How it works

1. Put a Singularity Capsule into the item input: the reactor starts and charges its start energy.
2. The singularity evaporates; the Radiation Collectors turn 0.9 of its mass energy into electricity.
3. The control feeds <img src="images/items/compressed_matter.png" width="20" alt=""> **Compressed Matter** through the Matter Injectors: the evaporation plus a correction towards the mass that gives your power setpoint.
4. **Stop** feeds the singularity up to a safe mass and dissolves it through the collectors.

## Building

<p align="center"><img src="images/guides/hawking_reactor/build.gif" alt="Shown size: 7 wide, 7 high, 7 deep (adjustable: Edge 7–15)."></p>

Shown size: 7 wide, 7 high, 7 deep (adjustable: Edge 7–15).

*One example of many: within the rules on this page, size and arrangement are up to you; the Build Projector shows the plan in every allowed size.*

| | Key | Block | Count |
|---|---|---|---|
| <img src="images/items/singularity_casing.png" width="24" alt=""> | C | Singularity Casing | 118 |
| <img src="images/items/radiation_collector.png" width="24" alt=""> | D | Radiation Collector | 74 |
| <img src="images/items/singularity_frame.png" width="24" alt=""> | A | Singularity Frame | 68 |
| <img src="images/items/coolant_channel.png" width="24" alt=""> | E | Coolant Channel | 24 |
| <img src="images/items/shielded_sight_glass.png" width="24" alt=""> | B | Shielded Sight Glass | 24 |
| <img src="images/items/energy_input_hatch_t3.png" width="24" alt=""> | H | Energy Input Hatch (Tier 3) | 1 |
| <img src="images/items/energy_output_port.png" width="24" alt=""> | F | Energy Output Port | 1 |
| <img src="images/items/fluid_input_port.png" width="24" alt=""> | G | Fluid Input Port | 1 |
| <img src="images/items/fluid_output_port.png" width="24" alt=""> | L | Fluid Output Port | 1 |
| <img src="images/items/gravimetry.png" width="24" alt=""> | J | Gravimetry | 1 |
| <img src="images/items/item_input_port.png" width="24" alt=""> | K | Item Input Port | 1 |
| <img src="images/items/matter_injector.png" width="24" alt=""> | I | Matter Injector | 1 |
| <img src="images/items/hawking_controller.png" width="24" alt=""> | 0 | Hawking Reactor Controller | 1 |

### Step by step

Each picture adds one layer, from the bottom up; the newest layer is bright. The controller wall faces you on the left.

#### Step 1: Layer 1

<img src="images/guides/hawking_reactor/step_01.png" alt=""> <img src="images/guides/hawking_reactor/grid_01.png" alt="Top-down map of the layer: the yellow bar marks the controller wall.">

Parts in this step: Singularity Casing (C) ×25, Singularity Frame (A) ×24

#### Step 2: Layer 2

<img src="images/guides/hawking_reactor/step_02.png" alt=""> <img src="images/guides/hawking_reactor/grid_02.png" alt="Top-down map of the layer: the yellow bar marks the controller wall.">

Parts in this step: Radiation Collector (D) ×19, Singularity Casing (C) ×15, Coolant Channel (E) ×6, Shielded Sight Glass (B) ×4, Singularity Frame (A) ×4, Hawking Reactor Controller (0) ×1

#### Step 3: Layer 3

<img src="images/guides/hawking_reactor/step_03.png" alt=""> <img src="images/guides/hawking_reactor/grid_03.png" alt="Top-down map of the layer: the yellow bar marks the controller wall.">

Parts in this step: Radiation Collector (D) ×12, Singularity Casing (C) ×11, Shielded Sight Glass (B) ×5, Coolant Channel (E) ×4, Singularity Frame (A) ×4, Energy Output Port (F) ×1, Fluid Input Port (G) ×1, Fluid Output Port (L) ×1, Item Input Port (K) ×1

#### Step 4: Layer 4

<img src="images/guides/hawking_reactor/step_04.png" alt=""> <img src="images/guides/hawking_reactor/grid_04.png" alt="Top-down map of the layer: the yellow bar marks the controller wall.">

Parts in this step: Singularity Casing (C) ×13, Radiation Collector (D) ×12, Shielded Sight Glass (B) ×5, Coolant Channel (E) ×4, Singularity Frame (A) ×4, Gravimetry (J) ×1, Matter Injector (I) ×1

#### Step 5: Layer 5

<img src="images/guides/hawking_reactor/step_05.png" alt=""> <img src="images/guides/hawking_reactor/grid_05.png" alt="Top-down map of the layer: the yellow bar marks the controller wall.">

Parts in this step: Singularity Casing (C) ×14, Radiation Collector (D) ×12, Shielded Sight Glass (B) ×5, Coolant Channel (E) ×4, Singularity Frame (A) ×4, Energy Input Hatch (Tier 3) (H) ×1

#### Step 6: Layer 6

<img src="images/guides/hawking_reactor/step_06.png" alt=""> <img src="images/guides/hawking_reactor/grid_06.png" alt="Top-down map of the layer: the yellow bar marks the controller wall.">

Parts in this step: Radiation Collector (D) ×19, Singularity Casing (C) ×15, Coolant Channel (E) ×6, Shielded Sight Glass (B) ×5, Singularity Frame (A) ×4

#### Step 7: Layer 7

<img src="images/guides/hawking_reactor/step_07.png" alt=""> <img src="images/guides/hawking_reactor/grid_07.png" alt="Top-down map of the layer: the yellow bar marks the controller wall.">

Parts in this step: Singularity Casing (C) ×25, Singularity Frame (A) ×24

## Rules

- **Shape:** a cube with odd edge length, at least 7, at most `perf.maxStructureSize` (default 16, allowed 5–32).
- **Edges and corners:** only <img src="images/items/singularity_frame.png" width="20" alt=""> **Singularity Frame**.
- **Faces:** <img src="images/items/singularity_casing.png" width="20" alt=""> **Singularity Casing**, <img src="images/items/shielded_sight_glass.png" width="20" alt=""> **Shielded Sight Glass**, <img src="images/items/inspection_hatch.png" width="20" alt=""> **Inspection Hatches**, <img src="images/items/matter_injector.png" width="20" alt=""> **Matter Injectors**, <img src="images/items/gravimetry.png" width="20" alt=""> **Gravimetry**, the ports and the controller.
- **Inside:** the centre and the blocks one step from it stay air (the vacuum). Every other interior block is a <img src="images/items/radiation_collector.png" width="20" alt=""> **Radiation Collector** or a <img src="images/items/coolant_channel.png" width="20" alt=""> **Coolant Channel**; no air.
- **Needed:** at least one Radiation Collector, one Matter Injector and one Gravimetry.
- **Ports** (each works only on its outer face):
- <img src="images/items/energy_input_hatch_t1.png" width="20" alt=""> **Energy Input Hatch**: start and containment energy in.
- <img src="images/items/energy_output_port.png" width="20" alt=""> **Energy Output Port**: the reactor's energy out.
- <img src="images/items/item_input_port.png" width="20" alt=""> **Item Input Port**: Compressed Matter and Singularity Capsules in.
- <img src="images/items/fluid_input_port.png" width="20" alt=""> **Fluid Input Port**: water in; <img src="images/items/fluid_output_port.png" width="20" alt=""> **Fluid Output Port**: Hot Coolant out.

## Operation in depth

- **Start:** a capsule brings 3 ME. The reactor then draws 100,000,000 E from its input buffer (1,000,000,000 E) and runs.
- **Evaporation** per tick = 0.4 ÷ mass².
- **Power** = evaporation × `volt.energyPerMassUnit` (default 10000000, allowed 1000–1000000000000) × 0.9, up to half less with hot collectors, times `volt.generatorOutputMultiplier` (default 1.0, allowed 0.01–100.0). It goes into the output buffer (200,000,000 E).
- **Containment:** 50,000 E every tick, from the input buffer first, the rest from the output buffer.
- **Feed:** every Matter Injector feeds up to 0.05 ME per tick. The plant stores up to 1,000 ME of matter; each Compressed Matter is one ME. `volt.fuelConsumptionMultiplier` (default 1.0, allowed 0.01–100.0) changes how much matter the same feed takes.
- **Setpoint:** the power you want, at most the safe power. The control aims for the mass that gives it (at least 2 × 0.3 ME). The buttons change it by 250,000 E per tick.
- **Safe power** (shown in the window): what the injectors can hold, injectors × 0.05 × energy per mass unit × 0.9, with 10 % kept as reserve.
- **Collector heat:** 0.05 of the collected energy heats the collectors. Coolant Channels carry it away as Hot Coolant (10 HU per mB), each up to 400 mB of water per tick. Every channel stands for 40,000 HU of heat limit; at the limit the reactor shuts down by itself ("collectors overheated").
- **Stability** shows how much feed reserve is left beyond the evaporation; it halves without containment energy or without stored matter and falls with hot collectors.

> [!NOTE]
> **The setpoint stops at the safe power**
> A setpoint above the safe power would let the singularity shrink to a mass whose evaporation the injectors cannot replace, so the setpoint never goes above it: neither the buttons nor the default (1,000,000 E per tick) can raise it further, and after a rebuild with fewer injectors it drops with the safe power. For more power build more injectors. The single injector of the example holds about 405,000 E per tick.

> [!WARNING]
> **One slot for matter and capsules**
> Matter and capsules share the one input slot. A second capsule waiting there while the reactor runs blocks the matter: the singularity starves and evaporates. Only insert a capsule into an empty reactor.

## Shutdown and failure

- **Stop** (or overheated collectors) feeds the singularity up towards 1.5 ME; once it is that heavy, it dissolves through the collectors and the reactor is empty again. This needs matter in the store.
- **Failure:** below 0.3 ME the singularity evaporates completely ("ran away and evaporated", or "no matter" when the store was empty). Missing containment energy and a broken structure end the same way (both show as "structure broken"). Each failure is a radiation flash that hurts living beings nearby and leaves radiation behind for a while; see [Incidents](Codex-Energy-Incidents) and [Radiation](Codex-Energy-Radiation).
- After a failure the collectors are hot; **Reset** works once they have cooled down.

## The screen

- Lines: **Status** (structure) and **Phase** (with the reason).
- Bars: input and output buffer.
- Values: mass, stability, output, setpoint, safe power, matter feed, evaporation, matter, collector heat, start charge.
- Buttons: **Stop**, **Reset**, **-**/**+** for the setpoint.

| Phase | Meaning |
|---|---|
| Empty (needs a singularity capsule) | Insert a capsule to start. |
| Starting | The start energy is drawn. |
| Running | The singularity evaporates and gives power. |
| Shutting down | The singularity is fed up to the safe mass and dissolved. |
| Failure: ran away and evaporated / no matter / collectors overheated / structure broken | Let the collectors cool, then Reset. |

## Automation

- Pipe Compressed Matter into the Item Input Port. Insert capsules only by hand, or make sure a pipe only sends one when the reactor is empty.
- Water in, Hot Coolant out to a [Heat Exchanger](Codex-Energy-Heaters).
- A <img src="images/items/sensor_module.png" width="20" alt=""> **Sensor Module** reads mass, stability, power output, energy stored, matter, phase and reason.

## Error messages

| Message | What to do |
|---|---|
| The plant must be a cube with odd edge length (is …) | Build the same odd edge in all three directions: 7, 9, 11, 13 or 15. |
| Wrong block at … (expected: Air) | The centre and the blocks around it stay empty. |
| Wrong block at … (expected: Radiation Collector, Coolant Channel) | Fill the rest of the inside with collectors and channels, no air. |
| Missing parts: … | At least one Radiation Collector, one Matter Injector and one Gravimetry. |
| Structure too small (…) | At least 7 × 7 × 7. |
| The controller must sit in a wall, front facing out | Put the controller into a face, front outwards. |

## In the world

- The singularity glows in the middle; the collectors glow with their heat.
- Smoke at the controller warns of hot collectors, violet sparks of low stability.
- A starting or running reactor radiates up to 4 damage per second at its centre.
