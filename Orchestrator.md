# Overview
The Orchestrator is the "Manager of Managers". He is responsible to start the different Managers (subsystems) in the correct order an initialize them by registering the out-of-the-box listener, event handler, scheduled tasks etc.

The HeliumBalloonAPI is just a simple wrapper around the Orchestrator to have a centralized point for presenting selectecd funtions from all managers to the upper application.

If you customize one of the Managers, you had to override the appropriate "create..." function and instanciate your own version of the Orchestrator.

Only one orchestrator can register itself an API. You you must set "passiveMode" to "true "in the config [[startup]] section and register yourself instead using "registerAPI".

The HeliumPlugin itself enables on STARTUP. If you replace the API resp. Orchestrator with you own one, please do this in STARTUP also, so all other plugings relying on a functional HeliumBalloon API can trust on this at POSTWORLD.

# Functions
### registerAPI
    public final boolean registerAPI()
Register the API for this orchestrator. Return true if the registration was successful. If the return is false, another API is already registerd.

### unregisterAPI
    public final boolean unregisterAPI()
Unregister this orchestrator from the API. Return true if the unregistration was successful. If the return is false, the current orchestrator was not registered as API.

### disable
    public void disable()
Disable the current orchestrator. This includes stopping all current scheduled tasks, unregister listener and event handler etc. This function should be called from the plugin "onDisable" function to perform a clean plugin shutdown.

# Example
In this example you want to enhance the Wall Manager. For this you must perform the following steps:

1. Write your own object "EnhancedWallManager" as inheritation of the HeliumBalloon WallManager object.
2. Inherite the HeliumBalloon Orchestrator and overwrite the "createWallManager" function. Name the new object e.g. "EnhancedOrchestrator".
3. Change "passiveMode" to "true "in the configuration.
4. In the plugin "onEnable" function implement the following code:

onEnable:

    EnhancedOrchestrator myOrchestrator = new EnhancedOrchestrator(this);
    HeliumBalloonAPI api = new HeliumBalloonAPI(myOrchestrator);
    HeliumBalloonProvider.setAPI(myAPI);

# Commands
The "/balloon" command is implemented by using only API functions. Sou you can use all existing commands with you custom orchestrator.







