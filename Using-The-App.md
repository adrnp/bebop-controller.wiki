This page will explain the UI of the app and how to connect with and control the drone.

Should also show and explain the steps for how to download the logs - can also link to the bebop controller logs wiki page from here.

Outline of the page:

 - [UI Explained](#ui-explained)
 - [Connecting to the Bebop](#connecting-to-bebop)
 - [Flying Around](#flying-around)
 - [Settings](#settings-explained)
 - [Getting Logs](#getting-logs)
 - [Android Tips and Tricks](#android-tip-and-tricks)

## UI Explained ##

Here is a quick explanation of the different parts of the app UI.

### Connection Screen ###

Once you have connected to the Bebop wifi and open the app, the first screen you come to should look like the one below.

There should only be one drone listed (e.g. 1 in the image), and by clicking this list element, you will connect to the drone and be brought to the manual control screen.

**NOTE:** If you do not see anything on this screen, it means the app is unable to find the Bebop.  To get the Bebop to appear connectly:

1. Ensure that you are indeed connected to the Bebop's wifi.
2. Close and restart the app (if unsure how to close the app, [see below](#android-tip-and-tricks))

[[images/screen-connect.png]]
###### Figure 1: connection screen ######


### Manaul Control (default view) ###

Here is a screenshot of what the manual control view looks like.  Below is an explanation of each of the buttons in the view.

[[images/screen-manual.png]]
###### Figure 2: manual control screen ######

#### Control ####

1. Throttle (up/down) and yaw (left/right) control
2. Forward (up/down) and left/right (left/right) control
3. Takeoff / Land (once airborn, the button text will change to Land)
4. Flip menu - this will present 4 additional buttons to flip forward, backward, left and right.  Clicking on one of those will make the Bebop execute a flip.

#### State ####

5. The current user control mode (when this screen is visible, you are in Manual control and therefore Manual will be indicated)
6. Vehicle attitude information (roll, pitch and yaw).  Pitch is indicated by the horizontal lines, roll is indicated by the angle of the lines (and the arcs on the sides), and yaw is indicated in degrees at the top (e.g. 284 degrees in this screen shot, which is just about facing West)
7. Current battery level.  Next to this indicator, when the Bebop has GPS, a little satellite will be displayed (not shown).
8. Current height of the Bebop above the ground (in feet) and horizontal distance from you (in feet).  Note horizontal distance is only indicated when the Bebop has GPS and can be a bit noisy depending on where you are standing.

#### Buttons ####

9. Opens the settings menu.  [See below](#settings-explained) to learn more on the different settings you can control.
10. Toggle user control mode (manual -> auto and back)
11. Emergency stop.  This will immediately turn off the motors on the Bebop.  **NOTE: currently not working!**

### Autonomous Control ###

Here is a screenshot of what the autonomous control view looks like.  Below is an explanation of some of the new elements in the view.

[[images/screen-auto.png]]
###### Figure 3: autonomous control screen ######

1. Notice you no longer have manual control joysticks on the layout.  Instead you have a progress indicator for how far you are through an autonomous mission.  For each command that is successfully executed by the Bebop, one of these pieces will turn blue to help you view the progress the Bebop is making.  There is also a red indicator that will display in the center to let you know when the Bebop is recording video.
2. The Takeoff/Land button now functions as a start/stop mission button (despite it still being named Takeoff/Land).  Only real difference is if you are flying and you want to stop your mission, hit land, the Bebop will not land.  You will then be able to navigate to manual control and manually fly the Bebop back to you to then land.
3. Note that since the app is not in autonomous control mode, Auto is indicated at the top.

## Connecting to Bebop ##

Steps for connecting to the Bebop:

1. Plug in the battery to the Bebop and make sure it is securely strapped in with the velcro strap.
2. Power on the Bebop by pushing the button just below the battery next to the micro USB port on the back of the Bebop.  The Bebop will take a few seconds to go through an initialization procedure, during which time you should hear 4 beeps.
3. Connect to the Bebop's wifi network (named with the following scheme `BebopDrone-A######`)
4. Open the Bebop Controller App, at which point you should be presented with the intro screen from above in *Figure 1*
5. Click the name of the Bebop (same name as the wifi network)
6. You're now connected!

### Turn off the Bebop ###

To turn off the Bebop, simply single press the same button that was used to turn the Bebop on.  It may take a moment to turn off and you may not see any immediate indication it is turning off.

## Flying Around ##

Couple points to note for flying around:

 - To takeoff, simply hit the takeoff button.  None of the controls on the joysticks will work until the Bebop has taken off.  For takeoff, the Bebop will climb to 1m, or the max altitude if that has been set to less than 1 meter.
 - In general, if you don't hit any controls, the Bebop will hold its position, even in a light breeze.
 - To fly around at the same altitude, the right hand joysticks controls forward/backwards and left/right motion.
 - To change altitude, the left hand joysticks controls altitude by going up and down.
 - To rotate, the left hand joystick controls yaw, so moving that joystick left and right will rotate the Bebop left (ccw) and right (cw), respectively.
 - To flip the drone, hit the flip button to get the 4 direction buttons.  Then select one of the directions and the Bebop will perform a flip.  Note, please make sure you at at high enough of an altitude and well below any obstacles to perform a flip, as the Bebop will both gain and lose altitude during the flip.
 - To land, you can either bring the Bebop down manually (holding the down throttle) or by hitting th land button.

## Settings Explained ##

TODO: list the different settings that can be controlled from the app and what they do.  May just want to link from here to that pretty good guide on FreeFlight Pro.

## Getting Logs ##

TODO: basically just link to the logs wiki page.

## Android Tips and Tricks ##

TODO: add some information on how to navigate around Android

Two big things to make sure to address:

 - closing an app simply from the currently running app list
 - force stopping the app from the settings menu