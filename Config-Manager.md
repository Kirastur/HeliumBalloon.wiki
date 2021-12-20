# Overview
The Config Manager is the interface to the three configuration files "config.yml", "player.yml" and "messages.yml". If you are using the MultiSection-Feature, the functions here search across all sections.

# API functions
### getConfigSectionNames
    public Set<String> getConfigSectionNames()
Get a list of all configuration sections loaded. There is a default section "HeliumBalloon" which is loaded by default (if _loadLocalConfig_ is _true_) and contains the data from the HeliumBalloon's config.yml. Other sections can be loaded during a _BaloonRebuildConfigEvent_.

public String dumpConfigSection(String sectionName)
public ConfigWorldset findConfigWorldsetInSection(String sectionName, String worldsetName)
public ConfigRule findConfigRuleInSection(String sectionName, String ruleName)
public ConfigTemplate findConfigTemplateInSection(String sectionName, String templateName)
public ConfigPet findConfigPet(String petName)
public Set<String> getConfigPetNames()




### findConfigPet
    public ConfigPet findConfigPet(String petName)
Get the pet with the given name as defined in the "pet" section of the config. If no pet with this name is found, `null` is returned.

### getConfigPetNames
    public Set<String> getConfigPetNames()
Get the names of all existing pet definitions.

