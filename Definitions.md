# Overview
As described fore, the HeliumBalloon is separated onto three layerd:

1. Elements (Falling Blocks, Living Entities, Armoerstand etc.)
2. Behaviord (Observers, Oscillators, Movement)
3. Balloons (pets, walls, rotators)

For each of this layers you have the opportunity to add additional types. For example adding Custom Heads as elements. Or adding a new type of Balloons following a NPC. To register a new type, you need to implement the approprieate "Definition" interface. Please see the [[Java Examples]] for more information. In this chapter we will focus on the API commands to register such new types.

# Element Manager
### findElementDefinition
    public ElementDefinition findElementDefinition(String definitionName)
Find an element definition with the given name. Predefined element types are:
* armorstand
* block (a falling block)
* blocks (a compound of single falling blocks)
* living (a living entity like a cat)
* minecart
* head (in AddOn "Custom Heads for HeliumBalloon")

### listElementDefinitions()
    public List<ElementDefinition> listElementDefinitions()
List al registered element definitions.

### addElementDefinition
    public void addElementDefinition(ElementDefinition elementDefinition)
Add a new element definition.


# Behavior Manager
### findBehaviorDefinition
    public BehaviorDefinition findBehaviorDefinition(String definitionName)
Find a behavior definition with the given name. Predefined behavior types are:
* following (used for pets)
* fixed (used for walls and rotators)
* head (in AddOn "Custom Heads for HeliumBalloon")
* npcfollowing (in Addon "NPC Follower for HeliumBalloon")
* pendulum (in the "Pendulum for HeliumBalloon" Demo)

### listBehaviorDefinitions
    public List<BehaviorDefinition> listBehaviorDefinitions()
List all registered behavior definitions.

### addBehaviorDefinition
    public void addBehaviorDefinition(BehaviorDefinition behaviorDefinition)
Add a new behavior definition.

### getBehaviorHelper
    public BehaviorHelper getBehaviorHelper()
Get the global BehaviorHelper-Object for this instance. You need to pass-through this object if you want to create a new behavior.

# Balloon Manager
### findBalloonDefinition
    public BalloonDefinition findBalloonDefinition(String definitionName)
Find a balloon definition with the given name. Predefined balloon types are:
* pets
* walls
* rotators
* npcfollowers (in AddOn "NPC Follower for HeliumBalloon")

### listBalloonDefinitions()
    public List<BalloonDefinition> listBalloonDefinitions()
List al registered balloon definitions.

### addBalloonDefinition
    public void addBalloonDefinition(BalloonDefinition balloonDefinition)
Add a new balloon definition.

# Compatibility Manager
If you define you own element type, behavior or balloon, you **must** declare wo this other types you new type is compatible. For example an armorstand can't move, so it's only compatible to rotators. 

### isCompatible
    public boolean isCompatible(ElementDefinition elementDefinition,
                                BehaviorDefinition behaviorDefinition,
                                BalloonDefinition balloonDefinition)
Checks if the given combination of element, behavior and balloon is declared as compatible.

### addCompatibility
    public void addCompatibility(ElementDefinition elementDefinition,
                                 BehaviorDefinition behaviorDefinition,
                                 BalloonDefinition balloonDefinition)
Register an new compatibility.

Note: There is no config option in config.yml to add compatibility manually, so it's the job of your plugin to declare to which your expansion is compatibe. 
