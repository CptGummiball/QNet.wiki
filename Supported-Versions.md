# Supported Versions

There is **one file per Minecraft version and loader**. The file name says which:
`qnet-<version>+mc<minecraft>-<loader>.jar`, for example `qnet-1.2.0+mc26.2-fabric.jar`. There is no file that claims an
open range of versions.

## Which file do I need?

| Minecraft | Fabric | NeoForge |
|---|---|---|
| 1.21.1 | `qnet-<version>+mc1.21.1-fabric.jar` | `qnet-<version>+mc1.21.1-neoforge.jar` |
| 26.1.2 | `qnet-<version>+mc26.1.2-fabric.jar` | `qnet-<version>+mc26.1.2-neoforge.jar` |
| 26.2 | `qnet-<version>+mc26.2-fabric.jar` | `qnet-<version>+mc26.2-neoforge.jar` |
| 26.3 | `qnet-<version>+mc26.3-fabric.jar` | `qnet-<version>+mc26.3-neoforge.jar` |
| 1.21.11 | `qnet-<version>+mc1.21.11-fabric.jar` | `qnet-<version>+mc1.21.11-neoforge.jar` |

**Minecraft 1.21.11:** supported as an optional version. Each QNet update comes out for 1.21.1, 26.1.2, 26.2 and 26.3
first; the 1.21.11 build follows later as a separate release. Pipster itself supports 1.21.11 as usual.

**Required for every file:** [Pipster](https://github.com/CptGummiball/Pipster) 1.2.0 or newer for the same Minecraft
version and loader, and on Fabric the Fabric API.

## What "tested" means

For every version above, the exact file from the table was

* started as a client and as a dedicated server,
* run through all of its automated game tests (over 250 on Fabric, over 210 on NeoForge),
* run again together with each supported mod that exists for that version (see below),
* and looked at in the game with a scripted screenshot tour of every machine, plant and window.

## Exact versions used in testing

| Minecraft | Fabric Loader | Fabric API | NeoForge |
|---|---|---|---|
| 1.21.1 | 0.19.5 | 0.116.17+1.21.1 | 21.1.252 |
| 1.21.11 | 0.19.5 | 0.141.6+1.21.11 | 21.11.45 |
| 26.1.2 | 0.19.5 | 0.155.3+26.1.2 | 26.1.2.122 |
| 26.2 | 0.19.5 | 0.161.0+26.2 | 26.2.0.93 |
| 26.3 | 0.19.5 | 0.161.0+26.3 | 26.3.0.97 |

Newer loader versions usually work as well; these are the ones the release was tested with.

## Integrations

All integrations are optional and switch on only when the other mod is installed. "-" means the other mod has no build
for that Minecraft version (yet).

| Mod | 1.21.1 | 1.21.11 | 26.1.2 | 26.2 | 26.3 |
|---|---|---|---|---|---|
| JEI | yes | yes | yes | yes | yes |
| REI | yes | yes | yes | yes | yes |
| EMI | yes | - | - | - | - |
| Jade | yes | yes | yes | yes | yes |
| CC: Tweaked | yes | yes | yes | yes | yes |
| FTB Teams | yes | yes | yes | - | - |
| FTB Chunks | yes | yes | yes | - | - |
| Open Parties and Claims | yes | yes | yes | yes | yes |
| Fabric Permissions API (Fabric) | yes | yes | yes | yes | yes |
| Applied Energistics 2 (NeoForge) | yes | - | yes | yes | yes |
| Refined Storage | yes | - | yes | - | - |
| Tom's Simple Storage | yes | yes | yes | yes | yes |
| Create (NeoForge) | yes | - | - | - | - |
| Mekanism (NeoForge) | yes | - | - | - | - |
| Ad Astra | yes | - | - | - | - |
| Energized Power | yes | yes | yes | yes | yes |

Notes:

* On NeoForge 26.x, REI and AE2 are beta or alpha builds of those mods; on NeoForge 26.3, CC: Tweaked was tested with
  1.121.0 (1.120.3 does not start on that NeoForge version on its own) and Open Parties and Claims with 0.33.0.
* FTB Teams and FTB Chunks on 1.21.11 need Architectury.
* Ad Astra: QNet connects to it only on 1.21.1 (decided for 1.2.0); on the other versions it simply has no Ad Astra content.
* Refined Storage and Tom's Simple Storage need no code of QNet: their external storage and inventory connector reach the
  QNet network through the Storage Interface.

## My version is not listed

Ask for it with a **[version request](https://github.com/CptGummiball/QNet/issues/new?template=version_request.yml)**.
Requests with a real use (a modpack, a server) help decide which version comes next. Please give an existing request a
:+1: instead of opening a new one.
