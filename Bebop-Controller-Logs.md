The Bebop Controller app will automatically log the following Bebop state information during use:

 - Attitude
 - Velocity
 - Position
 - Height
 - Battery
 - Piloting State
 - Picture State
 - Video State
 - Command Completion

## Log Location and Naming ##

The app by default logs the information to a .txt file located in a `bebop` directory in your Android device's external memory (SD Card).  This would typically be something along the lines of `/storage/bebop/`.

Files are named `bebop_log_yyy_mm_dd_hh_mm_ss.txt` based on the time when the connection to the drone (viewing the live video stream) was first made.

## Getting Logs From Phone ##

If you are unable to plug in your phone to your computer and see the bebop log folder, here are step by step instructions for sharing the logs from your phone.

1. Open the Android settings and find a setting either called `Storage` or `Storage and Apps`

<img src="images/log-settings.png" width="60">

![settings image](images/log-settings.png)<!-- .element height="50%" width="50%" -->

2. Scroll all the way down to `Explore`, and select that.  Note: on some phones you may have an added step of having to click of `Data` or `Storage` before seeing a screen like the one below with the `Explore` option.

[[images/log-storage.png]]

3. You should now see a bunch of folders.  Find the `bebop` folder and select it.

[[images/log-folders.png]]

4. Now you should see a list of all the bebop logs currently on your phone.  They are dated, and the most recent one will be all the way at the bottom.

[[images/log-files.png]]

5. To share, **click and hold** the file you want to share until the top bar changes to something like what is shown below.  Then, simply hit the share icon and share with your prefered method.

[[images/log-share.png]]


## Converting Log Data ##

Raw, these log files are not in the most useful format, so to help making a cleaner CSV file with the log information, you can find a python script called `covert_log.py` on Canvas.

To generate a CSV file, simply run `python convert_log.py filename.txt` which will create `filename.csv`.

## Reading Log Data ##

In the CSV you will notice that the top row is a header row indicating what each column contains.  Below is a description for each of these columns:

 - **TIME:** the unix millisecond timestamp of the measurement (for example, at the time of writing this it is currently `1493328860000`)

 - **ATT_:** these are the three attitude values (roll, pitch, and yaw) in degrees.

 - **VEL_:** the three velocity values in the North, East, Down frame in m/s.

 - **POS_:** the GPS information of the position of the drone (latitude, longitude, altitude above sea level in meters).  Note that a lat/lon value of 500 means that the Bebop does not have GPS yet.

 - **ALT_alt:** the height above the takeoff point of the Bebop in meters.  This is measured using the ultrasonic sensor at the bottom on the Bebop and therefore is only valid once the drone has taken off.

 - **PIL_state:** the current state of the Bebop, defined as followed:
    - 0 - landed
    - 1 - taking off
    - 2 - hovering
    - 3 - flying
    - 4 - landing
    - 5 - emergency

 - **PIC_:** state and error information on pictures being taken.  Error of 0 means everything is OK.  State of 1 means a picture was taken

 - **VID_:** state and error information on the video.  Error of 0 means everything is OK.  State of 1 means the video is running, 0 means the video is not running.

 - **CMD_:** this is updated when the Bebop has completed a given command and shows the actual dx, dy, dz and dpsi (meters and degrees) that was flown by the Bebop.



