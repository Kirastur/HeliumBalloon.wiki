# Overview
A wall is a static ballon created at startup (or reload) with no movement. Since the walls are build in the config, there is only a limited set of functions to control them at runtime.

# API functions
### getConfigWallNames
    public List<String> getConfigWallNames()
Get all wall configuration which are declared in the system, regardless if they are currently in use.

### findConfigWall
    public ConfigWall findConfigWall(String wallName)
Get the configuration of the wall with the given name as loaded into the [[Config Manager]].

### getAllWalls
    public List<Wall> getAllWalls()
Get a list of all walls currently active.

### destroyWall
    public void destroyWall(Wall wall)
Removes a wall. All walls are created on load (via BalloonRefreshAllEvent). But you can manually remove a specific wall. 

### createWall
    public Wall createWall(ConfigWall configWall, World world) throws BalloonException
Recreates a wall after it has been destoyed with _destroyWall_. You can also add news walls here if you build your own _ConfigWall_ before. If HeliumBallon sends a BalloonRefreshAllEvent, the Wall Manager removes all walls not covered by the rebuilded configuration. In this case you need to listen to the Event and readd your custom wall again.

See the _QuickWallForHeliumBalloon_ Demo for an example.


	
	

