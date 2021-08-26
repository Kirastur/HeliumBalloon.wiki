### /balloon assign _template_
Assign a pet to the player calling this command. The pet is identified by its template. Templates are defined in the config.yml. The player needs the template permission for the requested template. If the player already has a pet assigned, the former pet gets removed.

### /balloon assignother _player_ _template_
Assign a pet to the given player. Tenplate permissions are not checked.

### /balloon deassign
Removes the current pet from the player calling this command. If the player does not have a pet assined, nothing happens.

### /balloon deassignother _player_
      balloon.command.check: true
      balloon.command.checkother: true
      balloon.command.list: true
      balloon.command.listall: true
      balloon.command.info: true
      balloon.command.worlds: true
      balloon.command.reload: true
      balloon.command.purge: true
      balloon.command.gui: true
      balloon.command.help: true
      balloon.command.debugenable: true
      balloon.command.debugdisable: true
