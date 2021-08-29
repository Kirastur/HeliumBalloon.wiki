# Overview
The GUI allows a player to use an inventory to select a pet. An inventory with default layout can be opened by using the command "/balloon gui", but you can request only the GUI inventory items with the API and build your own GUI or inventory on top of this.

# API functions
### getGuiItemConfigs
    public List<ConfigGuiItem> getGuiItemConfigs(Player player)
Get a list of GUI items which are allowed by permission for the given player. A [[gui item]] is a template with additional display informations as defined in "gui" section of the config. If the player is null, all GUI items are returned.

### createItemStack
    public ItemStack createItemStack(Player player, ConfigGuiItem guiItem)
Create an ItemStack which can be positioned in an inventory. The ItemStack is not bound to the player, the player is only used to get the locale (language) for the display text.

As soon as the ItemStack is placed into an inventory, and a player clicks on the item, the pet is assigned to the clicking player. For this, no special coding is needed. (After selecting a pet, the inventory gets closed automatically).

### getGuiItemStacks
    public List<ItemStack> getGuiItemStacks(Player player)
This combines the both functions mentioned above and returns a list of all ItemStacks where the player has the permission for the pet.

### openGui
    public Inventory openGui(Player player)
This is a high level function. It prepares an inventory with all items retrieved by getGuiItemStacks and opens this inventory to the player. The palyer can then select a pet from there.

### findTemplateFromItemStack
    public String findTemplateFromItemStack(ItemStack itemStack)
If you have received an ItemStack and wants to get the Template behind them, you can use this funbction to extract this information. This is usefull if you write your own event handlers.





