# Overview
HeliumBalloon has a lot of configuration options to configure a special appearance of your pet. But sometimes they are not enough, so we have implemented a machanism for you to hook into the span process:
* The [[BalloonBlockDataCreateEvent]] when the BlockData for a FallingBlock should be created
* The [[BalloonElementCreateEvent]] when an Entity as part of a Balloon is about to spawn

# Example
In this example we use the "custom" attribute of the configuration to specify the axolotl variant. 

This plugin listens for the [[BalloonElementCreateEvent]] event. If the Entity is an Axolotl, the Entity gets modified.

Furthermore this plugin demostrates the usage of an additional config. For this, it listens to the [[BalloonRebuildConfigEvent]] to upload its own configuration containing the new "demoAxolotl" pet to HeliumBalloon.

# SourceCode
The Code is available on Github: [https://github.com/Kirastur/AxolotlForHeliumBalloon](https://github.com/Kirastur/AxolotlForHeliumBalloon)

# First Steps
To test this demo, login into minecraft and assign this new pet to your player by using "/balloon assign demoAxolotl". 

If the player doesn't have the permission to use all pets, you must assign him the "balloon.pet.demoAxolotl" permission first.

Values for "custom" are BLUE, CYAN, GOLD, LUCKY, WILD
