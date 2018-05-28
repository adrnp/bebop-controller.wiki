This file describes the API elements that you have access to and how to go about using those elements in creating an app for AA122N.

To quickly navigate to parts of interest, here an outline of what is on this page:

 - [Code Structure](#code-structure) - this discusses how the `AutonomousController.java` file you will be writing your code in is structured and explains where to write your code for autonomous control.
 - [State API](#state-api) - this explains the different pieces of information you can query from the Bebop and how they can be used.
 - [Control API](#control-api) - this explains the different control commands you have access to and defines the different inputs for the functions.
 - [Examples](#putting-it-all-together) - this provides two more detailed examples of how you might control the Bebop to be able to acheive a specific world frame task.


## Code Structure ##

The `AutonomousController.java` file is where you will be writing all your control code.  To give you a quick outline of how the code is structured, here is a depiction of when the various functions are called.

[[images/code-architecture.png]]

Most importantly, we will be representing the Bebop itself with the variable `mBebopDrone`.  This is our connection to the drone and will be how we can command the Bebop and get state information from the Bebop.  For the functions you will be writing your code in, you can assume this variable has been properly initialized (in another area of the provided code) and is not `NULL`.

When the start mission button is pressed, the code will trigger a call to `initialize()` and then will call `controlDrone()` to send the first command to the drone.

For the rest of the time the mission is running, every time the Bebop alerts the app that it has completed the last command, `controlDrone()` will be called again.

Once either the mission is finished or you stop the mission, the loop breaks and `controlDrone()` will no longer be called.

All of this is taken care of behind the scenes, so all you will have to do is populate the 2 functions:

 - initialize()
 - controlDrone()

Below is a short explanation of the two different functions and what code you should write where.

### Initialization Function ###

When the mission is started, this function is called (as depicted in the figure above).  This is where you should initialize any (global) variables you may need to access in the `controlDrone()` function.

Note that, in the example, you will see there is a global `wpIndex` variable used to keep track of which command should be send to the Bebop during the current execution of the controlDrone() function.  In order to ensure we always start at the beginning of the mission, you will note that the initialize() function ensures that `wpIndex = 0;`.

### Control Drone Function, controlDrone() ###

This is the function that will be called every time the Bebop has completed a command.  Therefore, this is the function in which you will be writing your control code.

Below is a description of the different API elements you have access to, and how to get the information to and from the `mBebopDrone` variable.


## State API ##

For the assignment, you will primarily be needing the first 2 of the following states of the Bebop.  However, in case you are curious to look at additional information, here is a collection of the different Bebop states you can access.

Note that the values of all state variables are constantly changing as the drone flies around.  Therefore, to get the most recent value, you will want to make sure you call the appropriate `mBebopDrone` function in the `controlDrone()` function.

### Attitude ###

The attitude of the Bebop contains the roll, pitch, and yaw (in degrees) values.  Here is a code snippet to show you how you can access the information and how that information is stored:

```java
AttitudeVector attitude = mBebopDrone.getAttitude();
float roll = attitude.roll;     // degrees, positive left wing up
float pitch = attitude.pitch;   // degrees, positive nose up
float yaw = attitude.yaw;       // degrees, positive clockwise rotation
```


### Height ###

The height of the Bebop is the height (in meters) above the ground from the takeoff point.

```java
float height = mBebopDrone.getHeight();     // meters above the ground
```

### Position ###

When the Bebop has GPS lock, you can also access the GPS position of the Bebop.  Note that when the Bebop does not have GPS, values will still be returned, but longitude and latitude will have values of 500.

```java
Location position = mBebopDrone.getPosition();
double latitude = position.getLatitude();   // latitude in decimal degrees, 500 if no GPS
double longitude = position.getLongitude(); // longitude in decimal degrees, 500 if no GPS
double altitude = position.getAltitude();   // altitude above mean sea level in meters
```

Position is returned as an Android Location type, and there are some additional actions that can be performed on the position, however, none should be required for any of the problem set.  For those who are curious to find out more, here is a link to [Android's documentation on Location](https://developer.android.com/reference/android/location/Location.html).


### Velocity ###

The 3D velocity of the Bebop is defined in the North, East, Down frame (world frame) and can be accessed as follows:

```java
VelocityVector velocity = mBebopDrone.getVelocity();
float vNorth = velocity.north();    // m/s velocity in the northward direction (negative for south)
float vEast = velocity.east();      // m/s velocity in the eastward direction (negative for west)
float vDown = velocity.down();      // m/s velocity in the down direction (negative for up) NOTE THE SIGN IS POSITIVE DOWN
```

**NOTE: vertical velocity is positive DOWN**

### Video State ###

You can check on the current state of the video onboard the Bebop to see if video is already being recorded or not.

```java
boolean isRecording = mBebopDrone.isVideoRecording();
```

This may come in handy to check to see if you need to stop the current video before starting another one to capture a specific video scene.

### Takeoff State ###

To check whether or not the Bebop has taken off, you can check the landed state of the Bebop with the following code.

```java
boolean isLanded = mBebopDrone.isLanded();
```

If `isLanded` is `true`, then the Bebop is on the ground, otherwise, when `isLanded` is `False` the Bebop is in the air.

## Control API ##

There are two main controls that you can use to interact with the Bebop in the AA122N app: flip and relative motion.  Below is a description of each of the APIs and code snippets for how to use them.

### Frames of Reference ###

Just as quick reminder, remember there are 2 different frames of reference we will be working with:

 - **world frame:** the North, East, Down frame fixed such that North points due North (0 degrees) and East points due East (90 degrees)
 - **body frame:** the frame fixed to the body of the Bebop such that x points forward, y points out the right side and z points down.

Visually, here is a quick drawing of what the NE and xy frames can look like.

[[images/frames.png]]



### Flip ###

To make the Bebop flip, you have access to a `flip(direction)` function that requires an input for the direction in which you wish to make the drone flip.  Here is an example of how to use the function:

```java
mBebopDrone.flip(ARCOMMANDS_ARDRONE3_ANIMATIONS_FLIP_DIRECTION_ENUM.ARCOMMANDS_ARDRONE3_ANIMATIONS_FLIP_DIRECTION_FRONT);
```

The input to the flip function is defined with the `ARCOMMANDS_ARDRONE3_ANIMATIONS_FLIP_DIRECTION_ENUM` enum.  Here are the possible choices:

 - `ARCOMMANDS_ARDRONE3_ANIMATIONS_FLIP_DIRECTION_FRONT`
 - `ARCOMMANDS_ARDRONE3_ANIMATIONS_FLIP_DIRECTION_BACK`
 - `ARCOMMANDS_ARDRONE3_ANIMATIONS_FLIP_DIRECTION_LEFT`
 - `ARCOMMANDS_ARDRONE3_ANIMATIONS_FLIP_DIRECTION_RIGHT`


### Relative Move ###

The main control you will be using with the Bebop is the command to be able to move the Bebop around, relative to its current position/orientation.  Here is the function you have to execute relative motions:

    mBebopDrone.relativeMove(dx, dy, dz, dpsi);

Where the inputs are as follows:

 - **dx:** the distance in the *body x direction* to travel (in meters)
 - **dy:** the distance in the *body y direction* to travel (in meters)
 - **dz:** the distance in the *body z direction - THIS IS DOWN -* to travel (in meters)
 - **dpsi:** the angle through which you want to rotate the Bebope (in degrees).  Here positive is rotating clockwise, negative rotates counterclockwise.

Below is an example code snippet for using the function.


```java
float dx = 10;
float dy = -2;
float dz = -5;
float dpsi = 90;
mBebopDrone.relativeMove(dx, dy, dz, dpsi);
```

## Putting it All Together ##

When coding your own controller, you will have to make decisions on how you want to move the Bebop based on its current orientation and height to acheive a desired end point.

To demonstrate how all this goes together, here are two quick examples showing how you could control the Bebop to achieve a speicifc world frame task.

For these examples, the goal will be to move 10 meters East.

### Example 1 ###

For this first example, we will simply calculate how off we are in heading, and have the Bebop rotate to the correct heading and then move forward the desired amount.

```java

// need to get the current attitude - specifically, we are interested in the current yaw (heading) as that will adjust the final values.
AttitudeVector attitude = mBebopDrone.getAttitude();
float yaw = attitude.yaw;

float desiredHeading = 90; // are goal is to move due East
float dpsi = desiredHeading - yaw;  // NOTE: for certain desired headings, the equation may not be so simple

mBebopDrone.relativeMove(10, 0, 0, dpsi);
```

Note that this example assumes that the command will have the Bebop rotate to the proper heading before then exeucting a motion of 10 meters forward (which should now be pointed East).  As an exercise, you should see if this is true or not; do you actually end up 10 meters East of your starting point with this command?

### Example 2 ###

For this example, instead of hoping to rotate the vehicle to point in the correct direction, we will use our heading difference (between current and desired) to calculate our desired world motion into a desired body frame motion.

```java
// need to get the current attitude - specifically are interested in the current yaw (heading) as that will adjust the final values.
AttitudeVector attitude = mBebopDrone.getAttitude();
float yaw = attitude.yaw;
double yawRad = Math.toRadian((double) yaw);

// need to now calculate what a motion of 10 meters East is in our body frame.
float dEast = 10;  // the desired motion in the East direction
float dx = (float) dEast*Math.sin(yawRad);
float dy = (float) dEast*Math.cos(yawRad);

mBebopDrone.relativeMove(dx, dy, 0, 0);
```

Note that in this case the Bebop does not change its heading to point East, it simply translates Eastwards thanks to converting the world motion to a body frame motion.  This is one of the big benefits of multicopters - while there is a "front" by convention, it will happily move in any horiozntal direction with equal ease!

One of the key pieces of information this example uses is the idea of a rotation matrix, to be able to rotate from the world frame into the body frame given a yaw angle.

Here is the complete rotation matrix:

    R = [cos(psi) sin(psi);
         -sin(psi) cos(psi)]

So to calculate the body frame motion, you would compute:

    dx = dNorth*cos(psi) + dEast*sin(psi)
    dy = -dNorth*sin(psi) + dEast*cos(psi)

where psi is the yaw angle.

To learn more on rotation matrices, here is a [Wolfram Alpha link on rotation matrices](http://mathworld.wolfram.com/RotationMatrix.html)

