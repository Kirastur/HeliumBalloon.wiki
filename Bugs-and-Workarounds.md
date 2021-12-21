During our plugin development we have found some odd behaviour inside minecraft we cannot explain. So we decided to build workarounds for these cases. If you have an idea why this happens or have a better solution, please write me on discord.

## Rising Y on Spawn
For an unknown reason the Falling Block is not created at the exact location I handover to the spigot API call. The block is created a slight bit above. So we substract the difference before calling the API function. The workaround can be disabled by the rule option _enableRisingYWorkaround_.

## Falling Blocks at height 64
If a Falling Block is positioned at y=64 and has another Falling Block on top of it, the Falling Block gets invalid after est. 3 Ticks. To prevent this, we have added a warning in the config loader which prohibits positioning walls at this height. You can turn off the warning by the rule option _enableWarnY64Walls_.

Out warning is only a hint that the compound could (!) run into this problem, not that it realy will do. Several factors have to come together for the effect to be triggered, but we check only for the position. If you realy need a wall ad this position, try to disable our warning and have a look if one wallblocks is flickering.
It costs a lot of CPU load to regenerate the block again and again, so you should realy avoid this situation.

## Synchronizing (movement delay)
If your pet consists of more than one element (e.g. a Falling Block and an Living Entity), you must synchronize the movement between them. Different objects in minecraft have a different inertia and therefore a different acceleration and delay, so their movement gets out of sync if commanded with the same velocity.
To overcome this, we have added a delay for every type (Falling Flock, Living Entity and Minecart) in the [[rules]].

Between Falling Block and Living Entity, a delay of 3 seems to be the optimal value. But with minecart, the result is not optimal. We get the best result with a delay of "1" between Minecart and Living Entiry. But it depends on your pet design, so perhaps other values are better for you. 

If you don't have a Minecart (or Living Entity) in your pet, you can speed up your pet by reducing the delay in total.

## Minecart rotation
If you have a minecart and you rotate it for more than 360 degrees in one direction it does an opical rewind. It's regardless if the angle is jumping fron -1 to 0 or from 359 to 360 degrees. The system seems to internally detect that the rotation sum in one direction is greater than 360 and then starts the rewind animation. We dont have the posibillity to query this sum, set the sum ore disable this featue in total.
And we don't want the player to see this rewind, so we decided to give minecarts not a continuous spin, instead they spin forward to 350° and then back to -350°, and the forward again...

If you need a continuous spin, you should consider to use an _[[armorstand]]_ instead of a _minecart_. Armorstands have the disadvantage that they cannot move, so you cannot enable the swing part of the oscillator fot them.

## Invisble Balloon parts
Helium Balloons are based on Falling Blocks. Some blocks don't have a "Falling Block" expression, so they are not drawn if used as Falling Blocks. As a result we cannot make them visable as Balloons. This include bells, banners and some other blocks with special handlings in minecraft.

## ChunkTickets
In the first Ticks after a server-start we can't place a Balloon in the world, even if we have requested a ChunkTicket. We assume that there is a timegap on the server between requesting a ChunkTicket, and the availability of this Chunk (even if isLoaded returns true). This is important, because Walls and Rotators are only placed once (in opposite to Pets, which have a permanent check). As a workaround we introduced a delay between ChunkTicket-Request and Entity-Spawn. Please see _placingDelay_ in the config.

## Client Move Ahead
If you have an Entity of type FallingBlock and move this block, the client tries to move this block smoothly. Therefore he assumes that the speed will not change (except air friction) and moves the balloon further until he relasize that the velocity was changed to a lower level and moves back the block. This results in some kind of tremble. This is a client problem, the server always has the correct place and speed. As a workaround we introduced a minimal distance the player had to move before the balloon starts his movement. See rule-parameter _startMoveAtDeviation_.



