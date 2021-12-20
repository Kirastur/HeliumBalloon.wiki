# Overview
A wall is a static ballon created at startup (or reload) with no movement. Since the walls are build in the config, there is only a limited set of functions to control them at runtime.

# API functions
### getAllWalls
    public List<Wall> getAllWalls()

Get a list of all walls currently active.

### destroyWall
    public void destroyWall(Wall wall)
Removes a wall. All walls are created on load (via BalloonRefreshAllEvent). But you can manually remove a specific wall. 

### createWall
    public Wall createWall(ConfigWall configWall, World world) throws BalloonException
Recreates a wall after it has been destoyed with _destroyWall_.


	
	

