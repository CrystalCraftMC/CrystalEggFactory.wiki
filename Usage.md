# Usage

1. **/egg <_mob type_> <_amount_>**
    * Places the specified amount of the specified mob-type spawn-egg in your inventory
1. **/egglist**
    * Displays a list of all the spawn eggs, and the many mob-type attribute aliases they each contain
1. **/eggbanworld <_overworld|nether|end_> <_true|false_>**
    *  Disable or enable the use of all spawn eggs (by non-ops) in a specified world
1. **/eggban <_x1_> <_z1_> <_x2_> <_z2_> <_ID_Name_>**
    * Bans the use of all spawn-eggs between (x1, z1) through (x2, z2)
    * The ban <em>only</em> applies in the world (overworld / nether / end) where you execute the command
    * Assigning the banned area an ID_Name will enable you to easily manage multiple banned areas
1. **/eggunban <_ID_Name_>**
    * Will remove the banned area that shares the specified ID_Name
1. **/eggbanlist**
    * Shows whether spawn-eggs are currently banned or not banned in the overworld, nether, and end
    * Continues to display all currently banned areas, displaying the corresponding ID_Names, world, and pair of x/z coordinates
1. **/eggnerfall <_true|false_>**
    * If true, no eggs will be able to change spawners  
    * If false, it will only be CrystalEggs that can't change spawners.
1. **/eggperms <_player_name_> <_perm_type_> <_true|false_>**
    * Gives the player with the specified name certain permissions - or takes them away 
    * Note this command is case sensitive
1. **/eggperms <_player_name_>**
    * Checks what CrystalEggFactory permissions the said player has
    * Note this command is case sensitive
1. **/eggperms**
    * Lists all players with special CrystalEggFactory permissions and what permissions they have
    * Note this command is case sensitive
1. **/eggpermremove <_player_name_>**
    * Removes all special permissions from the specified player
    * Note this command is case sensitive
1. **/eggpermslist**
    * Lists all possible values of the <_perm_type_> argument in /eggperms, and what exactly it gives permission for


To learn more about permissions, visit the [permissions page] (https://github.com/CrystalCraftMC/CrystalEggFactory/wiki/Permissions)
