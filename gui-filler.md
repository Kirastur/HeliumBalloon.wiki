# Overview
You can optionally add "filler" item to the GUI to fill up the empty slots. If the player clicks on a filler item, nothing happens.To set this option, create a subsection "filler" inside the "gui"-section. If this subsection does not exists, no fillers are used. Title and Description are [[multilanguage]].

# Parameters in the section "gui.dfiller"
### title
Define the title of the entry. The title is displayed as top line in the tooltip when you move the mouse over the item. If you don't define a title, no title is used.

### description
Define the lore of the entry. The lore is displayed as second line in the tooltip.

**Hint:** Normally you don't want to use a title or description for filler items. So it's best to not use these both configuration options here.

### icon
Define the icon which is displayed in the GUI for this entry. For a list of valied values, please see the [Spigot API Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).
