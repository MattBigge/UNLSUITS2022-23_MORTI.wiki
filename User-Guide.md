Below are the system guides to use and understand MORTI.


# HUD
The heads-up-display (HUD) displays the most important vitals about the astronaut and suit. These vitals include: heart rate, temperature, time remaining due to oxygen, time remaining due to water, and time remaining due to battery. The HUD also includes the EVA time as well as longitude and latitude of the astronaut. The HUD also includes a warning system that only displays when a biometric value drops below or rises above the expected range. This is implemented to warn the astronaut of a biometric system that may be having an issue. The values of the HUD and the values that get checked by the warning display are values that are shared from the telemetry stream and implemented to display as text.

# Menus
The menus involved in MORTI are hand menus implemented with MRTK3. A rotation of the left wrist upwards will display the menu and allow a submenu to be selected with the pointing action in the HoloLens. This is an easy motion to make with the limited movement allowed in a spacesuit. The four submenus that are able to be selected from are biometrics, settings, mission log, and navigation.

## Biometrics
The biometrics menu is two separate pages and includes all of the information the there is to know about the suit. It includes items like the oxygen percentage and the cooling fan speed. It is important for the user to have all the information readily accessible and this is what this menu is meant for. There is a next page, previous page and home page button that is pressable with the pointing action with the HoloLens, this allows for the traversal between pages and back to the home page.

## Mission Tasks
From the main menu, choose the tasks button and a new menu will open up, closing the previous menu. This menu has buttons for Egress, ROVER Control, and Sample Collection. Selecting one of these will begun that task for the user. 

### Egress
Egress will be handled through the task menu, where players will start the UIA Egress procedure with the given button. This will close the task menu and open a new UI element to track the Egress tasks. These will appear as a checklist with descriptions of each step. Once an action is taken and read by the TSS, the HUD UI element will update, and display the next step. Once all steps of the Egress procedure are complete, the HUD UI element will then be disabled and removed from the display. If the task is to be restarted, then selecting it again in the task menu will begin the task again.

### Rover Navigation
Rover controls will be selectable from the task menu. This button will open another menu where the user can select placed pin locations or manually input location data. Selecting a known location and touching the confirm button will send the location data to the rover to automatically travel to the given location. Selecting the input manual data button will open a keyboard for the user to interact with. This keyboard will allow users to manually input longitude/latitude data. Once they select the confirm button, the information will be sent to the rover to travel autonomously to the location.

### Geological Scanner
When selected from the task menu, a new HUD UI element will open to display the most recent scan incoming from the sample collection tool. This element will display the breakdown of the sample into its component compounds and the name of the mineral that was collected. 

## Navigation
The navigation menu includes an option to open the mini-map, delete the placed pins (pins discussed above), and the ability to control the rover with the navigation. The mini map shows the users position relative to the placed pins and the starting position of the user. This allows for easier traversal with directionals and reference points. The deletion of pins allows the decluttering of the world space by the user within the navigation menu. 

### Pin Placing
Location pins are placed in two ways, manually by the player and automatically by the system. Manual pins are placed via []. 

Automatic pins are used by the "breadcrumbs" backtracking system and are placed by a timer which triggers a check if a pin is nearby. If the check comes back false, then a new pin is placed and stored in a list, otherwise the timer resets.