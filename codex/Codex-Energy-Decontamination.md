# Decontamination

<p align="center"></p>

Normally the radiation an incident leaves behind fades by itself (see [Radiation](Codex-Energy-Radiation)). A server can choose a harder world: with `radiation.persistentContamination` (default false) on, a meltdown or a radiation flash also leaves a **contaminated zone** that stays until someone cleans it. The **Decontamination Station** does that.

## Contaminated zones

Zones only exist while `radiation.persistentContamination` (default false) is on. The setting is off by default.

- A meltdown leaves a zone of strength 2.0, a radiation flash one of 0.6. The strength is the damage per second at the centre, before shielding and suit.
- The zone's centre is where the incident happened. It radiates like any other source: weaker towards the edge, lead and the radiation suit protect, the Geiger counter measures it. A meltdown zone of a plant of size 5 reaches 12.5 blocks.
- A zone does not fade, and it stays when the plant is taken down.
- A few green motes float in its inner half.
- A new incident within 4 blocks of a zone makes it stronger (at most 8) instead of starting a second one.

## The Decontamination Station

Set the station down inside the zone and give it energy and water from any side.

- While it cleans it takes 120 E and 5 mB of water per tick.
- It lowers the zone by 0.004 per second. When the zone falls below the strength at which radiation starts to harm (0.25), it is gone. A meltdown zone takes about seven minutes, a radiation flash about a minute and a half.
- Several stations in one zone add up.
- With the setting off it still helps: the fading rest of a plant within 16 blocks fades four times as fast.

The window shows the zone's strength, the time left and what the station is doing. The measuring device and Jade show the same.

| | | | | |
|---|---|---|---|---|
| <img src="images/items/steel_plate.png" width="32" alt=""> | Dispenser | <img src="images/items/steel_plate.png" width="32" alt=""> |  |
| <img src="images/items/lead_ingot.png" width="32" alt=""> | <img src="images/items/machine_frame.png" width="32" alt=""> | <img src="images/items/lead_ingot.png" width="32" alt=""> | →  Decontamination Station |
| <img src="images/items/steel_plate.png" width="32" alt=""> | <img src="images/items/basic_circuit.png" width="32" alt=""> | <img src="images/items/steel_plate.png" width="32" alt=""> |  |
