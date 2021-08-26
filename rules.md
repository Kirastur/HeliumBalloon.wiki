Rules carry the mathematical informations how the pet should be handled. Only one rule can be markled as as default. The default rule is used if in the template definition no rule is given.

Every rule has a name. The name is used to reference the rule in the template definitions.

### rules.(Name).highAbovePlayer
_Default:  3.0_

Defines the high above the player's baseplate the pet should be positioned to. 

### rules.(Name).distanceFromPlyer
_Default: 1.0_

The distance the pet shoud be away from the player (this means the "radius"). Zero means the pet is positioned directy over the head of the player.

### rules.(name).angleFromPlayerDirection
_Default: 120_

The position angle relatove to the players view direction the pet should be positioned to.
* 0.0 means the pet is direct in the sight of the player
* 90.0 means the pet is next to the left shoulder of the player
* 180.0 is exact backwards
* 270.0 means the pet is next to the right shoulder of the player. You can also use "-90.0" instead.

#        normalSpeed: 0.1
#        switchToFastSpeedAtDistance: 5.0
#        enableRisingYWorkaround: true     



rules:
    default:
        isDefault: true
#        highAbovePlayer: 3.0
#        distanceFromPlyer: 1.0
#        angleFromPlayerDirection: 120
#        normalSpeed: 0.1
#        switchToFastSpeedAtDistance: 5.0
#        enableRisingYWorkaround: true     

