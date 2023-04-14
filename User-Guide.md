Below are the system guides to use and understand MORTI.


# HUD
The heads-up-display (HUD) displays the most important vitals about the astronaut and suit. These vitals include: heart rate, temperature, time remaining due to oxygen, time remaining due to water, and time remaining due to battery. The HUD also includes the EVA time as well as longitude and latitude of the astronaut. The HUD also includes a warning system that only displays when a biometric value drops below or rises above the expected range. This is implemented to warn the astronaut of a biometric system that may be having an issue. The values of the HUD and the values that get checked by the warning display are values that are shared from the telemetry stream and implemented to display as text.

# Menus
The menus involved in MORTI are hand menus implemented with MRTK3. A rotation of the left wrist upwards will display the menu and allow a submenu to be selected with the pointing action in the HoloLens. This is an easy motion to make with the limited movement allowed in a spacesuit. The four submenus that are able to be selected from are biometrics, settings, mission log, and navigation.

## Biometrics
The biometrics menu is two separate pages and includes all of the information the there is to know about the suit. It includes items like the oxygen percentage and the cooling fan speed. It is important for the user to have all the information readily accessible and this is what this menu is meant for. There is a next page, previous page and home page button that is pressable with the pointing action with the HoloLens, this allows for the traversal between pages and back to the home page.

## Settings
The settings submenu allows the user to change things like the contrast and size of their HUD to allow the experience to be catered to the user. 
TODO: Insert more of what the settings menu does here.

## Mission Tasks
TODO: Put what and how the mission log works here.

### Egress
TODO: Detail egress

### Rover Navigation
TODO: Input how rover navigation here

### Geological Scanner
TODO: Enter rock scanning stuff

## Navigation
The navigation menu includes an option to open the mini-map, delete the placed pins (pins discussed above), and the ability to control the rover with the navigation. The mini map shows the users position relative to the placed pins and the starting position of the user. This allows for easier traversal with directionals and reference points. The deletion of pins allows the decluttering of the world space by the user within the navigation menu. 

### Pin Placing
TODO: Detail pin placing

# TODO: Insert more functionality



