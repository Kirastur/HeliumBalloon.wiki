You can define a text (e.g. message) in more than one language. When the text should be sent to a player, the plugin query the language (locale) of the player and tries to load a language-specific text. For this, simply add the locale-code at the end of the original attribute, separated by a "_".

    demotext: "text in english"
    demotext_de: "Text in deutsch"
    demotext_de_de: "Text in deutsch für Deutschland"

The system first tries to resolve the complete 5-digit localce string ("de_de"). If no atribute is found, the right three chars are cut off and an attribute with the shorten name ("de") is searched. If also not found, the normal attribute is taken.

The Attribute "demotext" is only an example here. The Multilanguate Tetx feature is avail for the following config options:

* GUI Menu (Title) and GUI items (see [[gui]] and [[gui item]])
* Messages send to the Player or CommandSender as response for a command (see [[messages]])

The following are **NOT** participating in multilanguage:

* Names (rule-name, template-name, wall-name etc.)
* Messages sent only to the server console
* Debug messages
 