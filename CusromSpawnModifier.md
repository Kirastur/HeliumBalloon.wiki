# Overview
Sometimes you need more control about the spawn process of a balloon. There are a lot of parameters we have already definied in the config, but sometimes you need a specifig configuration option which is not there.

So we have created the possibillity to hook into the spawn function. For this you must create an object which implements the "SpawnModifier" interface, Then you have to register your object to HeliumBalloon using the "registerModifier" API-function.

During every spawn, after the initial spawn has finished, the plugin cycles through all registered SpawnModifiers to give them the chanche to modify the Entity or Material.

Every Element or Animal has an attribute "custom" which can be any string. The value is not evaluated by the internal HeliumBalloon functions, but is passed up to the SpawnModifier, so you can use it to read your individual customization information.

Because this processs is a bit complex, we have created a special demo plugin which adds customization for horses. Plase see [HorseBalloonDemo](https://github.com/Kirastur/HorseBalloonDemo) for the source code.

Dont forget to call "unregisterModifier" when you disable your plugin to perform a clean shutdown.