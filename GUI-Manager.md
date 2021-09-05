# Overview
The GUI allows a player to use an inventory to select a pet. An inventory with default layout can be opened by using the command "/balloon gui", but you can request only the GUI inventory items with the API and build your own GUI or inventory on top of this.

# API functions
### getGuiItemConfigs
    public List<ConfigGuiItem> getGuiItemConfigs(Player player)
Get a list of GUI items which are allowed by permission for the given player. A [[gui item]] is a template with additional display informations as defined in "gui" section of the config. If the player is null, all GUI items are returned.

### createTemplateItemStack
    public ItemStack createItemStack(Player player, ConfigGuiItem guiItem)
Create an ItemStack which can be positioned in an inventory. The ItemStack is not bound to the player, the player is only used to get the locale (language) for the display text.

As soon as the ItemStack is placed into an inventory, and a player clicks on the item, the pet is assigned to the clicking player. For this, no special coding is needed. (After selecting a pet, the inventory gets closed automatically).

### createDeassignItemStack
    public ItemStack createDeassignItemStack(Player player)
Create an ItemStack which can be positioned in an inventory. The ItemStack is not bound to the player, the player is only used to get the locale (language) for the display text. If the player clicks on this ItemStack, the current pet gets deassigned.
If no deassign is defined in the GUI config, null is returned.

### getGuiItemStacks
    public List<ItemStack> getGuiItemStacks(Player player)
This combines the both functions mentioned above and returns a list of all ItemStacks where the player has the permission for the pet. The deassign is not included.

### openGui
    public Inventory openGui(Player player)
This is a high level function. It prepares an inventory with all items retrieved by _getGuiItemStacks_, places the option _deassign_,  and opens this inventory to the player. The player can then select a pet from there.

### findTemplateFromItemStack
    public String findTemplateFromItemStack(ItemStack itemStack)
If you have received an ItemStack and want to get the Template behind them, you can use this function to extract this information. This is usefull if you write your own event handlers. If you receive "!" as the template name, this has to be interpreted as _deassign_.

# Example
To create your own GUI you can use the following code:

    HeliumBalloonAPI hbAPI = HeliumBalloonProvider.getAPI();
    List<ItemStack> itemStackList = hbAPI.enumGuiItemStacks(player);
    Inventory newInventory = Bukkit.createInventory(null, InventoryType.CHEST);
    for (ItemStack myItemStack : hbAPI.enumGuiItemStacks(player)) {
        newInventory.addItem(myItemStack);
    }
    player.openInventory(newInventory);
