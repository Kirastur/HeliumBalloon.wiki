# Overview
A rotator is a ballon created at startup (or reload) on a fixed position with spinning arounts its y-axis. Since the rotators are build in the config, there is only a limited set of functions to control them at runtime.

# API functions
### getConfigRotatorlNames
    public List<String> getConfigRotatorlNames()
Get all rotators configuration which are declared in the system, regardless if they are currently in use.

### findConfigRotator
    public ConfigRotator findConfigRotator(String wallName)
Get the configuration of the rotator with the given name as loaded into the [[Config Manager]].

### getAllRotators
    public List<Rotator> getAllRotators()

Get a list of all rotators currently active.

### destroyRotator
    public void destroyRotator(Rotator rotator)
Removes a rotator. All rotators are created on load (via BalloonRefreshAllEvent). But you can manually remove a specific rotator.

### createRotator
    public Rotator createRotator(ConfigRotator configRotator, World world) throws BalloonException
Recreates a rotator after it has been destoyed with `destroyRotator`.  You can also add news rotators here if you build your own _ConfigRotator_ before. If HeliumBallon sends a BalloonRefreshAllEvent, the Rotator Manager removes all rotators not covered by the rebuilded configuration. In this case you need to listen to the Event and readd your custom rotator again.

