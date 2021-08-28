I know there are a lot of plugins in the field using different techniques to make different kinds of objects folling the player as a pet. But allmost all of them are using strange tricks, so they are very minecraft version depending or perform direct data maniupulations.

So our goal was to write a plugin wich use only the regular Spigot API and nothing else:

* No use of NMS (net.mincecraft.server), so we do not need to bloat the code for every new minecraft version.
* No use of ProtocolLib.

So we decided to use "Falling Blocks" as base for our pets. Normally a Falling Block is used when a normal block lost his anchor to the other blocks and therefor is falling down (like sand or gravel). But you can create a Falling Block for every material, and you can disable gravity, so they can fly around.

During plugin development we have focused on building a very reliable pet, so we have implemented a lot of checks to take care the pet is alwas on the right place). For this, we have designed several the layers of code:

## Element
An element is repesenting a single Falling Block, or a composition of Falling Blocks, or other Minecraft enitites which can be handled in the same way as Falling Blocks. An Element can

* 
