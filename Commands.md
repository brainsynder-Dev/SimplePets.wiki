This a full list of plugin subcommands in v5 of SimplePets, including all of their permissions and usages. The only actual command in SimplePets is `/pet`, with aliases `/pets`, `/simplepets` and `/simplepet`.

> NOTE: <> indicates required arguments in a command whilst [] indicates optional arguments.

# Contents

### Normal Commands
- /pet summon
- /pet modify [player] \<type> \<nbt>
- /pet remove [type]
- /pet list
- /pet gui [player]
- /pet data [player] \<type>
- /pet rename [player] \<type> [name]
- /pet purchased \<add|remove|list> \<player> [type]

### Administrator Commands
- /pet permissions
- /pet regenerate \<selector> [type]
- /pet debug
- /pet addon
- /pet database
- /pet reload [selector]
- /pet reload \<issue title>

# Normal Commands
### `/pet summon`
**Usage:** /pet summon \<type> [player] [nbt]  
**Description:** Spawns a pet for the player running the command or the selected player.  
**Permission:** pet.commands.summon  
**Arguments:**
- `<type>` - the pet type to be summoned.
- `[player]` - the player that will have the pet summoned. If this is not specified, the player running the command will have the pet summoned for them.
- `[nbt]` - TODO

### `/pet modify`
