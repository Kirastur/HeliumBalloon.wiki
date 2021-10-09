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

