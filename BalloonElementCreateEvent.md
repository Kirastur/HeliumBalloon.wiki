# Overview
When HeliumBalloon tries spawn an Entity, it sends this event to let other plugins customize the Minecraft Entity. The event is sent after the settings from the template are applied.

**Note:** For Falling Blocks, two events are sent. _BalloonBlockDataCreateEvent_ for the BlockData, and this one for the Entity. Other Spawns (e.g. animals as LivingEntity) are only calling this event.

# Functions
### getElement()
    public Element getElement()
Get the HeliumBallon Element which was created just before. You MUST cast it to the type of desiered use.

# Example
The following code sets the color of an axolotl:

    @EventHandler(priority = EventPriority.NORMAL)
    public void BalloonEvent(BalloonElementCreateEvent event) {
        Element element = event.getElement();
        if (!(element instanceof LivingElement)) {
            return;
        }
        LivingElement livingElement = (LivingElement) element;
        Entity entity = livingElement.getEntity();
        if (!(entity instanceof Axolotl)) {
            return;
        }
        Axolotl axolotl = (Axolotl) entity;
        axolotl.setVariant(Axolotl.Variant.BLUE);
    }

# Custom Attribute
Every Element or Animal has an attribute "custom" which can be any string. The value is not evaluated by the internal HeliumBalloon functions, but is stored in the config, so you can use it to read your individual customization information. (Use the config object's _getCustom()_ function).

See the _AxolotlForHeliumBalloon_ Demo for a more detailed code of this.
