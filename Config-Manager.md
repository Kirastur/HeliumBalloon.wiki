# Overview
The Config Manager is the interface to the three configuration files "config.yml", "player.yml" and "messages.yml".

# API functions
### findRule
    public ConfigRule findRule(String ruleName)
Get the rule with the given name as defined in the "rules" section of "config.yml". If no rule with this name is found, `null` is returned.

### getRuleNames
    public Set<String> getRuleNames()
Get the names of all existing rules.

### findTemplate
    public ConfigTemplate findTemplate(String templateName)
Get the template with the given name as defined in the "templates" section of "config.yml". If no template with this name is found, `null` is returned.

### getTemplateNames()
    public Set<String> getTemplateNames()
Get the names of all existing templates.

### hasWorld
    public boolean hasWorld(String worldName)
The player is allowed to have a pet only in specific worlds. The allowed worlds are set in the "worlds" section of "config.yml". With this function you can check if a world (specified by its worldname) is allowed to have pets. If a player moves to a non-allowed world, the pet is removed (but the assign is still there), and when he returns back to an allowed word, the pet is attached again.

### hasPlayerPersistentPet
    public boolean hasPlayerPersistentPet(UUID playerUUID)
The association between player and pet is stored in the "player.yml" file. In that file each player is identified by its UUID. With this function you can check if a player has an entry there. To get the content of the entry, please see [[Pet Manager]].

### reload
    public void reload() throws BalloonException
Reloads the rules, templates, walls and GUI settings from "config.yml" and updates all current pets, walls etc. The old rules etc. are thrown away if successfull. If the new configurations contains a syntax error, the old config is farther used.


