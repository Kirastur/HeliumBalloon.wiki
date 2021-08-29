# Overview
A template can contain one animal. An animal is a "Living Entity" and is identified by its EntityType.

# Parameters in the section "templates.(name).animal"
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

Every template has a central position. This central position is defined by the rule (_distanceFromPlayer_ and _angleFromPlayerDirection_). But the animal can be positioned a bit outside the central position by defining the difference coordinates here.

### templates.(name).animal.cattype
_Default: none_

If the animal is of EntityType "CAT" you can define a dedicated Cat Type here. If no _Cat.Type_ is given, Minecraft select a random type at spawn. Please see the [Spigot API Cat.Type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Cat.Type.html) for a list of allowed values.

### templates.(name).animal.color
_Default: none_

If the animal EntityType supports a DyeColor, you can define a color here. Please see the [Spigot API DyeColor](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html) for a list of allowed values. Currently you can set only the CollarColor of a CAT with this option.

### templates.(name).animal.custom
_Default: empty_

A string usable for custom animal extensions. Pleas see the API for more information.

