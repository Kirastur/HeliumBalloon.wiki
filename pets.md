# Pets
Pets are a set of objects following a player. The objects are declared in the template the pet is referencing to. Furthermore a pet has a Title and a Description which are used in the GUI where the player can select a pet from the list with all pets he is allowed to use.

To limit the pets a player can use, a player can only use a pet he has the "balloon.pet.<PetName>" for. The permission is checked:

* If the player uses the "/balloon assign" command select a pets for himself
* If the player uses the "/ballon list" command to get a list of pets he is allowed to use
* If he opens a Standard GUI to get a list of pets he can summon from there

The permissions are not checked
* If an OP or API-call assigns him a pet with "/balloon assignother"
* If another plugin generates a Custom GUI which contains pets he has not the permission for, and the player clicks on these pets.