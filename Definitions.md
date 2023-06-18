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
* blocks
* living
* minecart

Note: The AddOn "Custom Heads for HeliumBalloon" adds "head".

### listElementDefinitions()
    public List<ElementDefinition> listElementDefinitions()
List al known element definitions.

### addElementDefinition
    public void addElementDefinition(ElementDefinition elementDefinition)
Add a new element definition.







