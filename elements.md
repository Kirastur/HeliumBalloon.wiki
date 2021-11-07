# Overview
A template can contain elements. For example a template consists of a lantern and a chain mounted at the bottom of the lantern, and each of them is an element. An element is represented by one "Falling Block". Every element is identified by its name. The name must be unique across the template.

# Parameters in section "templates.(TemplateName).elements"
The section "elements" contains an unordered list of elements, identified by their ElemnentName:

# Parameters in section "... elements.(ElementName)"

## Fixed Entries
These entries are avail and allowed for all kind of Falling Blocks.

### material
_Default: STONE_

Define the Material for the Block. You cannot use AIR here. Please see the [Spigot API Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for a list of valid values.

### x, y, z
_Default:_

    x: 0.0
    y: 0.0
    z: 0.0

Every template has a central position. This central position is defined by the rule (_distanceFromPlayer_ and _angleFromPlayerDirection_). But the element can be positioned a bit outside the central position by defining the difference coordinates here.

### custom
_Default: empty_

A string usable for custom element extensions. Pleas see the API for more information.

## Block specific Parameters
For some Falling Blocks, you can define a direction, type or shape. If they are not specified, in most cases Minecraft selects a default value at spawn. But you can specify it here so that the spawned Bloks look like more what you want. You can have a look at [PaperPC Materials](https://papermc.io/javadocs/paper/1.17/org/bukkit/Material.html) to get a hint which Block is using which Block Data Type.

### axis
_Valid for: Chain, Log, Planks, Wood, Bone Block, Hey Block, Pillar, and some more_

If the material implements the _Orientable_ interface, you can define the axis the block aligns to. Please see the [Spigot API Axis](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Axis.html) for a list of allowed values.

### bisectedHalf
_Valid for: Door, SmallDripleaf, Stairs, TrapDoor_

If the material implements the _Bisected_ interface, you can define if the current block shoud be the top half or the bottom half. Please see the [Spigot API Bisected.Half](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/data/Bisected.Half.html) for a list of allowed values.

### bellAttachment
_Valid for: Bell_

A Bell can be mounted on a ceeling, wall etc. In Falling Blocks, only the mounting is visible, not the bell itself. But you can use the suspension to "mount" other things. Please see the [Spigot API Bell.Attachment](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/data/type/Bell.Attachment.html) for list of allowed values.

### blockFace
_Valid for: Bed, Button, Door, Pumpkin, Stairs, TrapDoor and many more_

If the material implements the _Directional_ interface , you can define the face of the block. Please see the [Spigot API Blockface](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/BlockFace.html) for a list of allowed values.

### doorHinge
_Valid for: Door_

Every door has has a hinge (left or right), which you can set here. Please see the [Spigot API Door.Hinge](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/data/type/Door.Hinge.html) for a list of allowed values.

### attachedFace
_Valid for: Button, Lever, Torch, Trapdoor, and many more_

If the material implements the _Attachable_ interface, you can define the face where this block is attached to the master block. Please see the [Spigot API FaceAttachable.AttachedFace](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/data/FaceAttachable.AttachedFace.html) for a list of allowed values.

### slabType
_Valid for: Slab_

If the material implements the _Slap_ interface (e.g. a wooden slab or stone slab), you can define if the slab shoud occupy the top, the bottom or the complete block. Please see the [Spigot API Slab.Type](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/data/type/Slab.Type.html) for a list of allowed values.

### stairsShape
_Valid for: Stairs_

If the material implements the _Stairs_ interface (e.g. oak stairs or stone stairs), you can define the orientation of the corners used for construction. Please see the [Spigot API Stairs.Shape](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/data/type/Stairs.Shape.html) for a list of allowed values.

### isOpen
_Valid for: Door, Gate, TrapDoor_

If the material implements the _Openable_ interface you can define if the block should be opend or closed. Valid values are `true` and `false`.

### isLit
_Valid for: Campfire, Candle, Furnace, RedstoneWallTorch_

If the material implements the _Lightable_ interface you can define if the block is emitting light. Valid values are `true` and `false`.

### isHanging
_Valid for: Lantern_

If the material is of type  _Lantern_, you can define if the block has an uplink to a potential ceiling. Valid values are `true` and `false`.

### hasEye
_Valid for: EndPortalFrame_

If the material is of type  _EndPortLFrame_, you can define if the block should have eyes. Valid values are `true` and `false`.

# Examples
### Elements as pet
The following example describes a lantern with a chain. This pet follows the player at the angle and distance given in the _rule_.

    rules:
        demo2:
            highAbovePlayer: 3.0
            distanceFromPlayer: 1.0
            angleFromPlayerDirection: 120

    templates:
        demo2:
            rule: demo2
            elements:
                body:
                    material: LANTERN
                rope:
                    material: CHAIN
                    y: -1


### Building a GUI-Element for this pet
In a later chapter ([[gui]]) we describe how you can build up a GUI where the player can select a pet he has the permission for. To setup a gui with only this latern, you can use the following additional configuration:

    gui:
        title: "Pets"
        deassign:
            title: "No pet"
            description: "deassign the actual pet"
        items:
            demo2:
                template: demo2
                title: "Lantern"
                description: "Flying lantern"
                icon: LANTERN

### Elements as wall
Instead of letting the elements following a player, you can place them at a fixed position, e.g. to buid up a passable wall. Or you can build an "arrow sign" with blocks and let the compound swing up and down to attract the attention of the player. Or you can build an "arrow sign" with blocks and let the composite swing up and down to attract the attention of the player.

    walls: 
        demowall2:
            template: demo2
            worlds: ^world$
            x: -171
            y: 89
            z: 339

(In the template set _oscillating_ to _true_ or _false_ according to your need)