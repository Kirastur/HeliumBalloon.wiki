# Overview
This plugin stores player-related data (the player's UUID and the pet he selected). We had to remove this personal information if the association is no longer needed. So this plugin deletes all information from players who has not logged in for a while.

This will help you to make your minecraft server GDPR (General Data Protection Regulation) and DSGVO (Datenschutzgrundverordnung) compliant.

You have the option to perform this purge manually by using "/balloon purge". But you can also use a scheduler to do this automatically once a day. The scheduler is enabled by default.

GDPR Config-Parameter are only read at startup.


# Parameters in the section "GDPR"
### keepPlayerDays
_Default: 30_

This defines the number of days the player-related information should be stored in "player.yml". If the player has not logged in for the given number of days, the entry will be deleted on the next purge. Set this to "0" do disable the automatic purge.


### runPurgeHour
_Default: 5_

Set the hour of the day the purge shoud run. Valid values are 0 to 23. The automatic purge run one a day at a random time inside the given hour.
