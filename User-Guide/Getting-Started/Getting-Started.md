# Welcome to Pupil

This guide will lead you through a basic workflow with Pupil hardware and software.

<img align="left" height="150" src="media/icons/Pupil_Logo_wiki-03.png"> 
<br>
<br>
Once you have a Pupil Headset all you need to do is install the Pupil bundled app on a computer running Linux, MacOS, or Windows. There are two ways to get up and running with Pupil.
<br>
<br>
<br>
* Normal users -- [Get the latest Pupil App](https://github.com/pupil-labs/pupil/releases/latest).  
* Developers, tinkerers, über-nerds! -- [run Pupil from the source](Developer-Setup).

A quick note on operating systems -- If you have a choice we recommend the OS's in this order: Linux, Mac (10.8 and above), Windows. Pupil is equally well supported on Mac and Linux. Information on Windows can be found [here](https://github.com/pupil-labs/pupil/wiki/Dependencies-Installation-Windows#system-requirements).

#### Minimum Hardware Specs
We are able to make recordings with Pupil Capture on a 2012 11inch Macbook Air. This means that Pupil should run on any "i" type intel processor now.

#### Updates
We are always working on new features, fixing bugs, and making improvements so make sure to visit the [release page](https://github.com/pupil-labs/pupil/releases/latest) frequently to get the latest!

## First Steps
You can get started by watching the walkthrough videos and reading the guide below. If you're looking for more than the basic workflow, jump to the [user guide](https://github.com/pupil-labs/pupil/wiki/User-Guide "user guide") for more details.

## Pupil Capture Walkthrough Video


<p align="center">
  <a href="https://youtu.be/Fxll-vPFa90">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/basic_workflow_video_capture_poster_frame_v07.png" width="100%">
  </a>
</p>

Click the screenshot above to see a **video walkthrough** of Pupil Capture. Turn on closed captions `CC` to read annotations in the video. Or, continue reading steps below.

## Pupil Player Walkthrough Video


<p align="center">
  <a href="https://youtu.be/7vQuL29P9ow">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/basic_workflow_video_player_poster_frame_v07.png" width="100%">
  </a>
</p>

Click the screenshot above to see a **video walkthrough** of Pupil Player. Turn on closed captions `CC` to read annotations in the video. Or, continue reading steps below.


## Workflow Outline
* [Download Software](https://github.com/pupil-labs/pupil/releases/latest) - Always work with the most recent software release
* [Pupil Headset](#pupil-headset) - Get familiar with the Pupil eye tracking headset and additional parts
* Plug in cameras
* [Start Pupil Capture & Environment Overview](#start-pupil-capture)
* [Adjust the Pupil Headset](#pupil-headset-adjustments)
* [Check pupil detection](#pupil-detection)
* [Calibrate](#calibrate)
* [Record](#record)
* [Start Pupil Player & Environment Overview](#start-pupil-player)

## Pupil Headset
You should already be wearing the headset, with the headset plugged into your computer via USB. You can attach the clip on the cable to your collar to reduce cable strain and headset movement.

<div align='center'>
  <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/headset/pupil-headset.png" width="80%">
</div>

Above is a drawing of a Pupil headset with high speed world camera and 120hz binocular eye cameras. Depending on your configuration, your headset might look different, but working principles are the same.    

### Additional parts
Depending on your configuration, some additional parts may be included with your Pupil headset.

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
    <small>The world camera comes with two lenses. 60 degree FOV lens (shown on the left) and a wide angle 100 degree FOV lens (shown on the right).</small>
  </td>
  <td valign="top">
    <small>All Pupil headsets come with 2 sets of nose pads. You can swap the nose pads to customize the fit.</small>
  </td>
</tr>  
</table>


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
  1. **Hot keys** - this area contains clickable buttons for plugins. Letters correspond to keyboard shortcuts. Example: press the `C` key to start calibrating or press the `R` key to start/stop recording.

Let's take a closer look at the `General` sub-menu.

<div align='center'>
  <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/world-sidebar-callout.png" width="40%">
</div>

  1. **Detection and mapping mode** - you can select `2d` or `3d` detection and mapping mode. Read more about the differences here (to come.).
  1. **Detect eye0** and **Detect eye1** - these toggled buttons launch and stop eye processes in a new `Eye` window. Your selection will be saved for the next time `Pupil Capture` is opened.
  1. **Open plugin** - select a plugin from the drop down list. A plugin sub-menu will be added to the GUI with (optional) hot key. Read more about Pupil Capture plugins [here](https://github.com/pupil-labs/pupil/wiki/Plugin-Guide).


### Eye Window
The `Eye` window displays a real-time video of your eye. You will primarily use the `Eye` window GUI to configure pupil detection algorithm parameters and eye camera settings.  

<div align='center'>
  <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/eye-callout.png" width="100%">
</div>

1. **Graph** - this area contains performance graphs. You can monitor `CPU` and `FPS`.
1. **Sidebar** - the main GUI for the `World` window is a sidebar. Click the `<|` icons to expand sidebar and sub-menus and  `|||` to collapse. The sidebar is scrollable. Plugins will launch new sub-menus in the sidebar.
1. **Pupil diameter** - <font color="red">Red</font> circles are visualizations of `pupil min` and `pupil max` diameter. The <font color="#2fff00">Green</font> circle is a visualization of the current apparent pupil diameter. <font color="blue">Blue</font> number in the center is the current apparent pupil diameter in pixels.  

## Pupil headset adjustments
Before you calibrate, make sure to properly adjust the headset to get optimal eye detection and world camera FOV.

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
    <small>You can <b>slide</b> the eye camera arm along the track.</small>
  </td>
  <td valign="top">
    <small>You can <b>rotate</b> the eye camera about its ball joint.</small>
  </td>
  <td valign="top">
    <small>You can <b>rotate</b> the world camera to align with your FOV.</small>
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
  <small>If the ball joint is lose, then tighten the screw along it.</small>
  </td>
  </tr>
</tr>
</table>

### Focus Cameras
It is **very important** that your eye camera(s) are in focus. You will not achieve optimal eye tracking performance with poorly focused cameras. Pupil cameras are focused manually using the focus tool to twist the lens of the eye camera and adjusting the focal depth.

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
      <small><b>Very important</b> - make sure the eye camera is in focus. If you can see details of your iris, then the focus is most likely good.</small>
    </td>
    <td valign="top">
      <small>Set the focus for the distance at which you will be calibrating.</small>
    </td>
  </tr>
</table>

## Pupil Detection
After focusing the eye camera, take a look at the Eye window. If the pupil is detected you will see a <font color='red'>red circle</font> around the edge of your pupil and a <font color='red'>red dot</font> at the center of your pupil.

If the algorithm's detection confidence is high, the red circle will be opaque. If confidence diminishes the circle will become more transparent.

Try moving your head around a bit while looking at your eye to see that the pupil is robustly detected in various orientations.

### Eye image mode
There are three modes that you can select from the `General` menu: Camera Image, Region of Interest (ROI), and Algorithm. Here we will discuss Camera Image and Algorithm view mode.

<table>
<tr>
  <th><p align='center'>Camera Image</p></th>
  <th><p align='center'>Algorithm
</tr>
  <tr>
    <td width="50%">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/pupil-detection/pupil-camimage2.png" width="100%">
    </td>
    <td width="50%">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/pupil-detection/pupil-algorithm.png" width="100%">
    </td>
  </tr>
  <tr>
    <td valign='top'>
    <small>Raw eye camera image. This uses the least amount of CPU power. <font color='red'>Red</font> ellipse and <font color='red'>red dot</font> are visualizations of the pupil detection algorithm.</small>
    </td>
    <td valign='top'>
    <small>Algorithm mode shows a visualization of the pupil detection algorithm parameters on top of the eye video stream.</p></small>
    </td>
  </tr>
</table>



### Pupil detection algorithm settings
Switch to `Algorithm` mode so that you can see a visualization of the pupil algorithm parameters set in the GUI.

<table>
  <p align="center"></p>
  <tr>
    <td><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/eye-ui/pupil-detect-algor.png" width="100%"></td>
    <td><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/pupil-detection/pupil-algorithm.png" width="100%"></td>
  </tr>
</table>

* In the `General` menu in the sidebar, switch the `Mode` to `Algorithm`
  * Scroll down to the `Pupil Detector 2D` submenu
  * Adjust `Pupil min` and `Pupil max` sliders.
  * Red circles in the bottom left visualize `Pupil min` and `Pupil max` values.
  * The green circle and value displayed at the center of the circles is the current pupil diameter. Make sure the green circle is within the two red circles.

See [Pupil Capture](Pupil-Capture#pupil-detection) for more details about pupil detector settings and advanced options.

## Calibrate
Pupil calibration process uses at minimum two cameras. One camera that captures a subject's eye movements - Eye Camera - and another that records the subject's FOV - World Camera.

In order to know what someone is looking at -- their `gaze` -- we first need to find out how these two streams of information are correlated. This is what we call calibration.

### Basic workflow using the `Screen Marker` calibration method
Go to the `World` window.

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/recording-directory/record-callout.png" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-hardware/calibrate/calibrate-border.png" width="100%"></td>
  </tr>
  <tr>
    <td valign='top'>
    <small>Click `c` on the world screen or press `c` on the keyboard to start calibrate.</small>
    </td>
    <td valign='top'>
    <small>Follow the marker on the screen with your eyes and try to keep your head stationary</small>
    </td>
  </tr>  
</table>

Quick steps:
  * In the `Calibration` sub-menu select `Screen Marker Calibration` as the method.
  * In the `Calibration>Controls` sub-menu:
    * Choose the `monitor` from the drop down menu (if you have more than one monitor).
    * Click `fullscreen` (recommended) to display the calibration animation in full screen mode.


There are other calibration methods and lots more information about how calibration works -- read more on [calibration](Pupil-Capture#calibration).

## Record
Once calibrated, you can start capturing data.

This means that Pupil Capture will save the world video stream and all corresponding gaze data in a folder.

<img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture-v07-world-recording.png" width="100%">

Quick steps:

  * Start recording: Press the `r` key on your keyboard or press the circular 'R' button in the left hand side of the world window.
  * The elapsed recording time will appear next to the 'R' button.
  * Stop recording: Press the `r` key on your keyboard or press the circular 'R' button in the left hand side of the world window.

See a video demonstration of how to set recordings path, session name, and start recording -- [here](http://youtu.be/VzIXFUqv99s).

### Where is the recording saved?
By default, each recording will live in its own unique data folder contained in the `recordings` folder.

You can make as many recordings as you like.  

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/recording-directory/recording_folder_v07.png" width="100%">
</p>

The default `recordings` directory will have the following hierarchy.

* `recordings`
  * 2016-04-05
    * 001
    * 002
    * 003
    * ###

## Start Pupil Player
Now that you have recorded some data, you can play back the video and visualize gaze data, marker data, and more.

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/icon/pupil-player-pointer.png" width="15%">
</p>


### Player Window

The `Player` window is the main control center for `Pupil Player`. It  displays the recorded video feed from pupil capture file.

Let's get familiar with the `Player` window.


<img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-player/pupil-player-callout.png" width="100%">


  1. **Graphs** - this area contains performance graphs. You can monitor `CPU` and `FPS` and pupil algorithm detection confidence. These graphs are the same as in the `World` window..
  1. **Settings GUI Menu** - This is the main GUI for Pupil Player. You can use this menu primarily to launch plugins and control global settings.  
  1. **Plugin GUIs** - Each Plugin spawns its own GUI window. You can control settings of each Plugin in the GUI window. For details on all plugins see documentation on [Pupil-player]() in the user guide.  
  1. **Seek Bar and Trim Marks** - You can drag the playhead (large circle) to scrub through the video or `space` bar to play/pause. You can use the arrow keys to advance one frame at a time. Drag the small green circles at the end of the seek bar to set trim marks. Trim marks directly inform the section of video/data to export.
  1. **Hot keys** - this area contains clickable buttons for plugins.

### Where are Pupil Player exports saved?

Exports are saved within a dedicated folder named `exports` within the original recording folder.

Each export is contained within a folder within the `exports` folder. The numbers of the export correlate to the trim marks (frame start and frame end) for the export.  

Below is an example of an export.

<div align="center">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-player/recording-directory/recording_folder_exports_v07.png" width="100%">
</div>