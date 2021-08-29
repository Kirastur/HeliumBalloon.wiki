# Overview
A balloon is the base for all the other features (pets, walls etc.). 

# API Functions
### findBalloonByEntity
    public Balloon findBalloonByEntity(Entity entity)
If you have written a custom Event Handler and want to check if an affected Entity is part of a Balloon, you can use this function. If the given Entity does not belong to any Balloon, `null` is returned.

### addBalloon
    public void addBalloon(Balloon balloon) throws BalloonException
The Balloon Manager is the central managing instance for Ballons. You must register your Balloons to the Manager if you want to get them visiable.
Normally you do not need to register a ballon directly, please use the high level functions in [[Pet Manager]] or [[Wall Manager]] instead. But if you implement your own handlers, you can add a Balloon to the Balloon Manager using this function.

### getAllBalloons()
    public List<Balloon> getAllBalloons()
Get an immutable list of all Balloons currently registered at the Balloon Manager. To remove a Balloon, use `Balloon.cancel()`.

# Example
To create a new ballon and register it at the Balloon Manager, you can use the following code:

    HeliumBalloonAPI hbAPI = HeliumBalloonProvider.getAPI();
    ConfigTemplate template = hbAPI.findTemplate(templateName);
    balloonCompound = new CompoundPlayerBalloon(player, template);
    hbAPI.addBalloon(balloonCompound);


