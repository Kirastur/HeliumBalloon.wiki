# Overview
The GUI allows a player to use an inventory to select a pet. An inventory with default layout can be opened by using the command "/balloon gui", but you can request the individual GUI inventory items using the API and build your own GUI or inventory on top of this.

# API functions
### findActionFromItemStack
    public String findActionFromItemStack(ItemStack itemStack)
If you received an ItemStack (e.g. from an InventoryClickEvent), and this is one of our special GUI items, you can request the Action behind this ItemStack here. Possible Values are:
* assign (If the Player click on this ItemStack, the player should be assigned to the pet behind this ItemStack)
* deassign (If the Player click on this ItemStack, the current pet should be removed)
* filler (If the player click on a filler ItemStack, nothing should be happens)

### findPetFromItemStack
    public String findPetFromItemStack(ItemStack itemStack)
If you received an ItemStack (e.g. from an InventoryClickEvent), and this is one of our special GUI items, you can request query the PetName behind this ItemStack here. This Petname can be used to call an _assignPeristPet_.

### createPetItemStack
    public ItemStack createPetItemStack(Player player, ConfigPet configPet)
Create an ItemStack which can be positioned in an inventory. The ItemStack is not bound to the player, the player is only used to get the locale (language) for the display text.

As soon as the ItemStack is placed into an inventory, and a player clicks on the item, the pet is assigned to the clicking player. For this, no special coding is needed. (After selecting a pet, the inventory gets closed automatically).

### createDeassignItemStack
    public ItemStack createDeassignItemStack(Player player)
Create an ItemStack which can be positioned in an inventory. The ItemStack is not bound to the player, the player is only used to get the locale (language) for the display text. If the player clicks on this ItemStack, the current pet gets deassigned.
If no deassign is defined in the GUI config, null is returned.

### createFillerItemStack
    public ItemStack createFillerItemStack(Player player)
Create an ItemStack which can be positioned in an inventory. The ItemStack is not bound to the player, the player is only used to get the locale (language) for the display text. If the player clicks on this ItemStack, nothing happens.

### getPetsItemStacks
    public List<ItemStack> getPetsItemStacks(Player player)
This function uses the "getConfigPetsForPlayer" from the [[Pet Manager]] and combines this with the functions mentioned above to returns a list of all ItemStacks where the player has the permission fort. The deassign is not included.

### openGui
    public Inventory openGui(Player player)
This is a high level function. It prepares an inventory with all items retrieved by _getGuiItemStacks_, places the option _deassign_,  and opens this inventory to the player. The player can then select a pet from there.


# Example
To create your own GUI you can use the following code:

    HeliumBalloonAPI hbAPI = HeliumBalloonProvider.getAPI();
    List<ItemStack> itemStackList = hbAPI.getPetsItemStacks(player);
    Inventory newInventory = Bukkit.createInventory(null, InventoryType.CHEST);
    for (ItemStack myItemStack : hbAPI.enumGuiItemStacks(player)) {
        newInventory.addItem(myItemStack);
    }
    player.openInventory(newInventory);
