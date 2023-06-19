# Overview
When a reload is scheduled (e.g. using the API function _reload_) the following happens:
1. Send a BalloonRebuildConfigEvent (this Event) to reload the Confifuration
2. Send a BalloonRefreshAllEvent so that all Ballons are removed and recreated again

If you have you own config you want to publish to HeliumBalloon, you must listen to this Event and add you config using the _addSection_ function. If someone cancels this event, the complete old configuration remains untouched.

**Note:** Instead of listening to this event, you can use the "ReloadRegistration" in [[Reload Manager]].

# Functions
### getConfigHelper
    public ConfigHelper getConfigHelper()
Get the global ConfigHelper for this instance of HeliumBalloon. If you are running more than one instance of HeliumBalloon, you can use this object to decide if the event belongs to your instance.

### public boolean isInitial
    public boolean isInitial()
Flag if the event is sent during startup which means you don not need to call a `plugin.reloadConfig()` before.

### addSection
    public void addSection(ConfigSection newSection) throws BalloonException
Add a new ConfigSection to the list of used Sections. You create a new section by calling `ConfigHelper.buildConfigSectionFromFileSection` or `ConfigHelper.buildConfigSectionFromConfigFile`. 

### isCancelled
    public boolean isCancelled()
Check if another plugin has cancelled the Reload. In this case you don't need to perform any action, because the new configurations gets thrown away and HeliumBalloon continues to use the old configuration. There is no partial reload.

### setCancelled
    public void setCancelled(boolean isCancelled)
Cancel the Reload. You cannot undo a cancel. Possible Reasons for you to cancel a reload could be:
* The source for the configuration is not avail (e.g. File is missing or Database not avail)
* The configurations contains a Syntax Error and therefore cannot be loaded
* The load throws an exeption

### cancelWithReason
    public void cancelWithReason(BalloonException newReason)
If you have a reason why you cancel the reload, you can place it here. The Message will then pronted to the initiator.

# Example
The following example adds the content of it's own config.yml as ConfigSection to HeliumBalloon:

    @EventHandler(priority = EventPriority.NORMAL)
    public void BalloonEvent(BalloonRebuildConfigEvent event) {
        try {
            if (event.isCancelled()) {
                return;
            }
            plugin.reloadConfig();
            nyName = plugin.getName();
            mySection = plugin.getConfig().getRoot();
            ConfigSection newSection = new ConfigSection(myName, event.getConfigHelper(), mySection);
            event.addSection(newSection);
            } catch (BalloonException be) {
                be.printStackTrace();
                event.cancelWithReason(be);
            } catch (Exception e) {
                e.printStackTrace();
                event.cancelWithReason(new BalloonException(null, BalloonException.JAVA_EXCEPTION, null, e));
            }
    }

**Hint:** The local HeliumBalloon's config.yml is loaded with event priority LOW, so please dont use this priority for your ConfigSections.