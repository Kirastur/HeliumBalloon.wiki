# Overview
Pets, Walls etc. are based on templates. You can limit a template to specific worlds. This has some advantages:
* You can place a wall in all worlds matching a Regex expressions (e.g. in a multiverse environment) with a single definition
* The pet can changes its template if the player moves from one world to another (e.g. a cat in normal world and a ghast in nether)

You have a include parameters and an exclude-list. Worlds on the exclude-list take precedence over worlds added with one of the include parameters.

# Parameters in the section "worlds"
### includeAllWorlds
_Default: true_

If set to true, all wordls are included by default. This means you do not have to fillout the include-list. You can use the exclude-list to to define worlds where using a pet is not allowed.

### include
Set a list of worlds names where using a pet is allowed. World names are checked only at rutime, so the world do not need to exists during startup.

### exclude
Set a list of worlds names where using a pet is forbidden, regardless of the include-settings.

# Example
The following example will allow pets on the default overworld ("world"), but forbide them in the nether and the end.

    worlds:
        includeAllWorlds: false
        include:
            - world
        exclude:
            - world_nether
            - world_the_end




