### findBalloonByEntity
    public Balloon findBalloonByEntity(Entity entity)
If you have written a custom Event Handler and want to check if an affected Entity is part of a Balloon, you can use this function. If the given Entity does not belong to any Balloon, `null` is returned.

### addBalloon
    public void addBalloon(Balloon balloon) throws BalloonException
A balloon is the base for all the other features (pets, walls etc.). So there is normally no need to register a ballon directly. But if you implement your own handler, you can add a Balloon using this function.

Example:

    HeliumBalloonAPI hbAPI = HeliumBalloonProvider.getAPI();
    ConfigTemplate template = hbAPI.findTemplate(templateName);
    balloonCompound = new CompoundPlayerBalloon(player, template);
    hbAPI.addBalloon(balloonCompound);

### getAllBalloons()
    public List<Balloon> getAllBalloons()
Get an immutable list of all Balloons currently registered at the Balloon Manager. To remove a Balloon, use `Balloon.cancel()`.
