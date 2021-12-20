# Overview
The "startup" configuration is only read at startup. It contains setting about the general plugin behaviour.

# Parameters in the section "startup"
### passiveMode
_Default: false_

In normal operation mode the HeliumBalloon plugin initialize the Java objects on startup and register itself for the API. If you are an advanced software developer and and want to build you own Java objects on top of HeliumBalloon, you neeed a custom orchestrator. Since only one orchestrator can register ifself as an API, you must inhibit the out-of-the-box orchestrator to do this. This is controlled by setting the passiveMode.

### loadLocalConfig
_Default: true_

Specify if the plugin should load secton information (Templates, Pets, Walls etc.) from the HeliumPlugin's config.yml. Normally this is set to true. But if you implement your own config handler (e.g. using a database) you can set this to false.

### warnOnWrongPurpose
_Default: true_

Pets walls etc. are based on templates. According to the parts a template can contain (e.g. Falling Blocks, LivingEntiries, ArmorStands etc.) a template can not be fully compatible with the desired use. If a template contains a part not suitable for a given purpose (e.g. an ArmorStand cannot be used as a pet), this parts are silently passed over during balloon creation. The Config Loader can detect this incompatibes and warn on start or reload.

### debug
_Default: false_

You can control the output of debugmessages to the cosole using the "/balloon debugenable " and "/balloon debugdisable" commands. But some actions (e.g. building fake-walls) are done at startup, so you need an initial debug settings.

### placingDelay
_Default: 3_

There is a timegap on the server between requesting a specific place on the map, and the availability of this place. This is important if you want to position a Wall or Rotator there, but no player has activated this place of the map after reload by staying in there. So we must wait after requesting the ChunkTicket and before we can spawn the Entities there. Here you define this delay in seconds. The optimal settings depends on your server.

### exceptionQuota
_Default: 10_

This plugin has a scheduler to check all balloons periodically. If the number of exceptions during a timeframe reaches this value the plugin disables itself for security.
