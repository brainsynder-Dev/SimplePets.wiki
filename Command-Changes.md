<div align="center">

# SimplePets — Command Redesign

This page showcases all the changes to all the commands weather its command usages or permissions or to commands in general.<br>
Any feedback would be appreciated, Just ping me in the discord

</div>

---

<div align="center">

## Quick Reference

| Command | Permission | Default Access |
|:---|:---|:---:|
| `/pet summon` | `pet.commands.summon` | Everyone |
| `/pet remove` | `pet.commands.remove` | Everyone |
| `/pet list` | `pet.commands.list` | Everyone |
| `/pet gui` | `pet.commands.gui` | Everyone |
| `/pet data` | `pet.commands.data` | OP |
| `/pet rename` | `pet.commands.rename` | Everyone |
| `/pet modify` | `pet.commands.modify` | OP |
| `/pet purchased` | `pet.commands.purchased` | OP |
| `/pet permissions` | `pet.commands.permissions` | OP |
| `/pet regenerate` | `pet.commands.regenerate` | OP |
| `/pet reload` | `pet.commands.reload` | OP |
| `/pet petconfig` | `pet.commands.petconfig` | OP |
| `/pet debug` | `pet.commands.debug` | OP |
| `/pet addon` | `pet.commands.addon` | Not Granted |
| `/pet database` | `pet.commands.database` | Not Granted |
| `/pet premium` | `pet.commands.premium` | OP |

</div>

> **Not Granted** — the permission exists but is not given to anyone by default (including OPs). You must assign it explicitly.

---

## Commands

---

### `/pet summon` &nbsp;·&nbsp; alias: `/pet spawn`
**Permission:** `pet.commands.summon` &nbsp;·&nbsp; **Default:** Everyone

| Usage | Description |
|:---|:---|
| `/pet summon <type>` | Summons the given pet for yourself |
| `/pet summon <type> <player>` | Summons a pet for another player |
| `/pet summon <type> [player] <nbt>` | Summons a pet with custom NBT data applied |
| `/pet summon all` | Spawns all available pet types for yourself |

**Additional Permissions**

| Permission | Description |
|:---|:---|
| `pet.commands.summon.other` | Required to summon a pet for another player |
| `pet.commands.summon.nbt` | Required to use the NBT argument |
| `pet.commands.summon.all` | Required to use `/pet summon all` |

- Tab completion only shows pet types the player has access to.
- Console must provide a `<player>` argument.

---

### `/pet remove`
**Permission:** `pet.commands.remove` &nbsp;·&nbsp; **Default:** Everyone

| Usage | Description |
|:---|:---|
| `/pet remove` | Removes all of your active pets |
| `/pet remove <type>` | Removes a specific active pet |
| `/pet remove <player>` | Removes all active pets from another player |
| `/pet remove <player> <type>` | Removes a specific pet from another player |

**Additional Permissions**

| Permission | Description |
|:---|:---|
| `pet.commands.remove.other` | Required to remove another player's pets |

---

### `/pet list`
**Permission:** `pet.commands.list` &nbsp;·&nbsp; **Default:** Everyone

| Usage | Description |
|:---|:---|
| `/pet list` | Lists all pet types with color-coded availability |

**Status Colors**

| Color | Meaning |
|:---|:---|
| Green | Available |
| Red | Disabled |
| Gold | Not supported on this server version |
| Yellow | Not registered |
| Gray | In development |

- Usable from console.
- Hides pet types the sender doesn't have permission for (if configured).

---

### `/pet gui`
**Permission:** `pet.commands.gui` &nbsp;·&nbsp; **Default:** Everyone

| Usage | Description |
|:---|:---|
| `/pet gui` | Opens the pet selection GUI for yourself |
| `/pet gui <player>` | Opens the pet selection GUI for another player |

**Additional Permissions**

| Permission | Description |
|:---|:---|
| `pet.commands.gui.other` | Required to open the GUI for another player |

- Players only — cannot be used from console.

---

### `/pet data`
**Permission:** `pet.commands.data` &nbsp;·&nbsp; **Default:** OP

