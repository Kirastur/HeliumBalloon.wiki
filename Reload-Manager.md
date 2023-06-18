# Overview
The Reload Manager handles the reload of the configurations. You can use multiple configuration sections here.

# API functions
### reload()
    public void reload() throws BalloonException
Reloads the worldset, rules, templates, walls, rotators and GUI settings from "config.yml" and other sources, and updates all current pets, walls etc. The old rules etc. are thrown away if successfull. If the new configurations contains a syntax error, the old config is farther used.

### addReloadRegistration
    public void addReloadRegistration(Plugin plugin, String fileName, String fileSection)

HeliumBalloon can load the configuration not only from the HeliumPlugin Config.yml. You can define every file position you want as additional source. So if you commad a reload, these file positions are read as well.
The "plugin" defines the data path, where the file resides. The "fileName" defines the file to read, it can be NULL if you want to use the default config.yml of this plugin. fileSection defines the section inside the file, it can be NULL if the rules, templates, pets etc. start at the root level of the config file,

### removeReloadRegistrations(Plugin plugin)
    public void removeReloadRegistrations(Plugin plugin)

Remove all ReloadRegistrations for the given plugin.

### refreshAll()
    public void refreshAll()

Remove and recreate all balloons. This is called automatically after a reload. 

# Details
In detail, the reload sends a Minecraft **[[BalloonRebuildConfigEvent]]**. If you need a sprecial behavior for you config section (and cannot use the ReloadRegistrations), your Plugin must listen to this event and adds your ConfigSection to the event (see below). After all ConfigSections are collected and verified, a second Event **[[BalloonRefreshAllEvent]]** is sent. This forces all Balloons (pets, walls etc.) to be recreated.

During startup the first reload is retarded one tick.

All Balloons needing a ChunckTicket are deferred a given time (see config startup/placingDelay) to let the ChunckTicket load the Chunk befor placing the balloon into it (see [[Bugs and Workarounds]]).

