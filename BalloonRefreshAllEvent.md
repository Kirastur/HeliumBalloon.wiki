# Overview
After the configuration has changed, all Balloons must checked against the new config. This covers the following situations:
* The new config has a new balloon added, which must be created
* The new config has changed the behaviour of an existing balloon, so the balloon must removed and recreated again
* The new config does not longer contain a specific balloon, so it must removed.

Hints:
* If you are shure that the configuration of a balloon is not affected by the previous reload, you can ignore the event
* The Balloons controlled by an internal Manager (Pets, Walls, Rotators) are always removed and recreated
* Observers not touched by an internal Manager or EventHandler will remain in their previous state (a refreshAll does not automatically remove all Observers)
* A BalloonRefreshAllEvent is automatically sent afer a successfull [[BalloonRebuildConfigEvent]]. In the current implementation it's not designed to send a BalloonbRefreshAllEvent for another reason.

All Plugins using Observers are asked to remove their own Observers, and create new Observers and register them with _addObserver_.

# Functions
This event has no functions and is not cancellable.

# Example
    @EventHandler(priority = EventPriority.NORMAL)
    public void BalloonEvent(BalloonRefreshAllEvent event) {
        api = HeliumBalloonProvider.getAPI();
        ConfigTemplate template = api.findConfigTemplateInSection(SECTION_NAME, TEMPLATE_NAME);
        ConfigWall configWall = new ConfigWall("DemoWall", "DemoWall", template, location);
        api.createWall(configWall, location.getWorld());
    }

See the _QuickWallForHeliumBalloon_ API-Demo for more information.



