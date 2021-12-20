# Overview
The Config Manager is the interface to the three configuration files "config.yml", "player.yml" and "messages.yml". If you are using the MultiSection-Feature, the functions here search across all sections.

# API functions
### findConfigPet
    public ConfigPet findConfigPet(String petName)
Get the pet with the given name as defined in the "pet" section of the config. If no pet with this name is found, `null` is returned. A pet is a global resource, so you cannot have two pets with the same name in different sections.

### getConfigPetNames
    public Set<String> getConfigPetNames()
Get the names of all existing pet definitions.

### getConfigSectionNames
    public Set<String> getConfigSectionNames()
Get a list of all configuration sections loaded. There is a default section "HeliumBalloon" which is loaded by default (if _loadLocalConfig_ is _true_) and contains the data from the HeliumBalloon's config.yml. Other sections can be loaded during a _BaloonRebuildConfigEvent_.

### findConfigTemplateInSection
    public ConfigTemplate findConfigTemplateInSection(String sectionName, String templateName)
Search a given Section for a template with the given name. The template can be used to setup you own Observers. See _addObserver()_ and the _QuickWallForHeliumBalloon_ Demo.

### findConfigRuleInSection
    public ConfigRule findConfigRuleInSection(String sectionName, String ruleName)
Search a given Section for a Rule with the given name. The rule can be used to create your own template on the fly.

### findConfigWorldsetInSection
    public ConfigWorldset findConfigWorldsetInSection(String sectionName, String worldsetName)
Search a given Section for a Worldset with the given name. The worldset can be used to create your own template on the fly.

### public String dumpConfigSection
    public String dumpConfigSection(String sectionName)
Get a dump of the configuration as string. The string has the same format in the config.yml, so you can paste it there fot later use. See the _DumpDemoForHeliumBalloon_ API-Demo.




