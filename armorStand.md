# Overview
A template can contain one armor stand. An armor stand can carry another Minecraft block as load. The armor stand is invisible by default.

**Important:** Armor Stands are only valid for _rotators_. They are not build if the desired use is _pet_ or _wall_.

An amorStand can only rotate, it cannot change position or swing.



# Parameters in the section "templates.(TemplateName).armorStand"

### load
This represents the displayed load of the armorStand (the block mounted at the helmet slot). It's a subsection, where you can use the same parameters as in a single [[elements]] section. Please see the example below.

### x, y and z
_Default:_

    x: 0.0
    y: 0.0
    z: 0.0

Every template has a central position. This central position is defined by the "rotatos" section. But the armorStand can be positioned a bit outside the central position by defining the difference coordinates here.

### custom
_Default: empty_

# Example
The following describes a rotating emerald blocks. The itemStand carrying this block is invisible. 

    rules:
        demo8:
           rotatorPeriod: 100

    templates:
        demo8:
            rule: demo8
            armorstand:
               load:
                   material: EMERALD_BLOCK

    rotators:
        demorotator2:
            template: demo8
            worlds: ^world$
            x: -175
            y: 89
            z: 334
