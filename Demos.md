In the default config we have created some demos for you showing the different features of HeliumBalloon. To use the demos, please perform the following steps

* If you are upgrading from a previous version of HeliumBalloon, please delete the old config directory. The new config files are then created automatically at next server start.
* To use a pet, you must grant your player the apropriate pet permission (`balloon.pet.demo1`, `balloon.pet.demo2`, etc.). If you use LuckPerms as permission system, you can grant a player permissions to all pets by entering `lp user <Playername> permission set balloon.pet.*`
* Enter `/balloon gui` and select a demo pet.
* Visit the plugin's _config.yml_ and learn how the pet is configured there.

## Pets (a Balloon which follows the player)

### demo1
* Combining Falling Blocks with Living Entities
* Using dedicated rules
* Using a leash
* Handling of agressive mobs
* Illager Pitch (Illager head moving up and down following the player)

### demo2
* Building a balloon with more than one Falling Block
* Balloon swings up and down (oscillating)

### demo3
* Using special Block positioning options like _face_ and _slab_.

### demo4 (templates _demo4a_ and _demo4b_)
* Using special LivingEntity styling options like _catType_ and _collarColor_.
* Setting an animal to _tamed_ to get a special graphical features.
* Change template between worlds

### demo5
* Using a Minecart as pet
* Custimzing the load of the cart

## Wall (a set of blocks placed at a fixed position)

### demowall1 (template _demo6_)
* Placing a passable wall at a fixed position
* Walls can swing up and down (oscillating)

To disable the swinging of this wall, set "oscillating" to "false" in the template "demo6".

**Important:** The coordinates in demowall1 are only example coordinates. The Balloons will not build if this position is inside your ground. Please adjust them for your map.

## Rotator (a single item which is rotating permanently)

### demorotator1 (template _demo7_)
* A rotating minecart
* Place the load high above the cart, so you can hide the cart in the ground to let the player see only the rotating load.
* Limit the worlds where the minecart is placed by using the template's worldset feature

### demorotator2 (template _demo8_)
* Let a block rotate by using an invisible armor stand
* The armor stand has a different rotating algorithm than a minecart
* Limit the worlds where the rotating block will be placed by directly setting the "world" param in the rotator.

**Important:** The coordinates in demorotations are only example coordinates. The Balloons will not build if this position is inside your ground. Please adjust them for your map.


