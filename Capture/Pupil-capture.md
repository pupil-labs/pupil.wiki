## About
Pupil Capture is the software used with the Pupil headset. The software reads the video streams coming in from the world camera and the eye camera(s). Pupil Capture uses the video streams to detect your pupil, track your gaze, detect and track markers in your environment, record video and events, synchronize with other sensors, and stream data in realtime.

## Calibration
Pupil uses two cameras. One camera records a subject's eye movements -- we call this the `eye camera`. Another camera records the subject's field of vision -- we call this the `world camera`. In order to know what someone is looking at, we must find the parameters to a function that correlates these two streams of information.

## Before every calibration
Make sure that the users pupil is robustly tracked. Check the `Confidence` graph in the world window. Good pupil detection should see a high confidence (approaching 1.0). Often poor pupil detection is the result of a poorly focused eye camera. Switch to the eye window and check that the camera is in focus and the <font color="red">red ellipse</font> fits tightly around your pupil.

Make sure that the world camera is in focus for the distance at which you want to calibrate, and that you can see the entire area you want to calibrate within the world cameras extents (FOV).

## Calibration Methods
First select the calibration method you would like to use:

<div align="center">
<img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/capture/capture-calibmethod.png" width="30%">
</div>

### Screen Marker Calibration
This is the default method, and a quick method to get started. It is best suited for close range eye-tracking in a narrow field of view.

<div align="center">
<img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/capture/capture-screenmarker.png" width="30%">
</div>

1. Select `Screen Marker Calibration`
1. Select your `Monitor` (if more than 1 monitor)
1. Toggle `Use fullscreen` to use the entire extents of your monitor (recommended).
1. Press `c` on your keyboard or click the `C` button in the left hand side of the world window to start calibration.
1. Follow the marker on the screen with your eyes. Try to keep your head still during calibration.
1. The calibration window will close when calibration is complete.

Advanced parameters

1. `Marker size` - adjust the slider for a larger or smaller calibration target.
1. `Sample duration` - adjust the slider to set the number of frames to sample the eye and marker position.

### Manual Marker Calibration
This method is best used done with an operator and a subject. You can also self calibrate with this method with a bit of practice.

This method is suited for midrange distances and can accommodate a wide field of view. You need to print out markers made of concentric circles, like the two shown below.

[Download markers to print](media/calibration-markers/pupil_calibration_marker.pdf) or display on smartphone/tablet screen.

<div align="center">
<img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/calibration-markers/manual_calibration_marker-01.png" width="50%">
</div>

<div align="center">
<img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/calibration-markers/manual_calibration_marker-02.png" width="50%">
</div>

1. Select `Manual Marker Calibration`
1. Press `c` on your keyboard or click the `C` button in the left hand side of the world window to start calibration.
1. Stand in front of the subject (the person wearing the Pupil headset) at the distance you would like to calibrate. (1.5-2m)
1. Ask the subject to follow the marker with their eyes and hold their head still.
1. Show the marker to the subject and hold the marker still. If audio feedback is on, you will hear a "click" sound when data sampling starts, and one second later a "tick" sound when data sampling stops.
1. Move the marker to the next location and hold the marker still.
1. Repeat until you have covered the subjects field of view (generally about 9 points should suffice).
1. Show the 'stop marker' or press `c` on your keyboard or click the `C` button in the left hand side of the world window to stop calibration.

<div align="center">
<img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/capture/capture-manualmarker.png" width="30%">
</div>

Advanced parameters

 1. `filter aperture` - control the  parameters of the marker detector.
 1. `show edges` -  turn on for debugging to display edges of the detected marker in the world view.

### Natural Features Calibration
This method is for special situations and far distances. Usually not required.

<div align="center">
<img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/capture/capture-naturalfeatures.png" width="30%">
</div>

1. Select `Natural Features Calibration`
1. Press `c` on your keyboard or click the `C` button in the left hand side of the world window to start calibration.
1. Ask the subject (the person wearing the Pupil headset) to look a point in within their field of vision. *Note* - you should pick a salient feature in the environment.
1. Click on that point in the world window.
1. Data will be sampled.
1. Repeat until you have covered the subjects field of view (generally about 9 points should suffice)
1. Press `c` on your keyboard or click the `C` button in the left hand side of the world window to stop calibration.

<!--- ## Calibration Results
Loading the `Show Calibration` plugin from the `General` sub-menu will show an evaluation of the calibration quality. In a "good" calibration, the `Number of used samples` should be more than `180` and the `fraction of used data points` should be more that `0.75`.

<div align="center">
<img src="https://placehold.it/800x600" width="100%">
</div>

The green outline show the calibrated area. Orange shows the sampled data points. Red shows outliers. Usually large outliers are blinks, other large outliers can often be attributed to subject error (not looking at the marker). Open image in another tab to see it at full resolution.
--->

## Notes on calibration accuracy
Using screen based 9 point calibration method, you should easily be able to archive tracking accuracy within the physiological limits (1-2 visual degrees).

* Any calibration is accurate only at its depth level relative to the eye (parallax error).
* Any calibration is only accurate to the field of view (in the world video) that you calibrated. For example: If during your calibration you only looked at markers or natural features (depending on your calibration method) that are in the left half, you will not have good accuracy in the right half.

## Recording
Press `r` on your keyboard or press the `R` button in the left hand side of the world window to start recording. You will see red text with the elapsed time of recording next to the `R` button. To stop recording, press `r` on your keyboard or press the `R` button on screen.

<div align="center">
<img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/basic-workflow/pupil-capture/world-ui/world-ui-record.png" width="30%">
</div>

