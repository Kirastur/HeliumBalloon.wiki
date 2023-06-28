# Overview
A template defines a set of falling blocks and other objects which together are used for different purposes e.g. as a pet or a fake-wall. A template is identified by its name and must be unique across a configuration section.

# Parameters in the section "templates"
The section "templates" contains an unordered list of templates, identified by their TemplateName:

## Parameters in the section "templates.(TemplateName)"
### rule
_Default: The rule which is marked as "default"_

Set the rule for this template (see [[rules]]).

### worldset
_Default: The worldset which is marked as "default"_

Set the scope where this template is valid. (see [[worldsets]]). You cannot use this template in worlds which are not included in the worldset given here.

### oscillating
_Default: false_

Let the balloon swing up and down. The frequency and amplitude are taken from the rule.

### living
_Default: No living entity_

A template can contain a "living entity", e.g. a cat. This can be an animal, a villager or any other mob. Only one living entity is allowed (see [[living (animal)]]).

### blocks
_Default: No blocks_

A template can contain a set of "Falling Blocks"", e.g. a stone. Only one element-set is allowed, but the set can contain more than one block (see [[elements]]).

### minecart
_Default: No minecart_

A template contain a minecart. They can be loaded e.g. with an emerald block or a cartographic table. A minecart can me used as a pet or as rotator to let the load rotate (see [[minecart]]).

### armorstand
_Default: No armorstand_

An ArmorStand is immovable, so it can only be used as a rotator. The ArmorStand itself is invisible, so the players only see the object mounted at the head position (we call it "load" here). Even if the ArmorStand lets the load tilt in all directions, the DefaultRotator only uses a rotation based on the Y-Axis (see [[armorstand]]).

### custom
Default: empty

A string usable for custom template extensions. Pleas see the API for more information.

#  Note
The addon "Custom Heads for HeliumBalloon" adds a new element type "head".

# Example
The following template definition represents a caged Evoker:

    rules:
        demo1:
            highAbovePlayer: 0.2
            distanceFromPlayer: 1.5
            angleFromPlayerDirection: 180

    templates:
        demo1:
            rule: demo1
            living:
                type: EVOKER
                leash: true
            blocks:
                top:
                    material: GLASS
                    y: +1
                down:
                    material: GLASS

There are lots more demo example in the out-of-the-box HeliumBalloon's config.ýml
