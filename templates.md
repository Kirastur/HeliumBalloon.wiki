A template defines a set of falling blocks and other objects which together are used for different purposes e.g. as a pet or a fake-wall. A template is identified by its name.

## template
A template contains the following entries:

### templates.(Name).rule
_Default: The rule which is marked as "default" (see [[rules]])_

Set the rule for this template.

### templates.(name).animal
_Default: No animal_

A template can contain a "living entity", e.g. a cat. Only one animal is allowed. For animal definitions see below.

### templates.(name).elements
_Default: No elements_

A template can contain a set of "Falling Blocks"", e.g. a stone. Only one element-set is allowed, but the set can contain more than one block. For element-set definitions see below.

### templates.(name).custom
Default: empty

A string usable for custom template extensions. Pleas see the API for more information.

## animals

### templates.(name).animal.type
_Default: CAT_

Define the EntityType, e.g. "CAT" or "EVOKER". Only Living Entities are allowed here. Please see the [Spigot API EntityType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) for a list of allowed values.

### templates.(name).animal.leash
_Default: false_

Define if the Living Entity should be bound with a leash to the player.

### templates.(name).animal.hidden
_Default: false_

Define if the Living Entity should be hidden (invisible). This is useful if you need a fake leash, because the leash of an entity is still visible even if you hide the entity itself.

### templates.(name).animal.x
### templates.(name).animal.y
### templates.(name).animal.z
_Default: 0.0_

Evety template has a central position. This central position is defined by the rule (distanceFromPlayer and angleFromPlayerDirection). But the pet can be positioned a bit outside the central position by defining the difference coordinates.

### templates.(name).animal.cattype
_Default: none_

If the animal is of EntityType "CAT" you can define a dedicated Cat Type here. If no CAT TYPE is given, Micecraft select a random type at spawn. Please see the [Spigot API Cat.Type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Cat.Type.html) for a list of allowed values.

### templates.(name).animal.color
_Default: none_

If the animal EntityType supports a DyeColor, you can define a color here. Please see [Spigot API DyeColor](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html) for a list of allowed values. Currently you can set only the CollorColor of a CAT with this option.

### templates.(name).animal.custom
Default: empty

A string usable for custom animal extensions. Pleas see the API for more information.

