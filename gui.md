# Overview
The player can use the command line to assign a pet to himself. But to give him more comfort, you can present him a GUI (Graphical User Interface) where he can select a pet from ("/balloon gui").

A GUI has a title and an ordered list of pets. In the Standard GUI, only pets where the player has the permission for are displayed.

The special thing about the GUI is, that you perform Text-Output to the player, so you have to define the text in several languages for the pets and gui elements according to your target audicence. Please see [[multilanguage]] for defining multilanguage text.

In a Standard GUI, the pets are orderd by their PetName (not by title). A Custom GUi can only be created using the API commands. 

In a Multi ConfigSection environment, the GUI-definition of the last (!) loaded section, which contains a GUI definition, is used.

# Parameters in the section "gui"
### title
This is the title of the GUI. The title is displayed in the top line of the GUI. 

### deassign
To provide the GUI with a deassign option, you must add this section to your GUI config. Please see [[gui deassign]] for more information.

### filer
Per default, unsed fields in the GUI are left empty. But if you want to use a filler icon Instead, you can define it here. Please see [[gui filler]] for more information.

# Example
    gui:
        title: "Pets"
        title_de: "Haustiere"
        deassign:
            title: "No pet"
            title_de: "Kein Haustier"
            description: "deassign the actual pet"
            description_de: "Schickt das aktuelle Haustier zurück in den Stall"
            icon: BARRIER
        filler:
            icon: LIGHT_GRAY_STAINED_GLASS_PANE

