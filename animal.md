# Overview
A template can contain one animal. An animal is a "Living Entity" and is identified by its EntityType.

# Parameters in the section "templates.(TemplateName).animal"
## Fixed Entries
These entries are avail and allowed for all kind of entities.
### type
_Default: CAT_

Define the EntityType, e.g. "CAT" or "EVOKER". Only Living Entities are allowed here. Please see the [Spigot API EntityType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) for a list of allowed values.

### leash
_Default: false_

Define if the Living Entity should be bound with a leash to the player.

### hidden
_Default: false_

Define if the Living Entity should be hidden (invisible). This is useful if you need a fake leash, because the leash of an entity is still visible even if you hide the entity itself.

### x, y and z
_Default:_

    x: 0.0
    y: 0.0
    z: 0.0

Every template has a central position. This central position is defined by the rule (_distanceFromPlayer_ and _angleFromPlayerDirection_). But the animal can be positioned a bit outside the central position by defining the difference coordinates here.

### custom
_Default: empty_

A string usable for custom animal extensions. Pleas see the API for more information.

## Entity-Type specific Parameters
For some animals, you can define a color, style or variant. If they are not specified, in most cases Minecraft selects a random value at spawn. But you can specify it here so that the spawned animal will always look the same. If a special customization is not visible, please check your Resource-Pack, some packs do not have different models for all possible styles or variants.

### cattype
Valid for: CAT
Possible values: [Spigot API Cat.Type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Cat.Type.html)

### collarColor
Valid for: CAT, WOLF
Possible values: [Spigot API DyeColor](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/DyeColor.html)
_Note: Depending on the Resource-Pack the collar will not be painted_

### foxType
Valif for: FOX
Possible values: 
	HORSECOLOR ("horseColor"),
	HORSESTYLE ("horseStyle"),
	LLAMACOLOR ("llamaColor"),
	MUSHROOMCOWVARIANT ("mushroomCowVariant"),
	PANDAMAINGENE ("pandaMainGene"),
	PANDAHIDDENGENE ("pandaHiddenGene"),
	PARROTVARIANT ("parrotVariant"),
	RABBITTYPE ("rabbitType"),
	SHEEPCOLOR ("sheepColor"),
	TROPICALFISHBODYCOLOR ("tropicalFishBodyColor"),
	TROPICALFISHPATTERNCOLOR ("tropicalFishPatternColor"),
	TROPICALFISHPATTERN ("tropicalFishPattern"),



### color
_Default: none_

If the animal EntityType supports a DyeColor, you can define a color here. Please see the [Spigot API DyeColor](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html) for a list of allowed values. Currently you can set only the CollarColor of a CAT with this option.


