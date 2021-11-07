# Overview
The Config Manager is the interface to the three configuration files "config.yml", "player.yml" and "messages.yml". If you are using the MultiSecation-Feature, the functions here search across all sections.

# API functions
### findConfigPet
    public ConfigPet findConfigPet(String petName)
Get the pet with the given name as defined in the "pet" section of the config. If no pet with this name is found, `null` is returned.

### getConfigPetNames
    public Set<String> getConfigPetNames()
Get the names of all existing pet definitions.

