## Introduction
SimplePets v5 has been completely re-coded from the ground up, only a select few bits and pieces of code remain untouched.
Since it was re-coded I was able to add some neat features that I could not add due to the code structure of current versions

### Multiple Pets
Thanks to re-coding the plugin I was finally able to add a long time request, and that was to be allowed to have multiple pets spawned at the same time, Currently there is only the limit of mobs added (will be a config option to set the max number of pets spawned)

***

### Addons
So addons are something new we are trying with SimplePets. The goal of addons is to mainly help minimize the number of external plugins we link into, but there are of course many more reasons... Like new small features that other developers can code (Example: Pet Weights or maybe a leveling system), we can also say that this will help us find issues with certain plugin linkages, and last but not least other developers can make an addon that could link into their own plugin.

Addons can be installed via the IN-GAME installer (`/pet addon` then click the "Installer" item) or they can be downloaded from [PluginWiki](https://pluginwiki.us/addons/) and added to the `plugins/SimplePets/Addons/` folder on your server (restart would be required)

***

### How is the player/pet data stored now?
So with the re-code came with an overhaul of how the player/pet data is handled, We have choose to use SQLite (if MySQL is set to `false`) this way all the data is stored in one central location and can be easily managed.

**NOTE:** _Your old SQL data is not currently able to be migrated to the new system_

This also helps to keep the code consistent so we don't repeat code when we do not need to.

***

### New way to report issues
In the first few weeks of starting the re-code I added a way to report bugs while IN-GAME, This was mostly added as an easier way to report issues you are having without having to launch your browser. This new feature was implemented as the `/pet report` command (ONLY AVAILABLE FOR USERS WITH OP OR THE `pet.commands.issue_report` PERMISSION)

Simply put this new system is like a test (mostly to see if it is useless, if no one uses it we will remove it)

***

### Pet Data
Thanks to the re-code I was able to make it so you can customize the default value for pets (`Example: age`)

I have also added a few new data items for some pets like the Ravager, Zoglin/Hoglin, Bee, Fox, Enderman (Can now hold blocks, can only be set via `/pet modify`), and a few others.

Pets that can have their size changed (Example: Slime/MagmaCube/Phantom) can now have custom sizes added to their list of items (the ones viewed in the GUI), this can be done by simply copying one of the size items in the pets JSON file then change the values (`If the data is not formatted correctly or has an issue it will default to ?`)

***

### Commands
- Removed `/pet` opening the GUI instead i added a `/pet gui` command
- Added `/pet rename` I have added this so the rename GUI (if set)can be opened
- Added `/pet regenerate` this is a simply admin command to remake files (Example: Pet JSON files, items, inventory, ETC...)
- Added `/pet permissions` simply put this will generate a file located at `plugins/SimplePets/Generated Files/` and will list all the registered permissions (If an addon has a permission that they registered it will also show there)
- Updated `/pet debug` now checks for a lot more info (mostly due to the new additions), A `debug.json` is also generated when the plugin disables
- Added `/pet purchased` This command will allow anyone who has permission to this command to modify/list other players pets they might have purchased
- Added `/pet database` This command simply tells you the connection status, how much data is stored, and the type of database (SQLite or MySQL)

***

### Pet Renaming
In the past you could only rename a pet via CHAT or the ANVIL GUI (or if you were advanced the `/pet modify` command)

A total of 4 different ways to change your pets name were added, and those are CHAT, ANVIL, SIGN (Requires ProtocolLIB), and the command (`/pet rename <type> <name>`)

***

## Features Still Missing
- WorldBorder support (Will be made an addon)
- Pet Item Storage
- And a slew of config options have no actual use yet