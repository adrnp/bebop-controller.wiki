This page explains the UI of the app and how to connect to the drone and control it.

Outline of the page:

 - [UI Explained](#ui-explained)
 - [Connecting to the Bebop](#connecting-to-bebop)
 - [Flying Around](#flying-around)
 - [Settings](#settings-explained)
 - [Getting Logs](#getting-logs)
 - [Android Tips and Tricks](#android-tip-and-tricks)

## UI Explained ##

Here is a quick explanation of the different parts of the app UI (User Interface).

### Connection Screen ###

Once you have connected to the Bebop wifi and opened the app, the first screen you come to should look like the one below.

There should only be one drone listed (e.g. 1 in the image).  By clicking this list element, you will connect to the drone and be brought to the manual control screen.

**NOTE:** If you do not see anything on this screen, it means the app is unable to find the Bebop drone.  To get the Bebop to appear connectly:

1. Ensure that your Android device is indeed connected to the Bebop's wifi.
2. Close and restart the app (if unsure how to close the app, [see below](#android-tip-and-tricks))

[[images/screen-connect.png]]
###### Figure 1: connection screen ######


### Manual Control (default view) ###

Here is a screenshot of what the manual control view looks like.  Below is an explanation of each of the buttons in the view.

[[images/screen-manual.png]]
###### Figure 2: manual control screen ######

#### Control ####

1. Throttle (up/down) and yaw (left/right) control
2. Forward (up/down) and left/right (left/right) control
3. Takeoff / Land (once airborn, the button text will change to Land)
4. Flip menu - this will present 4 additional buttons to flip forward, backward, left and right.  Clicking on one of those will make the Bebop execute a flip.  In a previous version of the assignment, this was a maneuver that you had to demonstrate, but this is not needed.  We retain it just FYI.

#### State ####

5. The current user control mode (when this screen is visible, you are in Manual control and therefore Manual will be indicated)
6. Vehicle attitude information (roll, pitch and yaw).  Pitch is indicated by the horizontal lines, roll is indicated by the angle of the lines (and the arcs on the sides), and yaw is indicated in degrees at the top (e.g. 284 degrees in this screen shot, which is just about facing West, with 0 deg pointing North).
7. Current battery level.  Next to this indicator, when the Bebop has GPS, a little satellite will be displayed (not shown in the image).
8. Current height of the Bebop above the ground (in feet) and horizontal distance from you (in feet).  Note that horizontal distance is only indicated when the Bebop has acquired GPS lock and can be a bit noisy depending on where you are standing.

#### Buttons ####

9. Opens the settings menu.  [See below](#settings-explained) to learn more about the different settings you can control.
10. Toggle user control mode (manual -> auto and back)
11. Emergency stop.  This will immediately turn off the motors on the Bebop.  **NOTE: currently not working!**

### Autonomous Control ###

Here is a screenshot of what the autonomous control view looks like.  Below is an explanation of some of the new elements in the view.

[[images/screen-auto.png]]
###### Figure 3: autonomous control screen ######

1. Notice you no longer have manual control joysticks on the layout.  Instead you have a progress indicator for how far you are through an autonomous mission.  For each command that is successfully executed by the Bebop, one of these pieces will turn blue to help you view the progress the Bebop is making.  There is also a red indicator that will display in the center to let you know when the Bebop is recording video.
2. The Takeoff/Land button now functions as a start/stop mission button (despite it still being named Takeoff/Land).  Only real difference is if you are flying and you want to stop your mission, hit land, the Bebop will not land but it will stop executing autonomous commands.  You will then be able to navigate to manual control and manually fly the Bebop back to you so you can land.
3. Note that since the app is now in autonomous control mode, Auto is indicated at the top.

## Connecting to Bebop ##

Steps for connecting to the Bebop:

1. Plug in the battery to the Bebop and make sure it is securely strapped in with the velcro strap.
2. Power on the Bebop by pushing the button just below the battery next to the micro USB port on the back of the Bebop.  The Bebop will take a few seconds to go through an initialization procedure, during which time you should hear 4 beeps.
3. Connect to the Bebop's wifi network (named with the following scheme `BebopDrone-A######`)
4. Open the Bebop Controller App, at which point you should be presented with the intro screen from above in *Figure 1*
5. Click the name of the Bebop (same name as the wifi network)
6. You're now connected!

### Turn off the Bebop ###

To turn off the Bebop, simply single-press the same button that was used to turn the Bebop on.  It may take a moment to turn off and you may not see any immediate indication it is turning off.

## Flying Around ##

A couple of things to note for flying around:

 - To takeoff, simply hit the takeoff button.  None of the controls on the joysticks will work until the Bebop has taken off.  For takeoff, the Bebop will climb to 1m, or the max altitude if that has been set to less than 1 meter.
 - In general, if you don't hit any controls, the Bebop will hold its position, even in a light breeze.
 - To fly around at the same altitude, the right hand joysticks controls forward/backwards and left/right motion.
 - To change altitude, the left-hand joysticks controls altitude by going up and down.
 - To rotate, the left-hand joystick controls yaw, so moving that joystick left and right will rotate the Bebop left (ccw) and right (cw), respectively.
 - To flip the drone, hit the flip button to get the 4 direction buttons.  Then select one of the directions and the Bebop will perform a flip.  Note, please make sure you at at high enough of an altitude and well below any obstacles to perform a flip, as the Bebop will both gain and lose altitude during the flip.
 - To land, you can either bring the Bebop down manually (holding the down throttle) or by hitting th land button.

## Settings Explained ##

There are two different sets of settings you can control:

 - [Bebop](#bebop-settings) - this controls the settings for the Bebop
 - [Joystick](#joystick-settings) - this control the settings of the joysticks on the app for manual control

### Bebop Settings ###

Here is a short description for the settings you can change from this app for the Bebop:

 - **Safety Hull:** toggle this depending on whether or not you have placed the safety hull thing on the Bebop.  This just lets the Bebop controller be aware of the presence (or lack there of) the hull to better adjust control inputs to the motors for better control.
 - **Banked Turn:** this enables the banked turn mode of the Bebop.  It just means that as you put in yaw input in a turn, it will bank the Bebop slightly (like an aircraft) instead of doing everything in plane.  Not sure on the performance benefits, but probably looks pretty cool when enabled.
 - **Max Altitude:** the maximum altitude that the Bebop will be allowed to go.  If you attempt to control the Bebop beyond this threshold, the Bebop's controller will not proceed.  The range of value is from 0 m to 150 m.
 - **Max Distance:** the maximum distance from you that the Bebop will travel.  Much like max altitude, if you attempt to command the Bebop to go beyond this threshold, it will not proceed.  The range of value is from 0 m to 500 m.
 - **Max Tilt:** the maximum angle that the Bebop will roll/pitch.  The higher this angle, the faster and more manueverable the Bebop will be, however the harder it will be to control precisely!  The range of value is from 0 to 30 degrees.
 - **Max Tilt Speed:** the maximum rotation rate for the Bebop for roll/pitch.  Again, the higher this angle, the faster and more manueverable the Bebop will be, at the cost of ease of control.  The range of value is from 0 to 300 degrees/sec.
 - **Max Vertical Speed:** the maximum vertical speed the Bebop will go.  Once again, the higher the value, the faster the Bebop will travel.  The only control that becomes trickier is climbing or decending, but you can always take your hand off the control and the Bebop will hold its altitude. The range of value is from 0 to 2.5 m/s.
 - **Max Rotation Speed:** the maximum speed that the Bebop will rotate for yaw control.  The range of value is from 0 to 200 degrees/sec.

### Joystick Settings ###

You can adjust the sensitivity of the joysticks in the app with the following settings.  Everything here is defined in percent of control (from 0 to 100%).  To explain what this means, let's quickly look at pitch control.  If you have the Bebop set to be able to have a max tilt of 30 degrees and set the control to 100%, this means that when you push the pitch all the way forward, the Bebop will use all of the 30 degrees of pitch to move the Bebop forward as fast as possible.  If you have the control to 50%, this means you will only ever really use about 15 degrees of pitch in the Bebop.

Basically these settings adjust how sensitive your joysticks are.

 - **Max Pitch/Roll:** the maximum control that will be used for pitch and roll.
 - **Max Yaw Rate:** the maximum control that will be used for yaw control (rotation rate).
 - **Max Throttle:** the maximum control that will be used for vertical speed.

## Getting Logs ##

Logs are explained [here](https://github.com/adrnp/bebop-controller/wiki/Bebop-Controller-Logs).

## Android Tips and Tricks ##

For those of you who aren't too familiar with the Android interface, here are some guides that you may find useful, especially if the app misbehaves on you:

 - [How to force stop an app](http://www.wikihow.tech/Close-Apps-on-Android)
