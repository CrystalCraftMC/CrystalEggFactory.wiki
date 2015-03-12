# Permissions
By default, all commands listed in this plugin are **only accessible by operators**.

Operators are also able to use any spawn egg to change spawners, and are not subject to egg-banned worlds or regions.

Permissions in this plugin are all handled by in-game commands, the commands to alter permissions can be found at the [usage page] (https://github.com/CrystalCraftMC/CrystalEggFactory/wiki/Usage)

There are several different permissions that can be assigned to as many, or as few players as you'd like.  Here is a list of the permissions that can be assigned (note, the names & aliases are also valid values of the <_perm_type_> argument):

1. **HasFullPerms <sub>aka</sub> All <sub>aka</sub> Full <sub>aka</sub> FullPerms**
    * Provides all permissions listed below unto the Player
1. **CanEgg <sub>aka</sub> SummonEgg <sub>aka</sub> Summon**
    * Gives permission to use the /egg command to summon CrystalEggs, and the /egglist command
1. **CanBan <sub>aka</sub> Ban**
    *  Gives permission to use /eggban, /eggunban, /eggbanworld, and /eggbanlist commands
1. **NoNerf <sub>aka</sub> SpawnerFreedom**
    * Enables one to use nerfed eggs to change spawners in non-banned areas
1. **CanThrowInBan <sub>aka</sub> Throw <sub>aka</sub> ctib**
    * Will enable one to throw spawn eggs in banned areas
1. **CanPerms <sub>aka</sub> EggPerms <sub>aka</sub> Perms**
    * Will enable one to have access to permission commands, such as: /eggperms, /eggperms<_player_>,
    * /eggperms<_player_><_perm_type_><_true|false_>, /eggpermslist, /eggpermremove