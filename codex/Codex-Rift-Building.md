# <img src="images/items/build_projector.png" width="32" alt=""> Building the Complex

<p align="center"><img src="images/items/build_projector.png" width="96" alt=""></p>

The seven Rift structures follow fixed shapes. Only the gate ring can be built in other sizes, and only through the server setting `rift.structure.gateDiameter` (default 21, allowed 21–31). This page explains what all structures have in common and how the Build Projector helps you build them. The single structures have their own pages with their exact layout.

## Common rules

- **The controller decides the place.** Every structure is built *behind* its controller. The controller's front faces the player who placed it, so stand where the front should look and place the controller; the structure then extends away from you, centred on the controller.
- **Floor level.** For every structure except the gate, the controller stands one block above the floor of the structure: in the front wall (Power Injection Array, Stabilization Tower, Coordinate Computation Array, Matter Receiving Facility) or on the front edge of the floor (Dimensional Observatory, Extraction Array). The gate controller stands in the front row of the plinth under the ring, at the same height as the plinth.
- **Fixed cells and free cells.** A structure only checks the cells its shape names. Everything else inside its outline (the space between racks, the empty corners of the observatory, the open sides of the Extraction Array) may hold any block. Only the inside of the gate ring must be air.
- **Port slots.** Some cells take either <img src="images/items/dimensional_casing.png" width="20" alt=""> **Dimensional Casing** or a port. Every structure needs exactly one <img src="images/items/data_port.png" width="20" alt=""> **Quantum Data Port** in one of its port slots. The Power Injection Array also takes <img src="images/items/energy_input_hatch_t1.png" width="20" alt=""> **Energy Input Hatches** there, the Matter Receiving Facility the <img src="images/items/item_output_port.png" width="20" alt=""> **Item Output Port**, <img src="images/items/fluid_output_port.png" width="20" alt=""> **Fluid Output Port** and <img src="images/items/gas_output_port.png" width="20" alt=""> **Gas Output Port**. A port of the wrong kind counts as a wrong block.
- **Own blocks.** Two structures must not overlap: not within one complex and not with another complex. The check uses the outline (the full box) of each structure, so keep the boxes apart, even where the corners stay empty.
- **Range.** Every structure controller must stand within 96 blocks of the gate controller, in the same dimension (server setting `general.linkRange` (default 96, allowed 16–512)).

The shared blocks are those of QNet: <img src="images/items/dimensional_casing.png" width="20" alt=""> **Dimensional Casing**, the energy hatches of every tier and the three output ports. The Rift's own parts are listed on [Structure parts](Codex-Rift-Parts).

## Checking and forming

The controller checks its structure by itself after every change of a Rift block inside it. It checks 256 cells per tick, so a large structure takes a few ticks. A formed structure checks itself again every 10 seconds, because blocks of other mods do not report changes. When it is formed, the controller lights up.

Right-click a controller (other than the gate) to see its state in the chat:

| Message | Meaning |
|---|---|
| … is formed. | The structure is complete. |
| … is formed but not linked to a Rift Gate. Use a Quanta Linker. | Complete, but not yet part of a complex: [link it](Codex-Rift-Linking). |
| …: checking structure (… / … cells)... | The check is running. |
| …: not checked yet. | The controller has not checked yet. |
| …: wrong block at x y z - expected …, found …. | Put one of the expected parts at this position. "air (empty)" means the cell must stay empty. |
| …: … ports of type …, allowed … to …. | Too few or too many ports of one kind (for example no data port, or two). |
| …: part of the structure is not loaded (x y z). Waiting. | A part of the structure is in an unloaded chunk; the check waits. |

The gate controller opens the [Rift console](Codex-Rift-Console) instead, once the gate is formed; before that it shows the same messages.

## Building with the Build Projector

The Rift structures use the same <img src="images/items/build_projector.png" width="20" alt=""> **Build Projector** as every other plant:

1. Place the controller first: its front faces you, the structure extends behind it.
2. Right-click the controller with the Build Projector. The projector screen opens with the structure's plan. The gate's size is the server setting `rift.structure.gateDiameter` (default 21, allowed 21–31); it cannot be chosen in the screen.
3. Switch the projection on. Players holding a Build Projector see every missing block as a small floating copy of the right block and every block in the way as a red box. Show all layers or one layer at a time; the screen lists what is still missing.
4. Sneak and right-click the controller with the projector to switch the projection off.

Without the projector in hand, the controller shows its status messages as before.

> [!NOTE]
> **The old Rift Build Projector**
> Earlier versions had a block of its own for this. It cannot be crafted any more. A placed one still works and gives a Build Projector when you break it.

> [!TIP]
> **Plan the whole complex first**
> The gate in the middle, the six other kinds (four towers) around it, every outline apart from the others and every controller within the link range of the gate.

> [!WARNING]
> **Changing the gate size**
> The gate diameter is a server setting for all gates. When it changes, every gate built with the old size is no longer formed.
