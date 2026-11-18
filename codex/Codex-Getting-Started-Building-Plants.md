# <img src="images/items/build_projector.png" width="32" alt=""> Building Plants

Plants are large machines built from many blocks. Every plant has:

- a **controller**, the block with the plant's window, which checks the structure;
- **walls** of the plant's casing or bricks, often with sight glass;
- **ports** that move items, fluids, gases or heat in and out;
- **energy input hatches**, tier 1 to 6. No plant demands a certain hatch tier; for more power, add more hatches.

Ports hold nothing themselves. Once the plant is complete, they pass everything on to the controller.

## Forming

After every change, the controller checks the structure on its next tick. When everything fits, the plant is **formed**: the controller shows "Formed", the ports connect, and you earn an advancement for that plant. If something is wrong, the controller's window names the problem, for example a wrong block at a position, missing parts or too many ports of one kind. A plant with parts in unloaded chunks pauses until they load again.

Many plants can be built in several sizes. No edge may be longer than `perf.maxStructureSize` (default 16, allowed 5–32).

## The Build Projector

The <img src="images/items/build_projector.png" width="20" alt=""> **Build Projector** shows a plant as a hologram before you build it:

1. Place the controller.
2. Right-click the controller with the projector. The projector's window opens.
3. Choose the size, the layer to show and, where the plant allows it, a sight-glass front.
4. Build along the ghost blocks. Missing blocks show as see-through copies at full size, blocks in the way get a red see-through box, and a bar at the top of the screen shows how far you are: placed and missing blocks and, in red, the blocks in the way.

The window also lists the material and what you still lack in your inventory. Sneak and right-click to turn the projection off. The projector does not place blocks for you. Only players holding a projector see the hologram, unless the server turns on `works.projectorEntities` (default false).

## Example: the Foundry

<p align="center"><img src="images/guides/foundry/build.gif" alt="Shown size: 5 wide, 5 high, 5 deep (adjustable: Height 4–8)."></p>

Shown size: 5 wide, 5 high, 5 deep (adjustable: Height 4–8).

*One example of many: within the rules on this page, size and arrangement are up to you; the Build Projector shows the plan in every allowed size.*

| | Key | Block | Count |
|---|---|---|---|
| <img src="images/items/refractory_bricks.png" width="24" alt=""> | A | Refractory Bricks | 77 |
| <img src="images/items/industrial_sight_glass.png" width="24" alt=""> | B | Industrial Sight Glass | 8 |
| <img src="images/items/induction_coil.png" width="24" alt=""> | E | Induction Coil | 4 |
| <img src="images/items/casting_basin.png" width="24" alt=""> | I | Casting Basin | 3 |
| <img src="images/items/energy_input_hatch_t3.png" width="24" alt=""> | F | Energy Input Hatch (Tier 3) | 1 |
| <img src="images/items/gas_input_port.png" width="24" alt=""> | G | Gas Input Port | 1 |
| <img src="images/items/heat_port.png" width="24" alt=""> | H | Heat Port | 1 |
| <img src="images/items/item_input_port.png" width="24" alt=""> | C | Item Input Port | 1 |
| <img src="images/items/item_output_port.png" width="24" alt=""> | D | Item Output Port | 1 |
| <img src="images/items/foundry_controller.png" width="24" alt=""> | 0 | Foundry Controller | 1 |

Casings join into smooth walls together with their glass, ports and controller. Two different casings keep a frame between them.
