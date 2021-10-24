In the default config we have created some demos for you showing the different features of HeliumBalloon. To use the demos, please perform the following steps

* If you are upgrading from a previous version of HeliumBalloon, please delete the old config directory. The new config files are then created automatically at next server start.
* To use a template, you must grant your player the apropriate template permission (`balloon.template.demo1`, `balloon.template.demo2`, etc.). If you use LuckPerms as permission system, you can grant a player permissions to all pets by entering `lp user <Playername> permission set balloon.template.*`
* Enter `/balloon gui` and select a demo pet.
* Visit the plugin's _config.yml_ and learn how the pet is configured there.

## Pet (a Balloon which follows the player)

### demo1
* Combining Falling Blocks with Living Entities
* Using dedicated rules
* Using a leash
* Handling of agressive mobs
* Illager Pitch (Illager head moving up and down following the player)

### demo2
* Building a balloon with more than one Block
* Balloon swings up and down (oscillating)

### demo3
* Using special Block positioning options like _face_ and _slab_.

### demo4
* Using special LivingEntity styling options like _catType_ and _collarColor_.
* Setting an animal to _tamed_ to get a special graphical features.

### demo5
* Using a Minecart as pet
* Custimzing the load of the cart

## Wall (a set of blocks placed at a fixed position)

### demo6 / demowall1
* Placing a passable wall at a fixed position
* Walls can swing up and down (oscillating)

To disable the swinging of this wall, set "oscillating" to "false" in the template "demo6".

**Important:** The coordinates in demowall1 are only example coordinates. The Balloons will not build if this position is inside your ground. Please adjust them for your map.

## Rotator (a single item which is rotating permanently)

### demo7 / demorotator1
* A rotating minecart
* Place the load high above the cart, so you can hide the cart in the ground to let the player see only the rotating load.

### demo7 / demorotator2
* Let a block rotate by using an invisible armor stand
* The armor stand has a different rotating algorithm than a minecart

**Important:** The coordinates in demorotations are only example coordinates. The Balloons will not build if this position is inside your ground. Please adjust them for your map.


