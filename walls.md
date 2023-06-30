# Overview
Fake-Walls are blocks were you can walk through e.g. for building a hidden passage. Such a wall has an unique name, and like pets they are based on a template. You can use the same template as pet and wall. Walls are loaded once at startup and on every reload.

# Parameters in the section "walls"
The section "walls" contains an unordered list of walls, identified by their WallName:

## Parameters in the section "walls.(WallName)"
### template
_This parameter is mandantory._

Define the template for this wall (see [[templates (old style)]]).

**Important:** Use the singular "template" here, because you can set only one template here.

### world

Normally a wall should be placed only in one word. Is dosn't make sense to place the same wall in the normal word and in the world_nether at the same position. So you must limit the wall to one (or at least a small subset of) worlds. You have two ways do define the limit:

* Limit the template by using the "worldset" parameter in the template definition
* Limit the wall to only the world given by the worldname here

For a wall to be placed, both conditions must match. If the world parameter here is not set, this means "all worlds", so only the template is limiting the worlds where the walls are placed.

### x, y, z
_Default:_

    x: 0.0
    y: 0.0
    z: 0.0

Here you set the absolute coordinates of the wall.

**Hint:** To collect the coordinates, press F3 on your keyboard and move the player to the target position. Then you can read the coordinates from the   screen output (press F3 again do disable the coordinates display).

### behavior
Change the oscillator or observer of the wall. You must develope an Addon for HeliumBalloon and add Custom Behaviors before you can use this. See [[Definitions]].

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
        demowall1:
            template: demo5
            x: -171
            y: 89
            z: 339