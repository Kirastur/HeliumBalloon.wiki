# Overview
Pets, Walls etc. are based on templates. You can limit a template to specific worlds. This has some advantages:
* You can place a wall in all worlds matching a Regex expressions with a single definition (e.g. in a multiverse environment):
* The pet can changes its template if the player moves from one world to another (e.g. a cat in the normal world and a Magma Cube in the nether):

You have an include parameters and an exclude-list. Worlds on the exclude-list take precedence over worlds added with one of the include parameters. The worldsets declared here are then used in the template definitions. The worldset name must be unique across a configuration section.

# Parameters in the section "worldsets"
### includeAllWorlds

If set to true, all wordls are included by default. This means you do not have to fillout the include-list. You can use the exclude-list to to define worlds where using a pet is not allowed.

### include
Set a list of worlds names where using a pet is allowed. World names are checked only at rutime, so the world do not need to exists during startup.

### exclude
Set a list of worlds names where using a pet is forbidden, regardless of the include-settings.

### includeRegex
Sometimes you have more instances of a world (e.g. as a PvP Arena), so you define the allowed world as RegEx expression here. If you are not familiar with Regex, simply take the worldname and put a "^" in front of the name and a "$" after the name.

# Example
### Allow for overworld and set as default
The following example authorize the template using this worldset for all worlds except _nether_ and _the end_. Furthermore it sets this worldset to default, so all templates where a specific worldset is not set will use this worldset.

    worldsets:
        default:
            isDefault: true
            includeAllWorlds: true
            excludeWorlds:
                - world_nether
                - world_the_end

### Include with Regex
The following example will allow the templates only on worlds starting with "PVP".

    worldsets:
        PvP:
            includeRegex: ^PVP
