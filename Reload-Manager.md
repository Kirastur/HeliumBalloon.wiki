# Overview
The Reload Manager handles the reload of the configurations. You can use multiple configuration sections here.

# API functions
### reload()
    public void reload() throws BalloonException
Reloads the worldset, rules, templates, walls, rotators and GUI settings from "config.yml" and other sources, and updates all current pets, walls etc. The old rules etc. are thrown away if successfull. If the new configurations contains a syntax error, the old config is farther used.

In detail, the reload sends a Minecraft **BalloonReloadEvent**. If you wanto to use the MultiConfig Feature, your Plugin must listen to this event and adds your ConfigSection to the event (see below). After all ConfigSections are collected and verified, a second Event BalloonRebuildAllEvent is sent. This forces all Balloons (pets, walls etc.) to be recreated.

# Event
## BalloonReloadEvent
You must listen to this event if you want to add additional ConfigSections to HeliumBaloon.

### addSection
    public void addSection(ConfigSection newSection) throws BalloonException
Register an additional ConfigSection to HeliumBalloon. Please see the SourceCode how to create your own ConfigSection

# Example
The following example reads the _worldsets_, _rules_, _templates_, _pets_, _walls_, _rotators_ and _gui_ Section from the default config.yml file of YOUR plugin and adds them as new ConfigSection to HeliumBalloon

    @EventHandler(priority = EventPriority.NORMAL)
    public void onBalloonReloadEvent(BalloonReloadEvent event) {
        plugin.reloadConfig();
        ConfigSection newSection = configManager.buildConfigSectionFromConfigFile(plugin);
        event.addSection(newSection);
    }

**Hint:** The local HeliumBalloon's config.yml is loaded with event priority LOW, so please dont use this priority for your ConfigSections.






