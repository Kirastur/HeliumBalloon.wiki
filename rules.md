# Overview
Rules carry the mathematical informations how a balloon should be calculated. Only one rule can be markled as as default. The default rule is used if in the template definition no rule is given.

Every rule has a name. The name is used to reference the rule in the template definitions.

# Permissions in the section "rules"
### rules.(Name).highAbovePlayer
_Default:  3.0_

Defines the high above the player's baseplate the pet should be positioned to. 

### rules.(Name).distanceFromPlayer
_Default: 1.0_

The distance the pet shoud be away from the player (this means the "radius"). Zero means the pet is positioned directy over the head of the player.

### rules.(name).angleFromPlayerDirection
_Default: 120_

The angle relative to the players view direction the pet should be positioned to.
* 0.0 means the pet is direct in the sight of the player
* 90.0 means the pet is next to the left shoulder of the player
* 180.0 is exact backwards
* 270.0 means the pet is next to the right shoulder of the player. You can also use "-90.0" instead.

### rules.(Name).normalSpeed
Default: 0.1

This defines the normal speed. The normal speed is used if the baloon is next to the player and only a minimal move is needed. A value of "1.0" means in one Tick (1/20 second) the block moves exact one blocklength.

### rules.(Name).switchToFastSpeedAtDistance
_Default: 5.0_

If the balloon is far away from the player, the balloon must increase its speed to not get lost. If the distance between player and pet is more than the given distance (in blocklength), the balloon uses the speed of the player for its own movement.

### rules.(Names).enableRisingYWorkaround
_Default: true_

For an unknown reason the Falling Block is not created at the exact location I handover to the spigot API call. The block is created a slight bit above. So I created a workaround to substract the difference before I call the API function. If in a future minecraft version this bug is fixed, you can disable the workaround here.

### rules.(Name).isDefault
_Default: false_

One rule should be declared as the "default" rule. The default rule is used if no specific rule is given in a template definition.

# Example
    rules:
        default:
            isDefault: true
            highAbovePlayer: 3.0
            distanceFromPlayer: 1.0
            angleFromPlayerDirection: 120
            normalSpeed: 0.1
            switchToFastSpeedAtDistance: 5.0
            enableRisingYWorkaround: true     
