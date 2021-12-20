# Overview
After the configuration has changed, all Balloons are removed and must recreated again. To inform the plugins, that all balloons are removed, HeliumBalloon sends this event.

All Plugins using Observers are forced to create new Observers and register them with _addObserver_. There is no need to remove the old Observers, because HeliumBalloon has done this before this event is sent.

Balloons controlled by an integrated Manager (Pets, Walls and Rotators) are automatically recreated by their Manager.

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



