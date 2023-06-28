### /balloon gui
Open a GUI (Graphical User Interface) where the calling player can select a pet he wants to summon. The available Pets are restricted by permission. If the player has the "balloon.guinoparam" permission, he can also opens the GUI by simply entering "/balloon" without any parameters.

### /balloon assign _pet_
Assign a pet to the player who is calling this command. The pets are based on a template and are defined in the config.yml. You can only assign pets preconfigured there. The player needs the pet permission for the requested pet. The permission is only checked during the assign, not on every respawn. If the player already has a pet assigned, the former pet gets removed. If a player has a pet assiged, but the the pet definition gets deleted, the pet will fail silently. The assigment itself is not deleted, so if you restore the configuration lateron, the player will have the pet again.


### /balloon assignother _player_ _pet_
Assign a pet to the given player. Pet permissions are not checked.

### /balloon deassign
Remove the current pet from the player calling this command. If the player does not have a pet assined, nothing happens.

### /balloon deassignother _player_
Remove the current pet from the given player.

### /balloon check
Print the name of the pet the calling player is currently assigned with.

### /balloon checkother _player_
Print the name of the pet the given player is currently assigned with.

### /balloon list
List all pets the calling player has permission to use.

### /ballon listall
List all pets avail in the system regardless of their permission.

### /balloon info
Print various statictical infos.

### balloon reload
Reload the configuration and updates all current active pets, walls etc. If the new configuration contains a syntax error, the old configuration is farther used. Please remember the _placingDely_ in the config.

### /balloon purge
Remove players from the cache which has not logged in for a while.

### /balloon debugenable (2.0)
Enable the output of debugmessages to the console.

### /balloon debugdisable (2.0)
Disable the output of debugmessages to the console.

### /balloon debug _enable_|_disable_  (2.1)
Eable or disable the output of debugmessages to the console.

### /balloon dumpconfig (2.0)
Print the current configuration. Please see the API Java Code examples.

### /balloon dumpconfig _section_ _mode_ (2.1)
Print the current configuration of a section. Use the tabcompleter to select a section. The default section is called "HeliumBalloon". Set the mode to "compact" to get a machine-parsabe output. Use "readable" fo a larger human-readable output. See the [[DumpDemoForHeliumBalloon]] exapmle.

### /balloon help
Print all actions the caller is allowed to use.
