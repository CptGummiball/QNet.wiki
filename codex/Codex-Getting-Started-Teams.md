# Teams and Rights

QNet protects storage, monitors and Rift blocks with teams. The player who places such a block owns it, and the owner's team decides who may do what.

## Roles

- **Viewer**: sees the contents.
- **Operator**: takes and stores items and starts Rift jobs.
- **Admin**: links blocks, sets filters and modes, and manages members up to Operator.

The owner stands above every role. Players with the permission `qnet.admin` (by default server operators) may do everything.

## Commands

- `/qnet team` opens the team window.
- `/qnet team list` shows your members.
- `/qnet team add <players> [role]` adds players, as Operator if you give no role.
- `/qnet team remove <players>` removes players.
- `/qnet team role <players> <role>` changes their role.

A team has at most 16 members.

## Party and claim mods

- **FTB Teams** and **Open Parties and Claims**: the members of a party are Operators of each other's blocks.
- **Open Parties and Claims** and **FTB Chunks**: on claimed land, QNet machines that change the world, the Farming Station and the Tree Harvester, respect the claim.

Each integration can be switched off, for example with `features.integration.ftbteams` (default true).
