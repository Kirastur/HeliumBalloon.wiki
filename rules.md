# Overview
Rules carry the mathematical informations how a balloon should be calculated. Only one rule can be markled as as default. The default rule is used if in the template definition no rule is given.

Every rule has a name. The name is used to reference the rule in the template definitions and must be unique across a configuration sectrion.

# Parameters in the section "rules"
The section "rules" contains an unordered list of rules, identified by their RuleName:

## Parameters in the section "rules.(RuleName)"
### highAbovePlayer
_Default:  3.0_

Defines the high above the player's baseplate the pet should be positioned to. 

### distanceFromPlayer
_Default: 1.0_

The distance the pet shoud be away from the player (this means the "radius"). Zero means the pet is positioned directy over the head of the player.

### angleFromPlayerDirection
_Default: 120_

The angle relative to the players view direction the pet should be positioned to.
* 0.0 means the pet is direct in the sight of the player
* 90.0 means the pet is next to the left shoulder of the player
* 180.0 is exact backwards
* 270.0 means the pet is next to the right shoulder of the player. You can also use "-90.0" instead.

### normalSpeed
_Default: 0.1_

This defines the normal speed. The normal speed is used if the baloon is next to the player and only a minimal move is needed. A value of "1.0" means in one Tick (1/20 second) the block moves exact one blocklength.

### switchToFastSpeedAtDistance
_Default: 5.0_

If the balloon is far away from the player, the balloon must increase its speed to not get lost. If the distance between player and pet is more than the given distance (in blocklength), the balloon uses the speed of the player for its own movement.

### maxAllowedDistance
_Default: 9.9_

If the balloon is more then the given distance away from the target location, the balloon will be destroyed and recreated at the target location. This is a failsafe if something unexpected happens which cannot catched up by the fastspeed mode. Default value is choosen as 9.9 because the maximum length of a leash is 10.0

### startMoveAtDeviation
_Default: 0.5_

If the player stands still he must at least move the distance given here before the balloon starts its movement. This minimizes the tremble of the balloon if it lowers its speed.

### oscillatorHint
_Default: ""_

When a balloon is created, the systems sends a _BalloonOscillatorCreateEvent_. If you have developed your own oscillator, you can hook into this event,  evaluate this value and eventually override the default Oscillator. If you don't have a custom Oscillator, this value is not used.

### oscillatorPeriod
_Default: 100_

A balloon can swing up and down (oscillating). Here you can define how fast the ballon should swing. A period is the time when the balloon starts at the topmost position moving down and up until it reaches the topmost position again. The value is given in Ticks (1/20 second).

### oscillatorAmplitude
_Default: 0.1_

If the balloon is swinging, the amplitude defines the distance between the central position and the max position. So the distance between topmost position and downmost position is twice the amplitude.

### rotatorPeriod
_Default: 100_

If the Balloon is of type "Rotation" this defines the rotation period (which means how fast the Balloon will rotate). For a minecart spin this defines the time from the topleft position until it reaches the topleft position again. For an armor stand spin this defines a time the block needs for a 360-degree rotation. The value is given in Ticks (1/20 second).


### blockDelay
_Default: 4_

To synchronize the movement between Falling Blocks and other pet elements we had to delay block movements. The default value is suitable for most purposes, but because the delay is determined experimentally, we decided to make it configurable. Please see [[Bugs and Workarounds]] for more information.


### livingDelay
_Default: 1_

To synchronize the movement between Living Entities and other pet elements (e.g. minecarts) we had to delay the movement of Living Entities. The default value is suitable for most animals (we haven't found one where it does not fit), but because the delay is determined experimentally, we decided to make it configurable. Please see [[Bugs and Workarounds]] for more information.


### minecartDelay
_Default: 0_

The minecart is the object with the lowest inertia we found, so this object do not need a delay. But because the delay is determined experimentally, we decided to make it configurable. Please see [[Bugs and Workarounds]] for more information.


### adjustIllagerY
_Default: 0.0_

If your pet contains an animal (livingEntity) of type `Illager`, the plugin adjusts the Illager's pitch to move the head up and down so that the eyes of the Illager are pointing to the eyes of the player. But sometimes (as in our example _demo1_) the Illager is positioned slight above the ground, so the calculation looks strange in some situatons. So we have added the option to adjust the eyehight of the Illager.

### enableRisingYWorkaround
_Default: true_

For an unknown reason the Falling Block is not created at the exact location I handover to the spigot API call. The block is created a slight bit above. So I created a workaround to substract the difference before I call the API function. If in a future minecraft version this bug is fixed, you can disable the workaround here.

### enableWarnY64Walls
_Default: true_

We have found a strange behaviour in minecraft: If a Falling Block is positioned at y=64 and has another Falling Block on top of it, the Falling Block gets invalid after est. 3 Ticks. To prevent this, we have added a warning in the config loader which prohibits positioning walls at this height. You can turn off the warning by setting this flag to false.

### isDefault
_Default: false_

One rule should be declared as the "default" rule. The default rule is used if no specific rule is given in a template definition.

# Example
This example shows you a Rule named "default" which should be used as default rule (with all parameters using the default-values).

    rules:
        default:
            isDefault: true
            highAbovePlayer: 3.0
            distanceFromPlayer: 1.0
            angleFromPlayerDirection: 120
            normalSpeed: 0.1
            switchToFastSpeedAtDistance: 5.0
            maxAllowedDistance: 9.9
            startMoveAtDeviation: 0.5
            oscillatorHint: ""
            oscillatorPeriod: 100
            oscillatorAmplitude: 0.1
            rotatorPeriod: 100
            blockDelay: 4
            livingDelay: 0
            minecartDelay: 0
            adjustIllagerY: 0.0
            enableRisingYWorkaround: true     
            enableWarnY64Walls: true
