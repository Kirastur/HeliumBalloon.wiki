# Overview
You can optionally add a "deassign" item to the GUI. If the player clicks on this item, the current pet gets deassigned. To set this option, create a subsection "deassign" inside the "gui"-section. If this subsection does not exists, this GUI item will not be created. Title and Description are [[multilanguage]].

# Parameters in the section "gui.deassign"
### title
Define the title of the entry. The title is displayed as top line in the tooltip when you move the mouse over the item.

### description
Define the lore of the entry. The lore is displayed as second line in the tooltip.

**Hint:** For _title_ and _description_ you can use multilanguage test. Please see [[multilanguage]] for more infomation.

### icon
Define the icon which is displayed in the GUI for this entry. For a list of valied values, please see the [Spigot API Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).

**Hint:** For _title_ and _description_ you can use multilanguage teXt. Please see [[multilanguage]] for more infomation.