# Overview
HeliumBalloon has a "Dump" where you can printout the complete runtime config. This dump has the same style as you use in the plugin's config.yml.

This Demo demonstrates, how you can create a dump and use this dump to build a new config file, and then load this config file back to  HeliumBalloon.

# Example
To learn how to use dumps, do the following:
1. Take care that no other plugins using the HeliumBalloon API exists on your server.
2. Start you minecraft server with default HeliumBalloon configuration.
3. Enter "balloon dumpconfig" on the console.
4. Copy the output and append it to the Demo-Plugin's  config.yml file (the text starts with "HeliumBalloon: {", and ends wit "}").
5. Goto HeliumBalloon config and set "loadLocalConfig" to false.
6. Restart your minecraft server.

As a result you can see:
A. Because of "localLocalConfig" the default configuration is not loaded.
B. Because you have copied the dump into this file, the configuration gets loaded from here.
C. Finally you will have the same configuration as before, but loaded from a different place.

To rollback this demo, do the folowing:
1. Remove this plugin from your minecraft server.
2. Switch "loadLocalConfig" back to "true" in your HeliumBalloon config.

# SourceCode
The Code is available on Github: https://github.com/Kirastur/DumpDemoForHeliumBalloon

