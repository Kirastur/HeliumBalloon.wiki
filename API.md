# Maven

Before you can use the API, you must first include the _HeliumBalloon_ Artifact into your plugin build. For this you must add the following lines to your _pom.xml_ file.

    <repositories>
        ....
        <!-- This adds the Polarwolf repository to the build -->
        <repository>
            <id>polarwolf-repo</id>
            <url>https://polarwolf.de/mvn-repo/</url>
        </repository>
    </repositories>

    <dependencies>
        ....
        <!--This adds HeliumBalloon to the build -->
        <dependency>
            <groupId>de.polarwolf</groupId>
            <artifactId>HeliumBalloon</artifactId>
            <version>2.0</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>



The HeliumBalloon plugin has a powerfull API.
Before you can use the API, you must fetch the API-Object first:

    HeliumBalloonAPI hbAPI = HeliumBalloonProvider.getAPI();

**Important:** Don't get the API object once at startup and store it forever. If another plugin enhances HeliumBalloon by using its own orchestrator, the API will change after plugin-start. So please fetch the current API-object every time you use it.

The API can be `null` if the PassiveMode is activated in the config and the lateron plugin has not yet registered its own orchestrator as API.

The API is build on top of subsystems, called "managers". Every manager exports its own set of functions to the API. Please select a Manager from the right navigator pane to get more information about a specific manager and their API functions.


