## Command-based permissions
Command-based permissions are needed to execute a specific command. Per default normal players can only control their own pet, while OPs can assign pets to other players.

`balloon.command.gui`: Can execute /balloon gui

`balloon.command.assign`: Can execute /balloon assign <Template>

`balloon.command.assignother`: Can execute /balloon assignother <Player> <Template>

`balloon.command.deassign`: Can execute /balloon deassign

`balloon.command.deassignother`: Can execute /balloon deassignother <Player>

`balloon.command.check`: Can execute /balloon check

`balloon.command.checkother`: Can execute /balloon checkpther <Player>

`balloon.command.list`: Can execute /balloon list

`balloon.command.listall`: Can execute /balloon listall

`balloon.command.info`: Can execute /balloon info

`balloon.command.reload`: Can execute /balloon reload

`balloon.command.purge`: Can execute /balloon porte

`balloon.command.debugenable`: Can execute /balloon debugenable

`balloon.command.debugdisable`: Can execute /balloon debugdisable

`balloon.command.dumpconfig`: Can execute /balloon debugconfig

`balloon.command.help`: Can execute /balloon help

## Pet-based permissions
To have access to a specific pet, the player does also need a permission dedicated to this pet. The name of the permission is derived from the pet's name „balloon.pet._PetName_“. E.g. if you have a pet called „demo“, the permissionname is „balloon.pet.demo“.

Or you can use `balloon.pet.*` to grant the player access to all templates.

The permission system does only check if the _assign_ is called by the GUI or the `/balloon assign` command. Is does not care if the pet is assigned by any of the APIs.

## Other permissions
### balloon.guinoparam
If the player has this permission, and enters "/balloon" without any parameters, it will opens the GUI. For example, you want to hide all actions from the player, but only let the player to open the GUI using "/balloon" you can use the following commands (using LuckPerms in this example)

    lp user Kirastur permission set balloon.command
    lp user Kirastur permission set balloon.command.* false
    lp user Kirastur permission set balloon.guinoparam
