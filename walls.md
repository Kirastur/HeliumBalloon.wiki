# Overview
Fake-Walls are blocks were you can walk through e.g. for building a hidden passage. Such a wall has an unique name, and like pets it is based on a template. You can use the same template as pet and wall. Walls are loaded once at startup and on every reload.

# Parameters in the section "walls"
The section "walls" contains an unordered list of walls, identified by their WallName:

## Parameters in the section "walls.(WallName)"
### template
_This parameter is mandantory._

Define the template for this wall (see [[templates]]).

### worlds
_Default: ^world$_

Normally a wall should be placed only in one word. Is dosn't make sense to place the same wall in the normal word and in the world_nether at the same position. So you must limit the wall to one world. But sometimes you have more instances of a world (e.g. as a PvP Arena), so you define the world as RegEx expression here. The Regex must start with "^". If you are not familiar with Regex, simply take the worldname and put a "^" in front of the name and a "$" after the name.

### x, y, z
_Default:_

    x: 0.0
    y: 0.0
    z: 0.0

Here you set the absolute coordinates of the wall.

**Hint:** To collect the coordinates, press F3 on your keyboard and move the player to the target position. Then you can read the coordinates from the   screen output (press F3 again do disable the coordinates display).

# Example
    templates:
        demo5:
            elements:
                top:
                    material: BLACK_CONCRETE
                    y: +1
                middle:
                    material: RED_CONCRETE
                    y: 0
                bottom:
                    material: YELLOW_CONCRETE
                    y: -1

    walls: 
        demo1:
            template: demo5
            worlds: ^world$
            x: -171
            y: 89
            z: 339