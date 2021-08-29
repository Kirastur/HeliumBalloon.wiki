# Overview
The "startup" configuration is only read at startup. It contains setting about the general plugin behaviour.

# Permissions in the section "startup"
### startup.passiveMode
_Default: false_

In normal operation mode the HeliumBalloon plugin initialize the Java objects on startup and register itself for the API. If you are an advanced software developer and and want to build you own Java objects on top of HeliumBalloon, you neeed a custom orchestrator. Since only one orchestrator can register ifself as an API, you must inhibit the out-of-the-box orchestrator to do this. This is controlled by setting the passiveMode.


### startup.debug
_Default: false_

You can control the output of debugmessages to the cosole using the "/balloon debugenable " and "/balloon debugdisable" commands. But some actions (e.g. building fake-walls) is done at startup, so you need an initial debug settings. 

