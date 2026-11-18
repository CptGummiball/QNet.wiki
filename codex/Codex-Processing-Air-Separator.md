# <img src="images/items/air_separator.png" width="32" alt=""> Air Separator

<p align="center"><img src="images/items/air_separator.png" width="96" alt=""></p>

The Air Separator splits air into nitrogen, oxygen and argon. It needs nothing but energy: no items, no fluids, no water. It is a tier II machine and the source of the gases that the chemistry, the crystals and the Foundry's precision alloy need.

| Property | Value |
|---|---|
| Tier | 2 |
| Energy buffer | 100,000 E |
| Max. input | 8000 E/t |
| Input slots | 0 |
| Output slots | 0 |
| Upgrade slots | 3 |
| Recipe type | Air Separation |

![The Air Separator window: (1) input, (2) progress, (5) energy and tank bars, (6) value, status and redstone lines, (7) buttons (redstone mode, telemetry, codex).](images/shots/air_separator-en_us.png)

*The Air Separator window: (1) input, (2) progress, (5) energy and tank bars, (6) value, status and redstone lines, (7) buttons (redstone mode, telemetry, codex).*

## What it does

Give the Air Separator energy and it works: one run after the other, each filling its three gas tanks. It has no input slots; the air is everywhere.

| In | Out | E/t | Ticks |
|---|---|---|---|
| – | 780 mB Nitrogen, 210 mB Oxygen, 10 mB Argon | 400 | 100 |

The three gases come out in the ratio of real air, 78 : 21 : 1. Each gas goes into the tank that already holds it, or into an empty one.

> [!IMPORTANT]
> **Pipe all three gases away**
> A run only finishes when all three products fit. Nitrogen fills its tank first; when it is full, the machine stops, even if you only wanted the argon. Pipe every gas away, or store the surplus in <img src="images/items/gas_tank.png" width="20" alt=""> **Gas Tanks**.

## Energy and upgrades

The Air Separator takes energy on every side, from a Pipster cable, a generator next to it or any FE or Team Reborn Energy source. When the buffer holds less than one tick of the current run, the run waits and keeps its progress.

The three upgrade slots at the right edge take one kind each:

| Upgrade | Up to | Effect per upgrade |
|---|---|---|
| <img src="images/items/speed_upgrade.png" width="20" alt=""> **Speed Upgrade** | 2 | half the time, 2.8 times the power |
| <img src="images/items/efficiency_upgrade.png" width="20" alt=""> **Efficiency Upgrade** | 3 | 0.85 times the power |
| <img src="images/items/parallel_upgrade.png" width="20" alt=""> **Parallel Upgrade** | 2 | 2, then 4 copies per run, 1.25 times the power per doubling on top |

Upgrades count from the next run. The buffer and the maximum input grow by the same factor as the power. A parallel run only starts as many copies as the gas tanks have room for.

## Automation

- Gas pipes can drain all three tanks from every side; nothing can be put in.
- Upgrades can be inserted by pipes and hoppers; each slot takes only its own upgrade.
- When a tank is full, the finished run waits until there is room.

## Redstone

The **R** button in the top right corner switches the redstone mode: always runs, runs with a signal, or runs without a signal. Since the Air Separator always has its "input", redstone is the way to switch it off.

## What the status line says

| Status | Meaning |
|---|---|
| Running | A run is in progress. |
| Waiting for energy | The buffer is too low; the progress is kept. |
| Output full – take the products out | The gases of the finished run do not fit. |
| Paused by redstone | The redstone mode stops the machine. A Grid Monitor that pauses machines shows the same text. |

## Building it

The Air Separator needs components: a <img src="images/items/machine_frame.png" width="20" alt=""> **Machine Frame** and two <img src="images/items/copper_coil.png" width="20" alt=""> **Copper Coils**, with steel plates, glass and redstone.

| | | | | |
|---|---|---|---|---|
| <img src="images/items/steel_plate.png" width="32" alt=""> | Glass | <img src="images/items/steel_plate.png" width="32" alt=""> |  |
| <img src="images/items/copper_coil.png" width="32" alt=""> | <img src="images/items/machine_frame.png" width="32" alt=""> | <img src="images/items/copper_coil.png" width="32" alt=""> | → <img src="images/items/air_separator.png" width="32" alt=""> Air Separator |
| <img src="images/items/steel_plate.png" width="32" alt=""> | Redstone Dust | <img src="images/items/steel_plate.png" width="32" alt=""> |  |

When you break it, it keeps its gases, its energy and its redstone mode; the upgrades drop.

## In the world

While it runs, the fan on top turns, frost flakes drift down at the front, a deep hum sounds now and then, and the machine gives off a little light.

> [!TIP]
> **What the gases are for**
> Nitrogen becomes ammonia and liquid nitrogen in the [Chemical Reactor](Codex-Processing-Chemical-Reactor). Oxygen makes nitric acid and quartz. Argon protects growing crystals in the [Crystallizer](Codex-Processing-Crystallizer) and the precision alloy in the [Foundry](Codex-Processing-Foundry).
