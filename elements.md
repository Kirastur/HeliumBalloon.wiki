A template can contain elements. For example a template consists of a lantern and a chain mounted at the bottom of the lantern. An element is represented by one "Falling Block". Every element is identified by its name. The name must be unique across the template.

### templates.(TemplateName).elements.(ElementName).material
_Default: STONE_

Define the Material for the Block. You cannot use AIR here. Please see the [Spigot API Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for a list of valid values.

### templates.(TemplateName).elements.(ElementName).half
_Default: none_

If the material implements the _Bisected_ interface (e.g. Doors), you can define if the current block shoud be the top half or the bottom half. Please see the [Spigot API Bisected.Half](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/data/Bisected.Half.html) for a list of allowed values.

### templates.(TemplateName).elements.(ElementName).slab
_Default: none_

If the material implements the _Slap_ interface (e.g. a wooden slab or stone slab), you can define if the slab shoud occupy the top, the bottom or the complete block. Please see the [Spigot API Slab.Type](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/data/type/Slab.Type.html) for a list of allowed values.

### templates.(TemplateName).elements.(ElementName).face
_Default: none_

If the material implements the _Directional_ interface (e.g. stairs or doors), you can define the face of the block. Please see the [Spigot API Blockface](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/BlockFace.html) for a list of allowed values.

### templates.(TemplateName).elements.(ElementName).x
### templates.(TemplateName).elements.(ElementName).y
### templates.(TemplateName).elements.(ElementName).z
_Default: 0.0_

Every template has a central position. This central position is defined by the rule (_distanceFromPlayer_ and _angleFromPlayerDirection_). But the element can be positioned a bit outside the central position by defining the difference coordinates here.

### templates.(TemplateName).elements.(ElementName).custom
_Default: empty_

A string usable for custom element extensions. Pleas see the API for more information.
