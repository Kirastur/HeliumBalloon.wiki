# Overview
A Pet is a set of Balloons following a player. A pet is identified by its ordered list of templates.

# API functions
### findPersistentPetForPlayer
    public ConfigPet findPersistentPetForPlayer(OfflinePlayer offlinePlayer)
Check the persistent configuration if a player has assigned a pet. This function checks only the configuration, and the return value is regardless if the pet is currently summoned or not. If no pet is assigned, the return value is `null`.

### assignPersistentPet
    public boolean assignPersistentPet(OfflinePlayer offlinePlayer, String petName)
Assign a pet to the given player. The previous pet is removed. This function does not check permission. Please use "hasPetPermission" before. The return value is `true` if the assign was successfull, otherwise `false` (e.g. if there is no template with the given name).

### deassignPersistentPet
    public boolean deassignPersistentPet(OfflinePlayer offlinePlayer)
Remove a pet from the player. The return value is `true` if the deassign was successfull or the player has no pet assigned before. 

### hasPet
    public boolean hasPet(Player player)
Check if the player has currently a pet active. As pet is active if all of the following conditions are fulfilled:

* Player is valid and online
* Player is not dead
* Player is not in gamemode _Spectator_
* Player has a pet assigned
* Player stays in a world where at least one template for the pet is valid
* The Error-Score for summoning the pet is below the limit

### hasPetPermission
    public boolean hasPetPermission(Player player, String petName)
Check if the player has the permission for the given pet. The needed permission is "balloon.pet.`PetName`"

### getConfigPetsForPlayer
    public List<ConfigPet> getConfigPetsForPlayer(Player player)
Get a list of all pets the player has the permission for.

### getAllPets()
    public List<Pet> getAllPets()
Get a list of all pets from all ConfigSections.
