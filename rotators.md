# Overview
Rotators are permamently spinning blocks. Such a rotator has an unique name, and like pets and walls it is based on a template. You can use the same template as pet and rotator. Only that parts of a template are used which are rotatable (minecarts and armorstands). They are loaded once at startup and on every reload.

Minecarts and Armostands have different algorithms for their rotation. Please see [[Bugs and Workarounds]] for more informations.

# Parameters in the section "rotators"
The section "rotators" contains an unordered list of rotators, identified by their RotatorName:

## Parameters in the section "rotators.(RotatorName)"
### template
_This parameter is mandantory._

Define the template for this rotator (see [[templates]]).

### worlds
_Default: ^world$_

Normally a rotator should be placed only in one word. Is dosn't make sense to place the same rotator in the normal word and in the world_nether at the same position. So you must limit the rotator to one world. But sometimes you have more instances of a world (e.g. as a PvP Arena), so you define the world as RegEx expression here. The Regex must start with "^". If you are not familiar with Regex, simply take the worldname and put a "^" in front of the name and a "$" after the name.

### x, y, z
_Default:_

    x: 0.0
    y: 0.0
    z: 0.0

Here you set the absolute coordinates of the rotator.

**Hint:** To collect the coordinates, press F3 on your keyboard and move the player to the target position. Then you can read the coordinates from the   screen output (press F3 again do disable the coordinates display).

# Example
### Rotating Minecart
The following describes a spinning minecart loaded with an emerald block. The emerald block is high above the cart, so you can hide the cart in the ground to let the player see only the rotating emerald block.

    templates:
        demo7:
            minecart:
               loadOffset: 30
               load:
                   material: EMERALD_BLOCK

    rotators:
        demorotator1:
            template: demo7
            worlds: ^world$
            x: -171
            y: 89
            z: 330

### Rotate a block using an invisible armorstand
Please see the example in the [[armorstand]] Chapter