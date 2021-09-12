### /balloon gui
Open a GUI (Graphical User Interface) where the calling player can select a template he want to use as a pet.

### /balloon assign _template_
Assign a pet to the player calling this command. The pet is identified by its template. Templates are defined in the config.yml. You can only assign existing templates. The player needs the template permission for the requested template. The permission is only checked during the assign, not on every respawn. If the player already has a pet assigned, the former pet gets removed. If a player has a pet assiged, but the the template gets deleted, the pet will fail silently. The assigment itself is not deleted, so if you add the template lateron, the player will have the pet again.


### /balloon assignother _player_ _template_
Assign a pet to the given player. Template permissions are not checked.

### /balloon deassign
Remove the current pet from the player calling this command. If the player does not have a pet assined, nothing happens.

### /balloon deassignother _player_
Remove the current pet from the given player.

### /balloon check
Print the name of the pet resp. template the calling player is currently assigned with.

### /balloon checkother _player_
Print the name of the pet resp. template the given player is currently assigned with.

### /balloon list
List all pets resp. templates the calling player has permission to use.

### /ballon listall
List all pets resp. templates avail in the system regardless of their permission.

### /balloon info
Print various statictical infos.

### /balloon worlds
List all worlds where pets are allowed.

### balloon reload
Reload the configuration and updates all current active pets, walls etc. If the new configuration contains a syntax error, the old configuration is farther used.

### /balloon purge
Remove players from the cache which has not logged in for a while.

### /balloon debugenable
Enable the output of debugmessages to the console.

### /balloon debugdisable
Disable the output of debugmessages to the console.

### /balloon help
Print all actions the caller is allowed to use.
