# Overview
When HeliumBalloon tries to create a block, it sends this event to let other plugins customize the BlockData. This happens on:
* Create a FallingBlock as part of a balloon
* Create the load of a minecart

The event is sent after the settings from the template are applied, and before _World.spawnFallingBlock_ is called.

# Functions
### getElement()
    public Element getElement()
Get the HeliumBallon Element the Block should created for.

### getBlockData()
    public BlockData getBlockData()
Get the BlockData you can modify.

# Example
The following code tests if the BlockData is of type TrapDoor and then close it.

    @EventHandler
    public void BalloonEvent(BalloonBlockDataCreateEvent event) {
        BlockData blockData = event.getBlockData() {
            if (blockData instanceof TrapDoor) {
                TrapDoor trapDoor = (TapDoor) blockData;
                trapDoor.setOpen(false);
           }
        }
    }

Since the Entity Interface is not aware of the Config, you must convert it to your desired object to access Config Data.

    @EventHandler
    public void BalloonEvent(BalloonBlockDataCreateEvent event) {
        Element element = event.getElement();
        if (element instanceof FallingBlockElement) {
            FallingBlockElement fbe = (FallingBlockElement) element;
            ConfigRule configRule = fbe.getRule();
            ConfigElement configElement = fbe.getConfigElement();
                .. now you can do you stuff here ...
       }
    }

See the _AxolotlForHeliumBalloon_ Demo for a more detailed code.




