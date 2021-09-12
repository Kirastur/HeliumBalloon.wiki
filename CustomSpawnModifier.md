# Overview
Sometimes you need more control about the spawn process of a balloon. There are a lot of parameters we have already definied in the config, but sometimes you need a specifig configuration option which is not there. In this chapter we describe how you can achieve this.

## SpawnModifier
We have created the possibillity to hook into the spawn function. For this you must create an object which implements the "SpawnModifier" interface, Then you have to register your object to HeliumBalloon using the "registerModifier" API-function.

During every spawn, after the initial spawn has finished, the plugin cycles through all registered SpawnModifiers to give them the chance to modify the Entity or Material.

    public interface SpawnModifier {
        public void modifyEntity(Element element);
        public void modifyBlockData(Element element, BlockData blockData);
    }

Note: For Falling Blocks, the SpawnModifier is called twice. One for the BlockData, and one for the Entity. Other Spawns (e.g. animals as LivingEntity) are only calling modifyEntity.

## Custom Attribute
Every Element or Animal has an attribute "custom" which can be any string. The value is not evaluated by the internal HeliumBalloon functions, but is passed up to the SpawnModifier, so you can use it to read your individual customization information. (Use the config object's `getCustom()` function)

## Example
Because this processs is a bit complex, we have created a special demo plugin which adds customization for horses. Plase see [HorseBalloonDemo](https://github.com/Kirastur/HorseBalloonDemo) for the source code.

## Final Notes
Dont forget to call "unregisterModifier" when you disable your plugin to perform a clean shutdown.