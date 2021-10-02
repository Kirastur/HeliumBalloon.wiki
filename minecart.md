# Overview
A template can contain one minecart. A minecart can carry another Minecraft block as load.

# Parameters in the section "templates.(TemplateName).minecart"

### load
This represents the displayed load of the cart. It's a subsection, where you can use the same parameters as in a single [[elements]] section. Please see the sample below.

### loadOffset
_Default: 6_

Set the high the load shoud be displayed above the cart.

### x, y and z
_Default:_

    x: 0.0
    y: 0.0
    z: 0.0

Every template has a central position. This central position is defined by the rule (_distanceFromPlayer_ and _angleFromPlayerDirection_). But the animal can be positioned a bit outside the central position by defining the difference coordinates here.

### custom
_Default: empty_


