# Coming from QuantaVolt or QuantaWorks

QNet brings QuantaVolt, QuantaWorks and QuantaRift together in one mod. QuantaVolt and QuantaWorks are no longer
developed; their worlds convert to QNet when they load. QuantaRift was never released on its own and is simply part of
QNet.

## How to move a world

1. **Make a backup of the world.** The conversion changes the saved data and cannot be undone.
2. Remove QuantaVolt and QuantaWorks, install QNet and [Pipster](https://github.com/CptGummiball/Pipster) for the same
   Minecraft version and loader (see [Supported Versions](Supported-Versions)).
3. Load the world. Every chunk converts the first time it is read; nothing else is needed.

Worlds of **QuantaVolt 1.0.0** and **QuantaWorks 0.1.0** are supported (the released versions). The conversion was tested
with real worlds made with those releases, and automated tests check it on every supported Minecraft version.

## What converts

* **Blocks, items, fluids and gases** get their QNet ids. Blocks that merged in QNet become the new block: for example,
  the QuantaWorks Industrial Pulverizer and the QuantaVolt crusher both become the QNet Crusher, and the QuantaWorks
  Combustion Generator becomes the Basic Dynamo. Plain casings become the casing of their tier.
* **Contents** of machines, plants, tanks and inventories stay, including running jobs. A job whose recipe no longer
  exists is refunded.
* **World data:** the deposits of the Deep Core and the natural gas fields move into QNet's shared region ledger, with
  what was already mined.
* **Server settings:** the old configuration files are copied once into `qnet-server.properties`; the originals stay as
  `.bak` files.
* **Pipster pipes:** filter entries and buffered contents with QuantaVolt or QuantaWorks ids are rewritten to the QNet ids.

## What does not convert

* **"Everything from mod" filter rules** in Pipster pipes (for example "everything from quantavolt") cannot be translated
  one to one. QNet leaves them as they are and sends the owner of the pipe one message with its position, right away or
  at the next login. Please set those filters again.
* **Old projection displays** of the Build Projector are removed; QNet shows ghost blocks only to players holding a
  projector.
* **Advancements, statistics and recipe book entries** with old ids stay old. This is harmless.

## Good to know

* The conversion runs once per chunk and changes nothing on the second load.
* QNet has five tiers and a shared manufacturing chain, so recipes of the old mods changed. Machines and plants you
  already built keep working; new ones follow the QNet recipes (see the [Codex](Codex)).
* Problems with a converted world: open a [bug report](https://github.com/CptGummiball/QNet/issues/new?template=bug_report.yml)
  with the area "Saving / loading / world upgrade" and keep the backup.
