<a name="top"></a>
An example workflow for eye tracking with Pupil can be summarized below. This page serves as quick notes on a workflow with Pupil, much more detailed information in the user guide is linked from each one of the overviews. Click topics for more detail.

* Plug in cameras
* Put on the Pupil headset
* [Start Pupil Capture software](#start-capture)
* [Pupil Headset](#pupil-headset)
* [Focus cameras](#focus-cameras)
* [Check pupil detection](#pupil-detection)
* [Calibrate](#calibrate)
* [Record](#record)
* [Visualize](#visualize)

## Start Pupil Capture
If you downloaded and installed the Pupil Capture application bundle, you will see a Pupil icon. Click the Pupil Capture icon, and on first start you will see 2 windows – `Eye` and `World`.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/icon/pupil-capture-pointer.png" width="15%">
</p>

<!--
change to plugged in screenshot // wait for WRP
-->

If cameras are plugged in and detected, `World` and `Eye` windows will open and display the real-time video.

<table>
  <tr>
    <th><p align='center'>World</p></th>
    <th><p align='center'>Eye</p></th>
  </tr>
  <tr>
    <td valign="top" width="65%">
      <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/main-win/world-ui.png" width="100%">
    <td valign="top">
      <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/main-win/eye-ui.png" width="100%">
    </td>
  </tr>
  <tr>
    <td valign="top">
      <small>World camera detected</small>
    </td>
    <td valign="top">
      <small>Eye camera detected</small>
    </td>
  </tr>
</table>

If cameras are **not** plugged in or not detected, windows will still open but with the `fake capture` view (colored noise for world and grayscale noise for eye - as shown below).

<table>
  <tr>
    <th><p align='center'>World</p></th>
    <th><p align='center'>Eye</p></th>
  </tr>
  <tr>
    <td width="65%" valign="top">
      <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/main-win/world-ui.png" width="100%">
    <td valign="top">
      <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/main-win/eye-ui.png" width="100%">
    </td>
  </tr>
  <tr>
    <td valign="top">
      <small>World camera **not** plugged in or **not** detected</small>
    </td>
    <td valign="top">
      <small>Eye camera **not** plugged in or **not** detected</small>
    </td>
  </tr>  
</table>

### World UI Overview

The `World` window is the main control center for `Pupil Capture`. It  displays a real-time video feed of your field of view (FOV), camera controls for the world, controls for plugins like calibration, recording, streaming, and more.

The majority of the controls in the graphical user interface (GUI) are contained within a sidebar on the right side of the window.

You can expand/collapse sub-menus by clicking on the icon or text heading.

<table>
  <tr>
    <th><p align='center'>General menu</p></th>
    <th><p align='center'>Camera settings menu</p></th>    
    <th><p align='center'>Calibration menu</p></th>    
    <th><p align='center'>Recorder menu</p></th>    
  </tr>
  <tr>
    <td width="25%">
      <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/world-ui/world-ui.png">
    <td width="25%">
      <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/world-ui/world-ui-camset.png">
    </td>
    <td width="25%">
      <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/world-ui/world-ui-calib.png">
    </td>
    <td width="25%">
      <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/world-ui/world-ui-record.png">
    </td>
  </tr>
  <tr>
    <td valign="top">
      <small>`general` menu - launch plugins and configure system preferences.</small>
    </td>
    <td valign="top">
      <small>`camera settings` - configure camera parameters.</small>
    </td>
    <td valign="top">
      <small>`calibration` - select calibration method and configure parameters.</small>
    </td>
    <td valign="top">
      <small>`recorder` - configure recording parameters.</small>
    </td>
  </tr>
</table>

When you load plugins, they may expose settings via a new GUI menu and/or add a button in the left hand side of the world window.

### Overview of the Eye UI

The `Eye` window displays a real-time video of your eye. You will primarily use the `eye` window GUI to configure pupil detection algorithm parameters and camera settings.  

<!--  @NAT
  remove the collapsed sidebar image
  the images should be as Follow
  1. Expanded general menu
  2. Expanded Camera Settings menu
  3. Expanded Pupil Detector 2D menu
  4. Expanded Pupil Detector 3D menu
-->

<table>
  <tr>
  <tr>
    <th><p align='center'>General menu</p></th>
    <th><p align='center'>Camera settings menu</p></th>    
    <th><p align='center'>Pupil detector 2D menu</p></th>
    <th><p align='center'>Pupil detector 3D menu</p></th>       
  </tr>
  <tr>
    <td width="25%">
      <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/eye-ui/eye-ui.png" width="100%">
    </td>
    <td width="25%">
      <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/eye-ui/eye-ui-general.png" width="100%">
    </td>
    <td width="25%">
      <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/eye-ui/eye-ui-camset.png" width="100%">
    </td>
    <td width="25%">
      <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/eye-ui/eye-ui-camset.png" width="100%">
    </td>    
  </tr>
  <tr>
    <td valign="top">
      <small>`general` menu - change display mode and configure settings specific to the eye.</small>
    </td>
    <td valign="top">
      <small>`camera settings` - configure camera parameters.</small>
    </td>
    <td valign="top">
      <small>`pupil detector 2d` - configure pupil detector parameters.</small>
    </td>
    <td valign="top">
      <small>`pupil detector 3d` - configure pupil detector 3d parameters (only loaded if detection mode is set to 3d).</small>
    </td>
  </tr>  
</table>

Still have questions? Read more about the [Pupil Capture environment](Pupil-Capture#environment).

<!--
Need to label and add additional parts
-->

## Pupil Headset

Before calibration make sure to properly adjust the headset to get good eye detection and world FOV.

<table>
<tr>
  <td width="33.333%">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/headset/eyearm.gif" width="100%">
  </td>
  <td width="33.333%">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/headset/eyerotate.gif" width="100%">
  </td>
  <td width="33.333%">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/headset/world.gif" width="100%">
  </td>
</tr>
<tr>
  <td valign="top">
    <small>The eye camera arm can slide along the track.</small>
  </td>
  <td valign="top">
    <small>Rotate the eye camera in the ball joint. Fix the orientation with the set screw.</small>
  </td>
  <td valign="top">
    <small>rotate the world camera up/down.</small>
  </td>
</tr>  
</table>

<!--  @NAT
  - add 2D drawing that demonstrates how to tighten the set screw for the eye camera.
-->

<!-- @NAT
Need image from the ce manual and float it to the left with text to right
-->

## Focus Cameras
It is **very important** that your eye camera(s) are in focus. You will not achieve good eye tracking performance with out of focus cameras. Cameras can be focused manually.

* Eye
  * Disable auto focus (Pupil Dev only)
  * Manually focus in Eye window (Pupil Dev). Focus the camera by adjusting the arm or rotating the lens (Pupil Pro)  
  * If details of the iris (the color part of your eye) are seen clearly, then you're done.

* World
  * Set the focus for the distance at which you will be calibrating. Depending on your headset this happens via software or by turning the lens in the holder.
  * With software controlled focus you can toggle the auto focus button on/off until the camera focuses itself at your desired depth or focus manually.
  * We recommend disabling auto focus for calibration.  You can always turn auto focus back on after calibration.

<!--  @NAT
 - update table style to match other tables
-->

## Eye detection mode
There are three eye detection modes to choose from.
<!--
explain what each mode is and the difference
-->

<table>
  <tr>
    <td width="32.000%"><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/pupil-detection/pupil-camimage2.png" width="100%"><p align="center">Camera Image</p></td>
    <td width="33.333%"><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/pupil-detection/pupil-roi.png" width="100%"><p align="center">ROI</p></td>
    <td width="33.333%"><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/pupil-detection/pupil-algorithm.png" width="100%"><p align="center">Algorithm</p></td>
  </tr>
  <tr>
    <td width="33.333%"><p>Raw eye camera image uses the least amount ofCPU power</p>
    <td width="33.333%"><p>Uses the same detection mode as camera image but can adjust the region of interest within a box</p></td>
    <td width="33.333%"><p>Algorithm mode overlays visualization of the pupil detection parameters on top of the eye</p></td>
    </tr>
</table>



## Check Pupil Detection
After focusing, take a look at the Eye window. If the pupil is detected you will see a red circle around the edge of your pupil and a red dot at the center of your pupil.  Try moving your head around a bit while looking at your eye to see that the pupil is robustly detected.  In most cases, it should just work without having to fiddle with any of the controls. But, let's say you're moving around a really bright environment and your pupil is very small or constricted.  Then you might want to change the minimum and maximum threshold for better performance, and maybe even limit the region of interest (ROI).

<!---
May change the link to Gif instead
-->

See [this video](http://youtu.be/6sWmOcGMDTk) for a demonstration of how to set the ROI and pupil min/max diameter.

**Region of Interest (ROI)**
Click on mode to select different pupil detection mode

<!---
replace the ui with a dropdown showing ROI
-->

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/eye-ui/eye-ui-general.png" width="100%"></td>
    <td><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/pupil-detection/pupil-roi.png" width="100%"></td>
  </tr>
</table>

* Open the main sidebar GUI by clicking on the toggle (upper right corner).
  * In the `General` menu switch to the `Mode` titled `ROI`.
  * A white rectangle and blue circle handles will appear.
  * Drag the handles to change the size of the ROI rectangle. Everything outside the rectangle will be ignored by the pupil detection algorithm.

ROI edit mode with sidebar menu collapsed.ROI is the area within the white rectangle.

<!---
replace the ui with a dropdown showing algorithm
-->

**Algortithm (pupil min/mmax diameter)**

<table>
  <p align="center">Click on mode to select different pupil detection mode</p>
  <tr>
    <td><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/eye-ui/eye-ui-general.png" width="100%"></td>
    <td><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/pupil-detection/pupil-algorithm.png" width="100%"></td>
  </tr>
</table>

* In the 'General' menu in the sidebar, switch the `Mode` to 'Algorithm`
  * Scroll down to the `Pupil Detector` submenu
  * Adjust `Pupil min` and `Pupil max` sliders.
  * Red circles in the bottom left visualize `Pupil min` and `Pupil max` values.
  * The green circle and value displayed at the center of the circles is the current pupil diameter. Make sure the green circle is within the two red circles.


*Algorithm view mode, with sidebar menu open. Pupil min/max diameter sliders are in the sidebar menu and visualization of diameters in bottom left of the window.*

See [Pupil Capture](Pupil-Capture#pupil-detection) for more details about pupil detector settings and advanced options.

<!--
Need to reduce calibrate text here
-->

## Calibrate
Pupil uses two cameras. One camera that captures a subject's eye movements - Eye Camera - and another that records the subject's FOV - World Camera. In order to know what someone is looking at, we first need to find out how these two streams of information are correlated. This is what we call calibration.  We will outline a basic workflow using the `Screen Marker` calibration method.

<!--
replace with walkthrough from WP
-->

Check out a video walkthrough using the `Screen Marker` calibration method [here](http://youtu.be/O2_LxTZk7Fg).

* Double check that your pupil is robustly detected in the `Eye` window.
* Open the main sidebar GUI by clicking on the toggle (upper right corner).
* Double check that the `World` camera is focused for the screen and is not over-exposed (you can change exposure settings) in the `Camera settings` sub-menu.
* In the `Calibration` sub-menu select `Screen Marker Calibration` as the method.
* In the `Calibration>Controls` sub-menu:
  * Choose the `monitor` from the drop down menu (if you have more than one monitor).
  * Click `fullscreen` (recommended) to display the calibration animation in full screen mode.

<!--
need to replace calibrate screenshot with highlighted world win calib
-->

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/calibrate/calibrate-01.png" width="100%"><p>Click `c` on the world screen or press `c` on the keyboard to start calibrate </p></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/calibrate/calibrate-border.png" width="100%"><p>Follow the marker on the screen with your eyes and try to keep your head stationary</p></td>
  </tr>
</table>

* After calibration is complete, the calibration window will close
* In the `General` menu `Open Plugin>Show Calibration` to evaluate the calibration quality.  Quick note -- in a good calibration: the `Number of used samples` should be more that 180 and the `Fraction of used data points` should be greater than 0.75.

There are other calibration methods and lots more information about how calibration works -- read more on [calibration](Pupil-Capture#calibration).

## Record
Once calibrated, you can start capturing data. This means that the capture software will save the world video stream and all corresponding gaze data in a folder.
<!--
need to replace record screenshot with highlighted world win record
-->

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/record/v0.7.4-world-handshake.png" width="100%"></td>
    </tr>
</table>

Quick steps:
* Start recording: Press the `r` key on your keyboard or press the circular 'R' button in the left hand side of the world window.
* The elapsed recording time will appear next to the 'R' button.
* Stop recording: Press the `r` key on your keyboard or press the circular 'R' button in the left hand side of the world window.


### Recording the Eye Video(s)
You can turn on the `Record eye` switch in the `Recorder` sub-menu. The eye video will be saved in the same directory as the world video and all other data.


<!--
add another screenshot with eye recording in the world window
-->


<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/record/world-ui-record.png" width="200">
</p>

<!--
replace with walkthrough from WP
-->

See a video demonstration of how to set recordings path, session name, and start recording -- [here](http://youtu.be/VzIXFUqv99s).

#### Where is the recording saved?
By default, each recording will live in its own unique data folder contained in the `pupil_recordings` folder. You can make as many recordings as you like.  No recording will be overwritten.  An example default folder structure that contains three recording sessions would look like this.

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/recording-directory/recording_folder_v07.png" width="100%">
</p>

The default `recordings` directory will have the following hierarchy.
* `recordings`
  * 2016-04-05
    * 001
    * 002
    * 003

#### Can I change where recordings are saved?
The location or `Path to recordings` and `Session name` can be changed within the `Recorder` sub-menu in the GUI.

**Note** -- you must supply an existing and valid path for your `Path to recordings`.

Read more about [recording](Pupil-Capture#recording).

==========

## Start Pupil Player
Now that you have recorded some data, you can play back the video and visualize gaze data, marker data, and more.

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/icon/pupil-player-pointer.png" width="15%">
</p>

![](https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/screenshots/v04_player_offline_surface_heatmap.png)

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-player/recording-directory/recording_folder_exports_v07.png" width="100%">
</p>

For a detailed explanation of functionality see:

* [[Pupil Player]] - playback and visualization software.
