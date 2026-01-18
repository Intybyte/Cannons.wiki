# Permissions

This section will contain basics permissions about the plugins, if you want to define custom permissions for you cannons designs, you have to look into [Cannon Design](https://github.com/Intybyte/Cannons/wiki/Cannon-Design).

These are the permissions with a brief description:

WIP

# Commands

---

**Command**: `/cannons help` <br/>
**Permission:** `cannons.player.command` <br/>
**Description:** Displays the Cannons plugin help text to the player, showing available commands and basic usage information. <br/>

---

**Command**: `/cannons wiki` <br/>
**Permission:** None <br/>
**Description:** Sends the player a message containing the Cannons wiki or documentation link for learning more about the plugin features and mechanics. <br/>

---

**Command**: `/cannons reload` <br/>
**Permission:** `cannons.admin.reload` <br/>
**Description:** Reloads the Cannons configuration and all related data, including projectile definitions, cannon designs, projectiles, active cannons, and language files, without requiring a server restart. <br/>

---

**Command**: `/cannons save` <br/>
**Permission:** `cannons.admin.reload` <br/>
**Description:** Saves all existing cannons to the database immediately. <br/>

---

**Command**: `/cannons load` <br/>
**Permission:** `cannons.admin.reload` <br/>
**Description:** Loads all cannons from the database and restores them into memory, making previously saved cannons active again. <br/>

---

**Command**: `/cannons reset [all|all_players|PLAYER]` <br/>
**Permission:** `cannons.admin.reset` <br/>
**Description:** Deletes cannons based on the argument provided. Use `all` or `all_players` to remove all cannons on the server, or specify a player name to remove only that player’s cannons. <br/>

---

**Command**: `/cannons list [PLAYER]` <br/>
**Permission:** `cannons.admin.list` <br/>
**Description:** Lists cannons registered on the server. When a player name is provided, only that player’s cannons are shown; otherwise, all cannons are listed with owner and location information. <br/>

---

**Command**: `/cannons create [DESIGN]` <br/>
**Permission:** `cannons.admin.create` <br/>
**Description:** Creates and previews a cannon using the specified design at the player’s current location. <br/>

---

**Command**: `/cannons give [PROJECTILE] <amount>` <br/>
**Permission:** `cannons.admin.give` <br/>
**Description:** Gives the player a specified amount of cannon projectiles. If no amount is provided, one projectile is given by default. <br/>

---

**Command**: `/cannons permissions [PLAYER]` <br/>
**Permission:** `cannons.admin.permissions` <br/>
**Description:** Displays Cannons-related permissions for a player. If no player is specified, the command shows the sender’s own permissions. <br/>

---

**Command**: `/cannons build` <br/>
**Permission:** `cannons.player.command` <br/>
**Description:** Displays help information explaining how to build cannons and the requirements needed to construct them. <br/>

---

**Command**: `/cannons fire` <br/>
**Permission:** `cannons.player.command` <br/>
**Description:** Displays help information describing how to load, aim, and fire cannons. <br/>

---

**Command**: `/cannons adjust` <br/>
**Permission:** `cannons.player.command` <br/>
**Description:** Displays help information about adjusting cannon settings such as angle, direction, and aiming behavior. <br/>

---

**Command**: `/cannons commands` <br/>
**Permission:** `cannons.player.command` <br/>
**Description:** Displays a list of all available Cannons commands the player can use. <br/>

---

**Command**: `/cannons imitate [true|enable|false|disable]` <br/>
**Permission:** `cannons.player.command` <br/>
**Description:** Enables, disables, or toggles imitated aiming for the player. When enabled, the cannon will imitate the player’s aiming direction if the feature is allowed by the configuration. <br/>

---

**Command**: `/cannons buy` <br/>
**Permission:** `cannons.player.build` <br/>
**Description:** Toggles cannon buying mode, allowing the player to select and purchase a cannon if buying is enabled on the server. <br/>

---

**Command**: `/cannons rename <OLD_NAME> <NEW_NAME>` <br/>
**Permission:** `cannons.player.rename` <br/>
**Description:** Renames an existing cannon from the old name to a new one. The cannon must exist and the player must have permission to rename it. <br/>

---

**Command**: `/cannons observer [off|disable|CANNON_NAME]` <br/>
**Permission:** `cannons.player.observer` <br/>
**Description:** Enables or disables observer mode for cannons. The player can observe a specific cannon, disable observing entirely, or toggle cannon selection mode to choose a cannon to observe. <br/>

---

**Command**: `/cannons whitelist` <br/>
**Permission:** `cannons.player.whitelist` <br/>
**Description:** Displays usage information for managing the cannon whitelist, allowing the owner to add or remove players who can interact with their cannons. <br/>

---

**Command**: `/cannons whitelist add <PLAYER>` <br/>
**Permission:** `cannons.player.whitelist` <br/>
**Description:** Adds the specified player to a cannon’s whitelist, allowing them to interact with the selected cannon. <br/>

---

**Command**: `/cannons whitelist remove <PLAYER>` <br/>
**Permission:** `cannons.player.whitelist` <br/>
**Description:** Removes the specified player from a cannon’s whitelist, preventing them from interacting with the selected cannon. <br/>

---

**Command**: `/cannons target [mob|player|cannon|other] <true|false> <range>` <br/>
**Permission:** `cannons.player.target` <br/>
**Description:** Configures automatic targeting behavior for cannons. The player can select the target type, enable or disable targeting, and optionally apply the selection to cannons within a specified range. <br/>

---

**Command**: `/cannons info` <br/>
**Permission:** `cannons.player.info` <br/>
**Description:** Enables cannon info mode, allowing the player to select a cannon and view detailed information about it. <br/>

---

**Command**: `/cannons dismantle` <br/>
**Permission:** `cannons.player.dismantle` or `cannons.admin.dismantle` <br/>
**Description:** Toggles dismantle mode, allowing the player to select and dismantle a cannon. Admins may dismantle cannons regardless of ownership. <br/>

---

**Command**: `/cannons listme` <br/>
**Permission:** `cannons.player.list` <br/>
**Description:** Displays a list of all cannons owned by the player, including their names, designs, and locations, and shows how many additional cannons the player is allowed to build. <br/>

---

**Command**: `/cannons resetme` <br/>
**Permission:** `cannons.player.reset` <br/>
**Description:** Deletes all cannons owned by the executing player and resets their cannon data. <br/>

---

**Command**: `/cannons blockdata` <br/>
**Permission:** `cannons.player.blockdata` <br/>
**Description:** Toggles block data mode, allowing the player to select a cannon block and view its internal block data information. <br/>

---

**Command**: `/cannons claim [size]` <br/>
**Permission:** `cannons.player.claim` <br/>
**Description:** Claims unowned cannons within the specified radius around the player and assigns ownership to the player. The default search size is 20 blocks. <br/>

---

**Command**: `/cannons resetarea [size]` <br/>
**Permission:** `cannons.admin.reload` <br/>
**Description:** Deletes all cannons within the specified radius around the player. This permanently removes nearby cannons from the database. <br/>

---

**Command**: `/cannons dismantleArea [size]` <br/>
**Permission:** `cannons.admin.reload` <br/>
**Description:** Dismantles all cannons within the specified radius around the player, returning blocks or items as if dismantled normally. <br/>

---

**Command**: `/cannons scanArea [size]` <br/>
**Permission:** `cannons.admin.reload` <br/>
**Description:** Scans the specified area around the player and reports how many cannons are found within the given radius. <br/>

---

**Command**: `/cannons itemInfo` <br/>
**Permission:** `cannons.admin.reload` <br/>
**Description:** Displays a configuration-ready string for the item held in the player’s main hand, intended for use when defining custom items in the Cannons configuration. (deprecated for now, might need fixing) <br/>

---

**Command**: `/cannons version` <br/>
**Permission:** None <br/>
**Description:** Displays the currently running Cannons plugin version along with the plugin authors. <br/>

---