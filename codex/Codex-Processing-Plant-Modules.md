# <img src="images/items/plant_speed_module.png" width="32" alt=""> Plant Speed Modules

<p align="center"><img src="images/items/plant_speed_module.png" width="96" alt=""></p>

Plants with process lanes have no upgrade slots like single machines. Instead their controller has one module slot for Plant Speed Modules: each module makes every lane of the plant twice as fast, at twice the power, so a run costs the same energy as before.

## Which plants take them

- [Chemical Plant](Codex-Processing-Chemical-Plant): every column.
- [Assembly Complex](Codex-Processing-Assembly-Complex): every station, also pattern crafts and step recipes.
- [Particle Facility](Codex-Processing-Particle-Facility): every run; the beam draws the factor in power as well.
- [Quantum Facility](Codex-Processing-Quantum-Facility): the recipe runs, not the coherence field.
- [Matter Reconstructor](Codex-Processing-Matter-Reconstructor): the reconstruction runs, not the pattern scan.

The [Tunnel Furnace](Codex-Processing-Tunnel-Furnace), the [Foundry](Codex-Processing-Foundry), the [Agricultural Facility](Codex-Processing-Agricultural-Facility) and the [Deep Core Extractor](Codex-Processing-Deep-Core) take no modules; they scale with their size or their own settings.

## What a module does

| Modules | Speed | Power per tick | Energy per run |
|---|---|---|---|
| 0 | ×1 | ×1 | the same |
| 1 | ×2 | ×2 | the same |
| 2 | ×4 | ×4 | the same |
| 3 | ×8 | ×8 | the same |

- At most 3 modules work; a stack holds no more.
- The factor applies to every run a lane starts after you insert the modules. A run already going keeps its speed until it ends.
- The plant's energy buffer grows by the same factor, so it can always take one tick of its fastest runs. Taking modules out never deletes stored energy: the buffer only shrinks once its content fits.
- The line under the module slot shows the factor, for example "x4".

Compare a <img src="images/items/speed_upgrade.png" width="20" alt=""> **Speed Upgrade** in a single machine: it halves the time too, but for 2.8 times the power, so every run costs 1.4 times the energy. Plant modules have no such surcharge.

> [!IMPORTANT]
> **Power for the modules**
> Three modules make a plant draw eight times the power while it runs. Its Energy Input Hatches must let that in: plan a hatch tier or two higher, or more hatches, before you insert modules.

## Making them

Plant Speed Modules are made in the [Quantum Facility](Codex-Processing-Quantum-Facility) from two <img src="images/items/speed_upgrade.png" width="20" alt=""> **Speed Upgrades**, a <img src="images/items/quantum_processor.png" width="20" alt=""> **Quantum Processor**, a <img src="images/items/field_emitter.png" width="20" alt=""> **Field Emitter** and eight <img src="images/items/superconductor_wire.png" width="20" alt=""> **Superconductor Wire**.

## Automation

Pipes can put modules into the module slot through an Item Input Port of the plant; they cannot take them out.

> [!TIP]
> **Speed or a second plant?**
> Modules give the same output per energy as a second plant, without the second building. They pay off when your power supply is big but your space or your inputs are short.
