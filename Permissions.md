There are two types of permission: Command-based and template-based.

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

`balloon.command.worlds`: Can execute /balloon worlds

`balloon.command.reload`: Can execute /balloon reload

`balloon.command.purge`: Can execute /balloon porte

`balloon.command.debugenable`: Can execute /balloon debugenable

`balloon.command.debugdisable`: Can execute /balloon debugdisable

`balloon.command.help`: Can execute /balloon help

To have access to a specific template  the player does also need a permission dedicated to this template. The name of the permission is derived from the template name „balloon.template._TemplateName_“. E.g. if you have a template called „demo“, the permissionname is „balloon.template.demo“.

Or you can use `balloon.template.*` to grant the player access to all templates.


The permission system does only check if the assign is called by the GUI or the `/balloon assign` command. Is does not care if the template is assigned by any of the APIs.