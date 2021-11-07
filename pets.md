# Overview
Pets are a set of objects following a player. The objects are declared in the template the pet is referencing to. Furthermore a pet has a Title and a Description which are used in the GUI where the player can select a pet from the list with all pets he is allowed to use.

To limit the pets a player can use, a player can only summon a pet he has the "balloon.pet._**PetName**_" permission for. The permission is checked:

* If the player uses the "/balloon assign _PetName_" command to select a pet for himself
* If the player uses the "/ballon list" command to get a list of pets he is allowed to use
* If the player opens a Standard GUI to get a list of pets he can summon from there ("/baloon gui")

The permissions are not checked

* If an OP or API-call assigns him a pet with "/balloon assignother"
* If another plugin generates a Custom GUI which contains pets he has not the permission for, and the player clicks on these pets.

# Parameters in the section "pets"
The section "pets" contains an unordered list of pets, identified by their PetName:

## Parameters in the section "pets.(PetName)"
### templates
_This parameter is mandantory._

Define the template for the pet (see [[templates]]). The template also limits the worlds where the pet can be used. You can use multiple templates separated by spaces. When a pet is summoned or reloaded, the system searchs the templates from left to right for the first templates which fitts to the world the player is currently in. 

### title
Define the title of the pet. The title is displayed as top line in the tooltip of the pet's GUI item, when you move the mouse over the item.

### description
Define the lore of the pet. The lore is displayed in the pet's GUI item as second line in the tooltip.

### icon
Define the icon which is displayed in the GUI for this pet. For a list of valied values, please see the [Spigot API Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).

**Hint:** For _title_ and _description_ you can use multilanguage text. Please see [[multilanguage]] for more infomation.
