# Overview
The player can use the command line to assign a pet to himself. But to give him more comfort, you can present him a GUI (Graphical User Interface) where he can select a pet from ("/balloon gui").

A GUI has a title and an ordered list of pets. Only pets where the player has the template permission for are displayed.

The special thing about the GUI is, that you perform Text-Output to the player, so you have to define the text in several languages according to your target audicence. Please see [[multilanguage]] for defining multilanguage text.

# Parameters in the section "gui"
### title
This is the title of the GUI. The title is displayed in the top line of the GUI. 

### items
To let a template displayed in the GUI, you must define it as a GUI-Item. The Item Name is used as the sort order of the list. Only GUI-Items (templates) the player has permission for are dislayed. Plase see [[gui item]] for the style definition of a GUIU item.

### deassign
To provide the GUI with a deassign option, you must add this section to your GUI config. Please see [[gui deassign]] for more information.

# Example
    gui:
        title: "Pets"
        title_de: "Haustiere"
        deassign:
            title: "No pet"
            title_de: "Kein Haustier"
            description: "deassign the actual pet"
            description_de: "Schickt das aktuelle Haustier zurück in den Stall"       
        items:
            demo1:
                template: demo1
                title: "Caged Evoker"
                title_de: "Gefangener Magier"
                description: "Look what I have captured"
                description_de: "Seht her was ich gefangen habe"
                icon: GLASS
            demo2:
                template: demo2
                title: "Lantern"
                title_de: "Laterne"
                description: "Flying lantern"
                description_de: "Fliegende Laterne"
                icon: LANTERN
