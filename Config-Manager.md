# Overview
The Config Manager is responsible for all configuration information. Normally this is the information stored in the three configuration files "config.yml", "player.yml" and "messages.yml". But you can use the API to add informationen from other sources, e.g. from your own plugin config.yml. Every source is called a "Section". Pets, Walls Rotators and GUI are global and must have a global unique name, where the others (Worldset, Rules and Templates) are only local.

# API functions
### getConfigSectionNames
    public List<String> getConfigSectionNames()
Get a list of all sections loaded into HeliumBaloon. As Section represents a part of a file where the [[Reload Manager]] has loaded the configuration from. Roles and Templates are only local to the section where pets, rotators and walls are global resources.

### findSection(String sectionName)
    public ConfigSection findSection(String sectionName)
Get a ConfigSection with the given name. See the chapter below how you can use this object.

### dumpConfigSection
    public String dumpConfigSection(String sectionName)
Get a textual export of the configuration as string. The string has the same format an used in the config.yml, so you can paste it there for later use. See the _DumpDemoForHeliumBalloon_ API-Demo.

### getBalloonNames
    public List<String> getBalloonNames(BalloonDefinition balloonDefinition)
Get a list of all Balloons of the given type. See [[Definitions]] for more information about balloon types.

### findBalloon
    public ConfigBalloon findBalloon(String balloonName)
Find a balloon with the given name, regardless of its type. 

### getConfigHelper
    public ConfigHelper getConfigHelper()
Get the global ConfigHelper-Object for this instance. You need to pass-through this object if you want to create a section, template or balloon on the fly.

# Section
A section is a goup of rules, templates and balloons loaded from the same source. The section object delivers the following methods to access its content:

### getName
    public String getName()
Get the unique name of this section.

### getFullName()
    public String getFullName()
Get the full name of this section. A fullname may include the filepath.

### findWorldset
    public ConfigWorldset findWorldset(String worldsetName)
Find a worldset with the given name,. See [[worldsets]]. Returns NULL if no worldset with the given name exists.

### getDefaultWorldset
    public ConfigWorldset getDefaultWorldset() throws BalloonException
Get the default worldset for this section. Throws an exception is no worldselt is set as default.

### getWorlsetNames
    public List<String> getWorlsetNames()
Get a list of all worldsets declared in this section.

### findRule
    public ConfigRule findRule(String ruleName)
Find a rule with the given name. See [[rules]]. Returns NULL if no rule with the given name exists.

### getDefaultRule()
    public ConfigRule getDefaultRule() throws BalloonException {
Get the default rule for this section. Throws an exception is no rule is set as default.

### getRuleNames
    public List<String> getRuleNames()
Get a list of all rules declared in this section.

### findTemplate
    public ConfigTemplate findTemplate(String templateName)
Find a template with the given name. See [[templates]]. Returns NULL if no template with the given name exists.

### getTemplateNames
    public List<String> getTemplateNames()
Get a list of all templates declared in this section.

Note: There is no "default" template.

### findBalloon
    public ConfigBalloon findBalloon(String balloonName)
Find a balloon with the given name, regardless of the type. See [[pets]], [[walls]] and [[rotators]]. Returns NULL if no balloon with the given name exists.

### hasBalloon
    public boolean hasBalloon(ConfigBalloon balloonToTest)
Test if the given balloon belongs to this section.

### getGuiMenu
    public ConfigGuiMenu getGuiMenu()
Get the GUI Menu declared in this section. See [[gui]].

