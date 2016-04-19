## Overview

An example workflow for eye tracking with Pupil is summarized below.

This page serves as quick notes on a workflow with Pupil. For detailed information on Pupil Capture and Pupil Player, check out the [user guide](https://github.com/pupil-labs/pupil/wiki/User-Guide "user guide").

<img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/basic_workflow_video_poster_frame_v07.png">

## Workflow Outline
* Plug in cameras
* Put on the Pupil headset
* [Start Pupil Capture](#Start-Pupil-Capture)
* [Adjust the Pupil headset](#pupil-headset)
* [Check pupil detection](#pupil-detection)
* [Calibrate](#calibrate)
* [Record](#record)
* [Play and visualize recording with Pupil Player](#visualize)

## Start Pupil Capture

If you downloaded and installed the Pupil Capture application bundle, you will see a Pupil icon. Click the Pupil Capture icon, and on first start you will see 2 windows – `World` and `Eye`.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/icon/pupil-capture-pointer.png" width="15%">
</p>

<!--
change world record img to plugged in screenshot // wait for WRP
-->

If cameras are plugged in and detected, `World` and `Eye` windows will open and display the real-time video.

### World Window

The `World` window is the main control center for `Pupil Capture`. It  displays a real-time video feed of your field of view (FOV), camera controls for the world, controls for plugins like calibration, recording, streaming, and more.

Let's get familiar with the `World` window.

<img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/world-callout.png" width="100%">

  1. **Graphs** - this area contains performance graphs. You can monitor `CPU` and `FPS` as well as the `Confidence` of the pupil detection algorithm.  
  1. **Sidebar** - The main GUI for the `World` window is a sidebar. Click the `<|` icons to expand sidebar and sub-menus and  `|||` to collapse. The sidebar is scrollable. Plugins will launch new sub-menus in the sidebar.
  1. **Gaze dot** - the red dot shows where you are looking within the `world` FOV.
  1. **Hot keys** - this area contains clickable buttons for plugins. Letters correspond to keyboard shortcut keys. Example: `C` to start calibrating and `R` to start/stop recording.

Let's take a closer look at the `General` sub-menu.

<div align='center'>
  <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/world-sidebar-callout.png" width="40%">
</div>

  1. **Detection and mapping mode** - you can select `2d` or `3d` detection and mapping mode. Read more about the differences here.
  1. **Detect eye0** and **Detect eye1** - these toggle buttons will launch eye processes in a new `Eye` window. If you have 2 eye cameras connected you can toggle both `eye0` and `eye1` to the on state. If you only have 1 eye camera, you will only be able to work with `eye0`. Your selection will be saved for the next time that you open `Pupil Capture`.
  1. **Open plugin** - select a plugin from the drop down list. Plugins will add a new sub-menu to the GUI and (optionally) a hot key. Read more about Pupil Capture plugins here.


### Eye Window
The `Eye` window displays a real-time video of your eye. You will primarily use the `eye` window GUI to configure pupil detection algorithm parameters and camera settings.  

<div align='center'>
  <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/eye-callout.png" width="100%">
</div>

1. **Graph** -
1. **Sidebar** -
1. **Pupil diameter** -

## Pupil Headset
Insert text here.

<div align='center'>
  <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/headset/pupil-headset.png" width="80%">
</div>

### Additional parts

<table>
<tr>
  <td width="50%">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/headset/pupil-parts-1.png" width="100%">
  </td>
  <td width="50%">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/headset/pupil-parts-3.png" width="100%">
  </td>
</tr>
<tr>
  <td valign="top">
    <small>You can swap the nose pads to customize the fit</small>
  </td>
  <td valign="top">
    <small>Use the focus tool to twist the lens of the eye camera nad adjust the focal depth</small>
  </td>
</tr>  
</table>

### Adjustments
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

<table>
<tr align="center">
  <td width='33.33%'>
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/headset/eye-screw.png" width="50%">
  </td>
  <tr align="center">
  <td>
  <small>Use screw to tighten the screw.</small>
  </td>
  </tr>
</tr>
</table>

<!--  @NAT
  - add 2D drawing that demonstrates how to tighten the set screw for the eye camera.
-->

<!-- @NAT
can combine with Adjustments section
-->

### Focus Cameras
It is **very important** that your eye camera(s) are in focus. You will not achieve good eye tracking performance with out of focus cameras. Cameras can be focused manually.

<table>
  <tr>
    <th><p align='center'>Focus Eye Camera</p></th>
    <th><p align='center'>Focus World Camera</p></th>       
  </tr>
  <tr>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/headset/pupil-parts-2.png" width="100%">
    </td>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/headset/pupil-parts-4.png" width="100%">
    </td>
  </tr>

  <tr>
    <td valign="top">
      <small>It is **very** important to make sure the eye camera is in focus. If you can see details of your iris, then the focus is most likely good.</small>
    </td>
    <td valign="top">
      <small>Set the focus for the distance at which you will be calibrating.</small>
    </td>
  </tr>
</table>


## Eye detection mode
There are three eye detection modes to choose from.
<!--
explain what each mode is and the difference
-->

<table>
<tr>
  <th><p align='center'>Camera Image</p></th>
  <th><p align='center'>ROI</p></th>
  <th><p align='center'>Algorithm
</tr>
  <tr>
    <td width="32.100%">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/pupil-detection/pupil-camimage2.png" width="100%">
    </td>
    <td width="33.333%">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/pupil-detection/pupil-roi.png" width="100%"></td>
    <td width="33.333%">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/pupil-detection/pupil-algorithm.png" width="100%">
    </td>
  </tr>
  <tr>
    <td valign='top'>
    <small>Raw eye camera image. This uses the least amount of CPU power</small>
    </td>
    <td valign='top'>
    <small>Click and drag the blue circle to adjust the region of interest. The region should be small as possible but big enough to capture the pupil in its movements.</small>
    </td>
    <td valign='top'>
    <small>Algorithm mode overlays visualization of the pupil detection parameters on top of the eye</p></small>
    </td>
  </tr>
</table>


## Pupil Detection
After focusing the eye camera, take a look at the Eye window. If the pupil is detected you will see a red circle around the edge of your pupil and a red dot at the center of your pupil. If detection confidence is high, the red circle will be opaque. If confidence diminishes the circle will be more transparent.  Try moving your head around a bit while looking at your eye to see that the pupil is robustly detected in various orientations.

<!---
May change the link to Gif instead (WRP comment -- good idea)
-->

### Region of Interest (ROI)
Click on mode to select different pupil detection mode.

<!---
replace the ui with a drop-down showing ROI
-->

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/eye-ui/pupil-detect-roi.png" width="100%"></td>
    <td><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/pupil-detection/pupil-roi.png" width="100%"></td>
  </tr>
</table>

* Open the main sidebar GUI by clicking on the toggle (upper right corner).
  * In the `General` menu switch to the `Mode` titled `ROI`.
  * A white rectangle and blue circle handles will appear.
  * Drag the handles to change the size of the ROI rectangle. Everything outside the rectangle will be ignored by the pupil detection algorithm.

ROI edit mode with sidebar menu collapsed.ROI is the area within the white rectangle.

<!---
replace the ui with a drop-down showing algorithm
-->

### Algortithm (pupil min/max diameter)

<table>
  <p align="center">Click on mode to select different pupil detection mode</p>
  <tr>
    <td><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/eye-ui/pupil-detect-algor.png" width="100%"></td>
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
should to reduce calibrate text here
-->

## Calibrate
Pupil uses (at least) two cameras. One camera that captures a subject's eye movements - Eye Camera - and another that records the subject's FOV - World Camera.

In order to know what someone is looking at -- their `gaze` -- we first need to find out how these two streams of information are correlated. This is what we call calibration.

<!--
replace link with walk-through from WRP
-->

Check out a video walkthrough using the `Screen Marker` calibration method [here](http://youtu.be/O2_LxTZk7Fg).

<!--
may need to add more screenshots fort the steps below
-->
### Basic workflow using the `Screen Marker` calibration method

* Double check that your pupil is robustly detected in the `Eye` window.
* Open the main sidebar GUI by clicking on the toggle (upper right corner).
* Double check that the `World` camera is focused for the screen and is not over-exposed (you can change exposure settings) in the `Camera settings` sub-menu.
* In the `Calibration` sub-menu select `Screen Marker Calibration` as the method.
* In the `Calibration>Controls` sub-menu:
  * Choose the `monitor` from the drop down menu (if you have more than one monitor).
  * Click `fullscreen` (recommended) to display the calibration animation in full screen mode.

<!--
need to replace calibrate screenshot with highlighted world win calibration
-->

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/recording-directory/record-callout.png" width="100%"><p>Click `c` on the world screen or press `c` on the keyboard to start calibrate </p></td>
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
    <td><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture-v07-world-recording.png" width="100%"></td>
    </tr>
</table>

Quick steps:
* Start recording: Press the `r` key on your keyboard or press the circular 'R' button in the left hand side of the world window.
* The elapsed recording time will appear next to the 'R' button.
* Stop recording: Press the `r` key on your keyboard or press the circular 'R' button in the left hand side of the world window.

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


## Start Pupil Player
Now that you have recorded some data, you can play back the video and visualize gaze data, marker data, and more.

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/icon/pupil-player-pointer.png" width="15%">
</p>


### Player Window

The `Player` window is the main control center for `Pupil Player`. It  displays the recorded video feed from pupil capture file.

Let's get familiar with the `Player` window.

<!--
replace pupil player playback with latest img from walk-through from WRP and do a callout
-->

<img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/screenshots/v04_player_offline_surface_heatmap.png" width="100%">

  1. **Graphs** -
  1. **Sidebar** -
  1. **Gaze dot** -
  1. **Hot keys** -

Let's take a closer look at the `General` sub-menu.

<!--
replace with player sub-menu
-->

<div align='center'>
  <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/world-sidebar-callout.png" width="40%">
</div>

### Recording Export

Insert text

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-player/recording-directory/recording_folder_exports_v07.png" width="100%">
</p>


For a detailed explanation of functionality see:

* [[Pupil Player]] - playback and visualization software.
