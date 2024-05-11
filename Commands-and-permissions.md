# Plugin commands and Permissions

## Proxy Commands
* /sshelp - Shows the plugin's usage.
* /ss (player) - Make an hack control to a player.
* /ssfinish (player) - Finish an hack control to a specific player.
* /ssinfo (player) - Shows player analytics (It will reset every reboot if you don't use MySQL).
* /sspect (server/finish) - Spectate current controls in the selected control server.
* /ssreload - Reloads the plugin (also reloads the bukkit side obly if you are in the control server).
* /ssdebug - Shows some informations about the plugin.

**Commands are in the aliases.yml (you can customize them).**

**Permissions are in the config.yml (you can customize them).**

## Bukkit Commands
* /setsuspectspawn - Set the spawnpoint of the suspect (teleport on join).
* /setadminspawn - Set the spawnpoint of the administrator (teleport on join).
* /setotherspawn - Set the spawnpoint of spectators and all other players (teleport on join).
* /spawn - Teleports to the correct spawn based on category (suspect, admin, other).

**Permissions are in the settings.yml (you can customize them).**