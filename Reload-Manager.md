# Overview
The Reload Manager handles the reload of the configurations. You can use multiple configuration sections here.

# API functions
### reload()
    public void reload() throws BalloonException
Reloads the worldset, rules, templates, walls, rotators and GUI settings from "config.yml" and other sources, and updates all current pets, walls etc. The old rules etc. are thrown away if successfull. If the new configurations contains a syntax error, the old config is farther used.

In detail, the reload sends a Minecraft **[[BalloonRebuildConfigEvent]]**. If you want to use the MultiConfig Feature, your Plugin must listen to this event and adds your ConfigSection to the event (see below). After all ConfigSections are collected and verified, a second Event **[[BalloonRefreshAllEvent]]** is sent. This forces all Balloons (pets, walls etc.) to be recreated.

All Balloons needing a ChunckTicket are deferred a given time (see config startup/placingDelay) to let the ChunckTicket load the Chunk befor placing the balloon into it (see [[Bugs and Workarounds]]).

### scheduleRedloadFoNextTick()
    public void scheduleRedloadFoNextTick()
Schedule a reload for the next Minecraft Tick.

This function is used on Startup. HeliumBalloon wants to take care that all plugins are loaded before the initial configuration is loaded.


