# Overview
HeliumBalloon has a lot of configuration options to configure a special appearance of your pet. But sometimes they are not enough, so we have implemented a machanism for you to hook into the span process:
* The [[BalloonBlockDataCreateEvent]] when the BlockData for a FallingBlock should be created
* The [[BalloonElementCreateEvent]] when an Entity as part of a Balloon is about to spawn

# Business Logic
The procedure is as follows (here as example for FallingBlocks):
1. Create the BlockData using _Bukkit.createBlockData_
2. Apply modifications from the template (Direction, Slab, Stairs etc.)
3. Send a [[BalloonBlockDataCreateEvent]] to let the ohter plugins modify the BlockData
4. Use _World.spawnFallingBlock_ to spwan the Entity
5. Apply staandard modifications (disable gravity and drops etc.)
6. Send a [[BalloonElementCreateEvent]] to let the ohter plugins modify the Entity

For other Element-Typs the proceeding is similar, except that only FallingBlocks and MinecartLoad has a BlockData (Steps 1-3).

# Example
See the [[AxolotlForHeliumBalloon]] demo.
