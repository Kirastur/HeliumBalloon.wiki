# API functions
### public boolean isDebug
    public boolean isDebug()
This plugin can printout additional debug messages to the console. With this function you can query the actual debug settings.

### setDebug(boolean debug)
    public void setDebug(boolean debug)
Enable or disable console debug messages. See "/balloon debugenable" and "/balloon debugdisable".

### registerModifier
    public void registerModifier(SpawnModifier newSpawnModifier)
Register a new SpawnModifier to customize the [[elements]]. Please see the [[Advanced Topics]] for mor information.

### unregisterModifier
    public void unregisterModifier(SpawnModifier oldSpawnModifier)
Removes an registered SpawnModifier.

### getMessage
    public String getMessage(CommandSender sender, Message messageId, String replacementString)
Get one of the predefined messages. Since the messages can be defined in multiple languages, you can handover a CommandSender or Player to gert the correct locale. Some messages has a single replacement field, so you can provide the substitution string as well. See [[messages]] for more information.

### purgeOldPlayers
    public int purgeOldPlayers()
Start a manual run of the [[GDPR (DSGVO)]] purge to cleanup the player<->pet association and remove them from the "player.yml" file.

### isDisabled()
    public boolean isDisabled()
Sanity check to test if the orchestrartor has already shut down the API.

