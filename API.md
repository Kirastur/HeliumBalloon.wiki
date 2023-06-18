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

# API-Provider

Before you can use the API, you must fetch the API-Object first:

    HeliumBalloonAPI hbAPI = HeliumBalloonProvider.getAPI();

**Important:** If your pluging loads in POSTWORLD, you can be sure the API is set. If you want to replace the whole API (start HeliumBalloon in passive mode), set the API in STARTUP.

The API is build on top of subsystems, called "managers". Every manager exports its own set of functions to the API. Please select a Manager from the right navigator pane to get more information about a specific manager and their API functions.


