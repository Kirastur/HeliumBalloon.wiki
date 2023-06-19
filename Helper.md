In some situations an object (e.g. ConfigSection, BehaviorDefinition) needs to access the HeliumBalloon Backend. For this we use Helper-Objects which delivers functions not exported as normal API calls. They are given as parameter from the calling object or can be acquired form the API.

# ConfigHelper
The ConfigHelper delivers funtions to assist you with setting up the config section during reload. You can get the ConfigHelper from the [[BalloonRebuildConfigEvent]].

### getAdditionalRuleParams()
    public List<HeliumParam> getAdditionalRuleParams()
You can extend HeliumBalloon with additional obervers and oscillators. These objects may need additional roole parameters not included in `ParamRule`. Each _behavior_ can declare additional rule params. See [[Definitions]]. With the function here you can query all registered additional rule params, e.g. for performing a syntax check.

### getValidElementConfigParams
    public List<HeliumParam> getValidElementConfigParams()
You can extend HeliumBalloon with additional elements. With the function here you can query all parameters allowed in the root-part of a template. See [[Definitions]].

### listElementDefinitions
    public List<ElementDefinition> listElementDefinitions()
Get a list of all registered elements types ("blocks", "living" etc.). Needed e.g. for compatibility checks.

### hasBehavior
    public boolean hasBehavior(String name)
Check if a behavior with the given name exists.

### getBehaviorDefinition
    public BehaviorDefinition getBehaviorDefinition(String name) throws BalloonException
Get the bevahior with the given name. An exeption is thrown if the behavior does not exists. Needed because the ballon config has a link to the behavior itself and not only to its name.

### listBehaviorDefinitions()
    public List<BehaviorDefinition> listBehaviorDefinitions()
Get a list of all registered behaviors. See [[Definitions]].

### getValidBalloonConfigParams
    public List<HeliumParam> getValidBalloonConfigParams()
Get a list of all params valid in the config for ballons ("pets", "walls", "rotators" etc.). Needed e.g. for compatibility checks.

### List<BalloonDefinition> listBalloonDefinitions();
    public List<BalloonDefinition> listBalloonDefinitions()
Get a list of all registered Balloons. See [[Definitions]].

### buildConfigSectionFromFileSection
    public ConfigSection buildConfigSectionFromFileSection(
        String sectionName, ConfigurationSection fileSection)
        throws BalloonException;
Load a ConfigSection from a given place. The name must be unique. Use this function instead of creating the a new `ConfigSection` object directly.

### buildConfigSectionFromConfigFile
    public ConfigSection buildConfigSectionFromConfigFile(Plugin fileOwnerPlugin)
        throws BalloonException;
Load a ConfigSection from a plugin's default config.yml. Use this function instead of creating the a new `ConfigSection` object directly.

# BehaviorHelper
On Element creation the default element object calls the behavior, so the behavior can customize the element. Per default the behavior sends a [[BalloonBlockDataCreateEvent]] and a [[BalloonElementCreateEvent]], so 3rd party plugins can listen to it and make changes (see the [[AxolotlForHeliumBalloon]] demo). For this, the behavior must access the HeliumBalloon backend to initiate the events.

### modifyBlockDataDefault
    public void modifyBlockDataDefault(Element element, BlockData blockData)
Send a [[BalloonBlockDataCreateEvent]].

### modifyElementDefault
    public void modifyElementDefault(Element element)
Send a [[BalloonElementCreateEvent]].

