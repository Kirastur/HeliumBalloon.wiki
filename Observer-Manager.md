# Overview
A Observer is the base for all the other features (pets, walls etc.). This is the real "Core" or "Heart" of HeliumPlugin. 

# API functions
### findObserverByEntity
    public Observer findObserverByEntity(Entity entity)
Search for the observer of a given entity. If you have written a custom Event Handler and want to check if an affected Entity is part of a Balloon, you can use this function. If the given Entity does not belong to any Balloon, _null_ is returned.

### addObserver
    public void addObserver(Observer observer) throws BalloonException
The Observer Manager is the central managing instance for Observers resp. Balloons. You must register your Observer to the Manager if you want to get them visiable.
Normally you do not need to register an Observer directly, please use the high level functions in [[Pet Manager]] or [[Wall Manager]] instead. But if you implement your own handlers, you can add a Observer to the Observer Manager using this function. Please see the _QuickWallForHeliumBalloon_ and _NPCFollowerForHeliumBalloon_ API-Demos.

### getAllObservers()
    public List<Observers> getAllObservers()
Get an immutable list of all Observers currently registered at the Observer Manager. To remove an Observer, use _Observer.cancel()_.

# Example
To create a new ballon and register it at the Balloon Manager, you can use the following code:

    HeliumBalloonAPI hbAPI = HeliumBalloonProvider.getAPI();
    ConfigPet pet = hbAPI.findConfigPet(petName);
    ConfigTemplate template = pet.findTemplate(player.getWorld());
    for (ConfigPart myPart : template.getParts()) {
        Observer myObserver = new PetObserver(player, template, myPart, null);
        hbAPI.addObserver(myObserver);
    }

The new balloon follows the player (because it's of type _PetObserver_). It does not have an oscillator (the last param in the constructor is _null_). The balloon is not persistent and will be deleted if the player leaves the world.