| Usage | Description |
|:---|:---|
| `/pet data <type>` | Opens the pet data GUI for the given type (for yourself) |
| `/pet data target <type>` | Opens the data GUI for the given type (for yourself, admin shorthand) |
| `/pet data target <player> <type>` | Opens the data GUI for another player |

**Additional Permissions**

| Permission | Description |
|:---|:---|
| `pet.commands.data.target` | Required to use the `target` subcommand |
| `pet.commands.data.other` | Required to view another player's data |

- Players only — cannot be used from console.

---

### `/pet rename`
**Permission:** `pet.commands.rename` &nbsp;·&nbsp; **Default:** Everyone

| Usage | Description |
|:---|:---|
| `/pet rename <type>` | Renames one of your own pets (method depends on `RENAME_TYPE` config) |
| `/pet rename <type> <name>` | Renames via command input (when `RENAME_TYPE` is set to `COMMAND`) |
| `/pet rename <player> <type> <name>` | Sets another player's pet name directly |

**Additional Permissions**

| Permission | Description |
|:---|:---|
| `pet.commands.rename.other` | Required to rename another player's pet |

**Rename Methods** (set via `RENAME_TYPE` in config)

| Value | Method |
|:---|:---|
| `ANVIL` | Player renames via anvil GUI |
| `CHAT` | Player types the name in chat |
| `COMMAND` | Player provides the name as a command argument |
| `SIGN` | Player renames via a sign |

- When targeting another player, the name is always set directly regardless of `RENAME_TYPE`.

---

### `/pet modify`
**Permission:** `pet.commands.modify` &nbsp;·&nbsp; **Default:** OP

| Usage | Description |
|:---|:---|
| `/pet modify <type> <nbt>` | Applies an NBT compound to your active pet of that type |
| `/pet modify target <player> <type> <nbt>` | Applies NBT to another player's active pet |

**Additional Permissions**

| Permission | Description |
|:---|:---|
| `pet.commands.modify.other` | Required to modify another player's pet |

- If you have a pet of that type already spawned, its current NBT is suggested as a template in tab complete.
- Players only — cannot be used from console.

---

### `/pet purchased`
**Permission:** `pet.commands.purchased` &nbsp;·&nbsp; **Default:** OP

| Usage | Description |
|:---|:---|
| `/pet purchased add <player> <type>` | Adds a pet to a player's purchased list |
| `/pet purchased remove <player> <type>` | Removes a pet from a player's purchased list |
| `/pet purchased list [player]` | Lists a player's purchased pets |

**Additional Permissions**

| Permission | Description |
|:---|:---|
| `pet.commands.purchased.add` | Required to add a purchased pet |
| `pet.commands.purchased.remove` | Required to remove a purchased pet |
| `pet.commands.purchased.list` | Required to list purchased pets |
| `pet.commands.purchased.list.other` | Required to view another player's purchased pets |

- Running `/pet purchased list` without a player argument lists your own purchased pets.

---

### `/pet permissions`
**Permission:** `pet.commands.permissions` &nbsp;·&nbsp; **Default:** OP

| Usage | Description |
|:---|:---|
| `/pet permissions` | Generates a full permissions reference file |
| `/pet permissions dev` | Same, but excludes wildcard placeholder entries |

- Output is saved to: `plugins/SimplePets/Generated Files/permissions.yml`
- Includes all command permissions, pet type permissions, and any loaded addon permissions.
- Useful for setting up a permissions plugin from scratch.

---

### `/pet regenerate`
**Permission:** `pet.commands.regenerate` &nbsp;·&nbsp; **Default:** OP

| Usage | Description |
|:---|:---|
| `/pet regenerate pets` | Deletes and regenerates all pet config files (`Pets/*.json`) |
| `/pet regenerate inventories` | Deletes and regenerates all inventory files |
| `/pet regenerate items` | Deletes and regenerates all item files |
| `/pet regenerate particles` | Deletes and regenerates all particle files |
| `/pet regenerate type <petType>` | Regenerates the config file for a single pet type only |

