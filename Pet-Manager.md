# Overview
A Pet is a set of Balloons following a player. A pet is identified by its template.

# API functions
### findTemplateForPlayer
    public ConfigTemplate findTemplateForPlayer(OfflinePlayer offlinePlayer)
Check the persistent configuration if a player has assigned a pet. This function checks only the configuration, and the return value is regardless if the pet is currently summoned or not. If no pet is assigned, the return value is `null`.

### assign
    public boolean assign(OfflinePlayer offlinePlayer, String templateName)
Assign a pet to the given player. The previous pet is removed. This function does not check permission. Please use "hasTemplatePermission" before. The return value is `true` if the assign was successfull, otherwise `false` (e.g. if there is no template with the given name).

### deassign
    public boolean deassign(OfflinePlayer offlinePlayer)
Remove a pet from the player. The return value is `true` if the deassign was successfull or the player has no pet assigned before. 

### hasPet
    public boolean hasPet(Player player)
Check if the player has currently a pet active. As pet is active if all of the following conditions are fulfilled:

* Player is valid and online
* Player is not dead
* Player is not in gamemode _Spectator_
* Player stays in one of the allowed worlds
* Player has a pet (template) assigned
* The Error-Score for summoning the pet is below the limit

### hasTemplatePermission
    public boolean hasTemplatePermission(Player player, String templateName)
Check if the player has the permission for the given template. The needed permission is "balloon.template.`templateName`"
