# Overview
The Orchestrator is a "Manager of Managers". He is responsible to start the different Managers (subsystems) in the correct order an initialize them by registering the out-of-the-box listener, event handler etc.

The HeliumBalloonAPI is just a simple wrapper around the Orchestrator to have a centralized point for presenting selectecd funtions from all managers to the upper application.

If you customize one of the Managers, you had to override the appropriate "create..." function and instanciate your own version of the Orchestrator instead of using the default orchestrator.

Only one orchestrator can register itself an API. You you must set "passiveMode" to "true "in the config [[startup]] section and register yourself using "registerAPI"

# Functions
### registerAPI
    public final boolean registerAPI()
Register the API for this orchestrator. Return true if the registration was successful. If the return is false, another API is already registerd.

### unregisterAPI
    public final boolean unregisterAPI()
Unregister this orchestrator from the API. Return true if the unregistration was successful. If the return is false, the current orchestrator was not registered as API.

### disable
    public void disable()
Disable the current orchestrator. This includes stopping all current scheduled tasks, unregister listener and event handler etc. This function should be called from the plugin "onDisablle" function to perform a clean plugin shutdown.