> **Warning:** This permanently deletes the selected files before regenerating them. Any custom changes you made will be lost.

- Running `/pet regenerate` with no subcommand prints usage — it does **not** regenerate anything.
- Does **not** affect files provided by addons.

---

### `/pet reload`
**Permission:** `pet.commands.reload` &nbsp;·&nbsp; **Default:** OP

| Usage | Description |
|:---|:---|
| `/pet reload` | Reloads everything (config, messages, particles, pet configs, inventories, items) |
| `/pet reload config` | Reloads `config.yml` only |
| `/pet reload messages` | Reloads `messages.yml` only |
| `/pet reload inventories` | Reloads inventory and item files |
| `/pet reload particles` | Reloads particle files |
| `/pet reload pets` | Reloads pet config files and refreshes the selection inventory |

- All subcommands use the same `pet.commands.reload` permission.

---

### `/pet petconfig`  ----  Subject to change with upcoming dialog GUI
**Permission:** `pet.commands.petconfig` &nbsp;·&nbsp; **Default:** OP

| Usage | Description |
|:---|:---|
| `/pet petconfig <type> <key> <value>` | Sets a config value for the given pet type |
| `/pet petconfig <type> <key> reset` | Resets a config key back to its default value |

- Tab completion for `<key>` only shows keys that can be changed for that pet type.
- Tab completion for `<value>` suggests the current value and the default value.
- Automatically reloads pet configs and refreshes the selection inventory after any change.

---

### `/pet debug`
**Permission:** `pet.commands.debug` &nbsp;·&nbsp; **Default:** OP

| Usage | Description |
|:---|:---|
| `/pet debug` | Generates a debug report and uploads it to PasteLog |
| `/pet debug skip` | Same but skips the Jenkins build check |
| `/pet debug pet` | Generates a debug file for your currently spawned pets |

- Debug report is saved to: `plugins/SimplePets/debug.json`
- Per-player pet debug files are saved to: `plugins/SimplePets/PlayerDebug/<uuid>.json`
- `/pet debug pet` is player-only.

---

### `/pet addon`
**Permission:** `pet.commands.addon` &nbsp;·&nbsp; **Default:** Not Granted

> This permission is **not granted by default** — you must assign it explicitly, even for OPs.

| Usage | Description |
|:---|:---|
| `/pet addon` | Opens the addon browser GUI |
| `/pet addon install <addon>` | Downloads an addon from the cloud |
| `/pet addon update <addon>` | Updates an installed addon to its latest version |
| `/pet addon reload` | Unloads and reloads all addons from the addons folder |

**Additional Permissions**

| Permission | Description |
|:---|:---|
| `pet.commands.addon.install` | Required to install addons |
| `pet.commands.addon.update` | Required to update addons |
| `pet.commands.addon.reload` | Required to reload addons |

- Opening the GUI (`/pet addon`) is player-only.
- `install` tab-completes cloud addon names; `update` tab-completes locally installed addon names.

---

### `/pet database`
**Permission:** `pet.commands.database` &nbsp;·&nbsp; **Default:** Not Granted

> This permission is **not granted by default** — you must assign it explicitly, even for OPs.

| Usage | Description |
|:---|:---|
| `/pet database` | Shows the database type, connection status, and total player count |
| `/pet database removenpcs` | Removes NPC and offline UUID entries from the database |
| `/pet database removeduplicates` | Removes duplicate player rows from the database |
| `/pet database findduplicates` | Finds duplicate entries and uploads a report to PasteLog |

**Additional Permissions**

| Permission | Description |
|:---|:---|
| `pet.commands.database.removenpcs` | Required to remove NPC entries |
| `pet.commands.database.removeduplicates` | Required to remove duplicate rows |
| `pet.commands.database.findduplicates` | Required to find and report duplicates |

---

### `/pet premium`
**Permission:** `pet.commands.premium` &nbsp;·&nbsp; **Default:** OP

| Usage | Description |
|:---|:---|
| `/pet premium` | Displays your purchase user ID, resource ID, and unique download ID |

---

<div align="center">

## Important Notes for Server Owners

</div>