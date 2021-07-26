## Commands and their permissions

### kitpvp-admin
  * Allows administering kits
  * `solar.kitpvp.command.admin`
  * reload, createkit, deletekit
  * > /kitpvp-admin <reload|createkit|deletekit>

### kitgui
  * Opens the kit selection GUI
  * `solar.kitpvp.commmand.kitgui`
  * The GUI is not yet implemented, so there's no use in granting the permission. For now, you should use another plugin which has the ability to show a GUI where each item causes a command to be run.

### selectkit
  * Selects a kit if the player has the ability to use it
  * `solar.kitpvp.command.selectkit`
  * > /selectkit <kit>

### bounty
  * Place and view bounties
  * `solar.kitpvp.command.bounty`
  * > /bounty <add|view> <player>

### stats
  * View own or another player's stats
  * `solar.kitpvp.command.stats`
  * > /stats [player]

## Other Permissions

* `solar.kitpvp.kit.<kit_name>.forceownership` - Permission to use a kit despite whether the player is considered to own it.