You can set the folder or `Path to recordings` and the `Recording session name` in the `Recorder` sub-menu within the GUI. Note -- you must specify an existing folder, otherwise the `Path to recordings` will revert to the default path.  

### What will be in the session folder?
If you open up a session folder you will see a collection of video(s) and data files. Take a look at [[Data format]] to see exactly what you get.


## Pupil Sync
`pupil_sync` can help you to collect data from different devices and control an experiment with multiple actors (data generators and sensors) or use more than one Pupil device simultaneously:

<p align="center">
  <a href="https://www.youtube.com/watch?v=2a6awbn9Cao" target="_blank">
    <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/capture/pupil-sync-2.PNG" width="100%">
  </a>
</p>


* Load the `Pupil Sync` plugin from the `General` sub-menu in the GUI.
* Once the plugin is active it will show all other local network pupil sync nodes in the GUI
* It will also auto-magically synchronize time up to 0.1ms.
* Furthermore actions like starting and stopping a recording on one device will be mirrored instantly on all other devices.

For this to work your network needs to allow `UDP` transport. If the nodes do not find each other, create a local wifi network and use that instead.

Pupil sync can easily be integrated in your own app or device. Have a look at [pupil-helpers](https://github.com/pupil-labs/pupil-helpers/tree/master/pupil_sync) to get started.


## Pupil Broadcast Server
`Pupil Server` is a plugin that is used to broadcast data over the network using the excellent library [Zero MQ](http://zeromq.org/).

* Load the `Pupil Server` plugin from the `General` sub-menu in the GUI.
* It will automatically begin broadcasting at the default `Address` specified.
* Change the address and port as desired.

  <div align="center">
  <img src="https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/screenshots/v04_plugin_server_settings.png" width="100%">
  </div>


* If you want to change the address, just type in the address after the `tcp://`

### Receiving Data with your own app.
ZeroMQ has bindings to many languages. Reading the stream using python goes like so:

```python
"""
Receive data from Pupil server broadcast over TCP
test script to see what the stream looks like
and for debugging
"""
import zmq
import json

#network setup
port = "5000"
context = zmq.Context()
socket = context.socket(zmq.SUB)
socket.connect("tcp://127.0.0.1:"+port)

# recv all messages
socket.setsockopt(zmq.SUBSCRIBE, '')
# recv just pupil postions
# socket.setsockopt(zmq.SUBSCRIBE, 'pupil_positions')
# recv just gaze postions
# socket.setsockopt(zmq.SUBSCRIBE, 'gaze_positions')

while True:
    topic,msg =  socket.recv_multipart()
    msg = json.loads(msg)
    print  "\n\n",topic,":\n",msg

```

We have written some simple Python scripts that you can try using Pupil Server to have your gaze control a mouse. Or just print out streaming from Pupil Server. For more simple scripts, check out the [pupil-helpers repository](https://github.com/pupil-labs/pupil-helpers).

### Message Format for Pupil Server
Messages from pupil server mirror all objects in the `events` dict that is used internally in pupil capture and player. The data is send per topic (`pupil_positions`, `gaze_positions` ...) and serialized using [json](https://docs.python.org/2/library/json.html). The example above tells it all.

## Surface Tracking
The `Surface Tracking` plugin allows you to define surfaces within your environment and track surfaces in realtime using a 5x5 square marker. We were greatly inspired by the [ArUco marker tracking library](http://www.uco.es/investiga/grupos/ava/node/26).

*  Markers - We use a 5x5 square marker. This is **not** the same marker that is used by ArUco (they use 7x7).
*  Using a 5x5 marker gives us 64 unique markers.
*  Why the 5x5 grid? The 5x5 grid allows us to make smaller markers that can still be detected. Markers can be printed on paper, stickers, or displayed on the screen.

<!-- video is outdated commented out until updated -->
<!-- See the video linked below for an introduction and workflow.

**[Surface Tracking Intro Video](http://youtu.be/bmqDGE6a9kc)** -->

### Defining Surfaces
A surface can be defined by one or more markers. Surfaces can be defined with Pupil Capture in real-time, or offline with Pupil Player. Below we provide an outline of steps.

*  Generate markers with [this script](https://gist.github.com/willpatera/7908319#file-make_square_markers-py), or download the markers from the image below.

![All 64 Markers](http://pupil-labs.com/media/img/all_markers.png)
_Note_ When printing markers, ensure that white space remains around the square marker. You can scale the markers to different sizes, but make sure to have a white border width of at least 1.2 x the marker grid size for marker, unless the marker is affixed onto a white (or light colored) background.
*  Define surfaces within your environment using one or more fiducial markers. Surfaces can be defined with a minimum of one marker. The maximum number of markers per surface is limited by the number of markers we can produce with a 5x5 grid.
*  Use Pupil Capture or Pupil Player to add surfaces, name surfaces, add or remove markers from surfaces, and edit surface boundaries.
*  Your defined surfaces are saved, so that the next time you run Pupil Capture or Pupil Player, your surfaces (if visible) will appear when you start the marker tracking plugin.
*  Surfaces defined with more than 2 markers are detected even if some markers go outside the field of vision or are obscured.
*  We have created a window that shows registered surfaces within the world view and the gaze positions that occur within those surfaces in realtime.
*  Streaming Surfaces with Pupil Capture - Detected surfaces as well as gaze positions relative to the surface can be streamed locally or over the network with pupil server. Check out [this video](http://youtu.be/qHmfMxGST7A) for a demonstration.
*  Surface Metrics with Pupil Player - if you have defined surfaces, you can generate surface visibility reports or gaze count per surface.
