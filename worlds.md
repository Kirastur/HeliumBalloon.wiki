# Overview
The player can summon a pet only in specific worlds. This does not affect walls or custom balloons.

You have an include-list and an exclude list. Worlds on the exclude-listz tape precedence over worlds on the include-list.

# Permissions in the section "worlds"
### worlds.includeAllWorlds
_Default: true_

If set to true, all wordls are included by default. This means you do not have to fillout the include-list. You can use the exclude-list to to define worlds where using a pet is not allowed.

### worlds.include
Set a list of worlds names where using a pet is allowed. World names are checked only at rutime, so the world do not need to exists during startup.

### worlds.exclude
Set a list of worlds names where using a pet is forbidden, regardless of the include-settings.

# Example
    worlds:
        includeAllWorlds: true
        include:
            - demoincludeworld
        exclude:
            - demoexcludeworld        




