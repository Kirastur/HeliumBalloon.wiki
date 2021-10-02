# Overview
A template can contain one Living Entity. The Entity and is identified by its EntityType.

**Important: Before HeliumBalloon Version 1.5 this section was named _animal_, but with the introduction of villager propertries we renamed this to _living_. Please update your config if you are migrating from an older version of HeliumBalloon**

# Parameters in the section "templates.(TemplateName).living"
## Fixed Entries
These entries are avail and allowed for all kind of entities.
### type
_Default: CAT_

Define the EntityType, e.g. "CAT" or "EVOKER". Only Living Entities are allowed here. Please see the [Spigot API EntityType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) for a list of allowed values.

### leash
_Default: false_

Define if the Living Entity should be bound with a leash to the player.

_Note: You cannot set a leash to a villager, because they are friends._

### hidden
_Default: false_

Define if the Living Entity should be hidden (invisible). This is useful if you need a fake leash, because the leash of an entity is still visible even if you hide the entity itself.

### tamed
_Default: false_

Define if the Living Entity should me marked as tamed. If set to _true_, the player is also set as owner. This is needeed for some visual effects e.g. for the collar of cats and wolfs.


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

### catType
_Valid for: CAT_

Possible values: See [Spigot API Cat.Type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Cat.Type.html)

### collarColor
_Valid for: CAT, WOLF_

Possible values: See [Spigot API DyeColor](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/DyeColor.html)

_Note: To display the collar, you must set "tamed" to true_.

### foxType
_Valid for: FOX_

Possible values: See [Spigot API Fox.Type](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Fox.Type.html)

### horseColor
_Valid for: HORSE_

Possible values: See [Spigot API Horse.Color](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Horse.Color.html)

### horseStyle
_Valid for: HORSE_

Possible values: See [Spigot API Horse.Style](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Horse.Style.html)

### llamaColor
_Valid for: LLAMA_

Possible values: See [Spigot API Llama.Color](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Llama.Color.html)

### mushroomCowVariant
_Valid for: MUSHROOM_COW_

Possible values: See [Spigot API MushroomCow.Variant](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/MushroomCow.Variant.html)

### pandaMainGene
_Valid for: PANDA_

Possible values: See [Spigot API Panda.Gene](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Panda.Gene.html)

### pandaHiddenGene
_Valid for: PANDA_

Possible values: See [Spigot API Panda.Gene](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Panda.Gene.html)

_To get a rare brown panda, you must set both genes to BROWN._

### parrotVariant
_Valid for: PARROT_

Possible values: See [Spigot API Parrot.Variant](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Parrot.Variant.html)

### rabbitType
_Valid for: RABBIT_

Possible values: See [Spigot API Rabbit.Type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Parrot.Variant.html)

_Note: We have tamed THE_KILLER_BUNNY, so you can use it as well._

### sheepColor
_Valid for: SHEEP_

Possible values: See [Spigot API DyeColor](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/DyeColor.html)

_Note: The Color is bound to "Colorable", not to "Sheep", but HeliumBalloon tests only for "Sheep"._

### tropicalFishBodyColor
_Valid for: TROPICAL_FISH_

Possible values: See [Spigot API DyeColor](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/DyeColor.html)

### tropicalFishPatternColor
_Valid for: TROPICAL_FISH_

Possible values: See [Spigot API DyeColor](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/DyeColor.html)

### tropicalFishPattern
_Valid for: TROPICAL_FISH_

Possible values: See [Spigot API TropicalFish.Pattern](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/TropicalFish.Pattern.html)

### villagerType
_Valid for: Villager_

The clothing of the Villager depends on the region he lives in, e.g. a Snow-Villager looks like an Inuit or a Desert-Villar like a Bedouin. Please see [Spigot API Villager.Type](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Villager.Type.html) for al list of possible values.

### villagerProfession
_Valid for: Villager_

The profession (job) of the Villager is represented by the clothes he is wearing. Please see [Spigot API Villager.Profession](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Villager.Profession.html) for a list of possible valuies.

### villagerLevel
_Valid for: Villager_

The level of the Villager is the rank he holds in his profession. His clothes vary a little with his level. Valid values are 1-5.

# Example
The following example repesents a cat staying on a red carped:

    templates:
        demo4:
            living:
                type: CAT
                cattype: CALICO
                collarColor: BLUE
                tamed: true
            elements:
                floor:
                    material: RED_CARPET
                    y: -0.06
