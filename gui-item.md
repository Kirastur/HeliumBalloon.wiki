# Overview
A GUI item repesents a selectable pet in the GUI.

# Parameters in the section "gui.items"
The section "items" contains an unordered list of GuiItems, identified by their Name. In the GUI Menu, the items will be ordered by their name. Title and Description are [[multilanguage]].

## Parameters in the section "gui.items.(Name)"

### template
Define the pet (template) this entry is representing.

### title
Define the title of the entry. The title is displayed as top line in the tooltip when you move the mouse over the item.

### description
Define the lore of the entry. The lore is displayed as second line in the tooltip.

### icon
Define the icon which is displayed in the GUI for this entry. For a list of valied values, please see the [Spigot API Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).

**Hint:** For _title_ and _description_ you can use multilanguage test. Please see [[multilanguage]] for more infomation.