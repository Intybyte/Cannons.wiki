# Permissions

This section will contain basics permissions about the plugins, if you want to define custom permissions for you cannons designs, you have to look into [Cannon Design](https://github.com/Intybyte/Cannons/wiki/Cannon-Design).

---

**Permission**: `cannons.*`<br>
**Description**: Gives permissions for loading, adjusting, firing and recall help with cannons<br>
**Includes**:<br>

* `cannons.player.*`<br>
* `cannons.admin.*`<br>
* `cannons.projectiles.*`<br>
  **Default**: False

---

**Permission**: `cannons.player.*`<br>
**Description**: Gives single permissions for loading, adjusting, firing and recall help with cannons<br>
**Includes**:<br>

* `cannons.player.command`<br>
* `cannons.player.rename`<br>
* `cannons.player.build`<br>
* `cannons.player.dismantle`<br>
* `cannons.player.load`<br>
* `cannons.player.adjust`<br>
* `cannons.player.fire`<br>
* `cannons.player.autoaim`<br>
* `cannons.player.observer`<br>
* `cannons.player.info`<br>
* `cannons.player.tracking`<br>
* `cannons.player.autoreload`<br>
* `cannons.player.thermometer`<br>
* `cannons.player.ramrod`<br>
* `cannons.player.whitelist`<br>
* `cannons.player.help`<br>
* `cannons.player.reset`<br>
* `cannons.player.redstone`<br>
* `cannons.player.list`<br>
* `cannons.player.target`<br>
* `cannons.player.claim`<br>
  **Default**: Op

---

**Permission**: `cannons.player.command`<br>
**Description**: Allows a player to use the help commands<br>
**Default**: True

---

**Permission**: `cannons.player.help`<br>
**Description**: Allows a player to request help with a cannon<br>
**Default**: True

---

**Permission**: `cannons.player.rename`<br>
**Description**: Allows the player to give his cannons better names<br>
**Default**: False

---

**Permission**: `cannons.player.build`<br>
**Description**: Allows a player to build a cannon<br>
**Default**: False

---

**Permission**: `cannons.player.dismantle`<br>
**Description**: Allows a player to deconstruct a cannon when he is the owner<br>
**Default**: False

---

**Permission**: `cannons.player.redstone`<br>
**Description**: Allows a player to use redstone with a cannon<br>
**Default**: False

---

**Permission**: `cannons.player.load`<br>
**Description**: Allows a player to load a cannon<br>
**Default**: False

---

**Permission**: `cannons.player.fire`<br>
**Description**: Allows a player to fire a cannon<br>
**Default**: False

---

**Permission**: `cannons.player.adjust`<br>
**Description**: Allows a player to adjust a cannon<br>
**Default**: False

---

**Permission**: `cannons.player.autoaim`<br>
**Description**: Allows a player to autoaim with a cannon<br>
**Default**: False

---

**Permission**: `cannons.player.tracking`<br>
**Description**: Allows tracking of entities<br>
**Default**: False

---

**Permission**: `cannons.player.observer`<br>
**Description**: Allows a player to see the impact prediction for selected cannons<br>
**Default**: False

---

**Permission**: `cannons.player.info`<br>
**Description**: Allows a player to get information about the cannon<br>
**Default**: False

---

**Permission**: `cannons.player.thermometer`<br>
**Description**: Allows a player to measure the temperature of a cannon with the thermometer item<br>
**Default**: False

---

**Permission**: `cannons.player.ramrod`<br>
**Description**: Allows a player to use the ramrod tool<br>
**Default**: False

---

**Permission**: `cannons.player.whitelist`<br>
**Description**: Allows a player to add/remove players from a cannon whitelist<br>
**Default**: False

---

**Permission**: `cannons.player.autoreload`<br>
**Description**: Allows a player to use autoreload on a cannon<br>
**Default**: False

---

**Permission**: `cannons.player.reset`<br>
**Description**: Allows a player to delete all of his built cannons<br>
**Default**: False

---

**Permission**: `cannons.player.list`<br>
**Description**: Allows a player to request a list of all his cannons<br>
**Default**: False

---

**Permission**: `cannons.player.target`<br>
**Description**: Allows an owner to change the target mode of a sentry<br>
**Default**: False

---

**Permission**: `cannons.player.claim`<br>
**Description**: Allows a player to claim cannons in the vicinity<br>
**Default**: False

---

**Permission**: `cannons.projectile.*`<br>
**Description**: Gives all permissions for projectiles<br>
**Includes**:<br>

* `cannons.projectile.default`<br>
  **Default**: Op

---

**Permission**: `cannons.projectile.default`<br>
**Description**: Allows a player to use default projectiles<br>
**Default**: False

---

**Permission**: `cannons.limit.*`<br>
**Description**: Resets limits<br>
**Includes**:<br>

* `cannons.limit.limitA`<br>
* `cannons.limit.limitB`<br>
  **Default**: False

---

**Permission**: `cannons.limit.limitA`<br>
**Description**: Maximum amount of cannons a player can build<br>
**Default**: False

---

**Permission**: `cannons.limit.limitB`<br>
**Description**: Maximum amount of cannons a player can build<br>
**Default**: False

---

**Permission**: `cannons.admin.*`<br>
**Description**: Gives all admin rights<br>
**Includes**:<br>

* `cannons.admin.reload`<br>
* `cannons.admin.reset`<br>
* `cannons.admin.list`<br>
* `cannons.admin.create`<br>
* `cannons.admin.dismantle`<br>
* `cannons.admin.permissions`<br>
* `cannons.admin.give`<br>
* `cannons.admin.notarget`<br>
* `cannons.admin.blockdata`<br>
  **Default**: Op

---

**Permission**: `cannons.admin.reload`<br>
**Description**: Allows an admin to reload the config<br>
**Default**: Op

---

**Permission**: `cannons.admin.reset`<br>
**Description**: Allows an admin to delete all cannons of a player in the database<br>
**Default**: Op

---

**Permission**: `cannons.admin.list`<br>
**Description**: Allows an admin to list all cannons of a player<br>
**Default**: Op

---

**Permission**: `cannons.admin.create`<br>
**Description**: Allows an admin to create a cannon just with the design file name<br>
**Default**: Op

---

**Permission**: `cannons.admin.dismantle`<br>
**Description**: Allows deconstructing a cannon without being its owner<br>
**Default**: Op

---

**Permission**: `cannons.admin.permissions`<br>
**Description**: Allows an admin to list all default permissions for a player<br>
**Default**: Op

---

**Permission**: `cannons.admin.give`<br>
**Description**: Allows an admin to give projectiles<br>
**Default**: Op

---

**Permission**: `cannons.admin.notarget`<br>
**Description**: Prevents the player from being targeted by sentry cannons<br>
**Default**: False

---

**Permission**: `cannons.admin.blockdata`<br>
**Description**: Shows information about the blockdata<br>
**Default**: Op