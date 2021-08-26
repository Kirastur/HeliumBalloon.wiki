A template defines a set of falling blocks and other objects which together are used for different purposes e.g. as a pet or a fake-wall. A template is identified by its name.

## template
A template contains the following entries:

### templates.(Name).rule
_Default: The rule which is marked as "default" (see [[rules]])_

Set the rule for this template.

### templates.(name).animal
_Default: No animal_

A template can contain a "living entity", e.g. a cat. Only one animal is allowed. For animal definitions see below.

### templates.(name).elements
_Default: No elements_

A template can contain a set of "Falling Blocks"", e.g. a stone. Only one element-set is allowed, but the set can contain more than one block. For element-set definitions see below.

### templates.(name).custom
Default: empty

A string usable for custom template extensions. Pleas see the API for more information.

## Animals


