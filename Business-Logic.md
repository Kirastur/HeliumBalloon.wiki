# Overview
I know there are a lot of plugins in the field using different techniques to make different kinds of objects following the player as a pet. But allmost all of them are using strange tricks, so they are very minecraft version depending or perform direct data manipulations.

So our goal was to write a plugin which use only the regular Spigot API and nothing else:

* No use of NMS (net.mincecraft.server), so we do not need to bloat the code for every new minecraft version.
* No java reflections.
* No use of ProtocolLib.

So we decided to use "Falling Blocks" as base for our pets. Normally a Falling Block is used when a solid block lost his anchor to the other blocks and therefore is falling down (like sand or gravel). But you can create a Falling Block for every material, and you can disable gravity, so they can fly around.

Using Living Entities (animals) as part of a pet is only a free bonus.

During plugin development we have focused on building a very reliable pet, so we have implemented a lot of checks to take care that the pet is alwas on the right place. For this, we have designed several the layers of code, each of them with their own checks:

# Element
### Single Element
An element is repesenting a single _Falling Block_ or _Entity_, or a composition of Falling Blocks with fixed relations, or other Minecraft enitites which can be handled in the same way as Falling Blocks. An Element has four properties:

* Validity (if the underlying Material or Enitity is created or not). This is controlled by "show" or "hide".
* Optional an associated Player
* Location
* Velocity

Also the element needs to be feeded with a _keepAlive_ to take care that all is OK with this block.

### Template
A Template is a set elements with consistent movement:

* One Element of type Living Entity (animal)
* One Element of type Compound Falling Blocks
* One Element of type Minecart
* One Element of type ArmorStand (invisble)

_In the new style you can have more than one element of each type._

# Behavior
An element has no central management or any movement logic. The behavior define the persistence, movement and oscillating of the element.

### Observer
The Observer enhances an element in the following ways:

* Give them a name so they can be accessed lateron
* Define a target location where the balloon/element should move to
* Calculate the movement (direction, speed and oscillator)
* KeepAlive handling

A new central instance, called the "Observer Manager", keeps a list of all registered Observers. On every minecraft tick the Observer Manager cycles through all observers, checks their validity, adjust their velocity and triggers the KeepAlive.

The configuration of an Observer is represented by a [[templates]] entry. If the element gets invalid for some reason (e.g. the player has teleported or the balloon gets stucked in the map) the Observer is removed. 

### Oscillator
The oscillator defines regular movements around the central position (like swinging or rotating). 

# Balloon
Balloons define the way a template is used.

### Pet
A pet is a balloon with a given purpose, defined by its moving rules. Every player can have only one pet associated at the same time. This association is stored in a separate config file to be persistent across logins. A separate [[Pet Manager]] checks the Observers every second and recreates the balloon parts if one of them was removed by the business logic.

### Wall
A wall is a balloon created at startup with no movements. A Falling Block has the same visuals as a normal block but the player can walk through, so you can build passable walls (fake-walls) e.g. as hidden passage. Only the "Compound" (Falling Block) part of the template is taken, the animal is ignored.

### Rotator
A rotator is like a wall, but it is spinning around. Only "Minecrart" and "Armorstand" parts can be used as rotators. Both of them have different spinning algorithms.
