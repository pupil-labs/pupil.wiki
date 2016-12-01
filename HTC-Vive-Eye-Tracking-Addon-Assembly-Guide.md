# Assembly Guide 

This page will guide you through all steps needed to turn your HTC Vive into an eye tracking HMD using a Pupil Labs eye tracking add-on.

### Install the add-on. No tools required.

[![step0](https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/hmd_assembly/vive_p0.png)](https://www.youtube.com/watch?v=HGMjJLnK2_4&list=PLi20Yl1k_57r4j0LXDfo6IYXAKTp_FIKf)

### A detailed look..

... at the engagement process between the eye tracking ring the the lens holding geometry. **Do not follow these steps.** Just have a look to get a feeling for the snap-in part to the guide above.
 
[![step1](https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/hmd_assembly/vive_p1.png)](https://www.youtube.com/watch?v=nIzuwHagIXQ&list=PLi20Yl1k_57q0YALGi-ybQ5-wMjrZ022i&index=1)

### Connection and Camera

Once you plug the usb cables into your computer: 
* the right eye camera will show up with the name: `Pupil Cam 1 ID0`
* the left eye camera will show up with the name: `Pupil Cam 1 ID1`


###Focus and Resolutions
After assembly and connection. Fire up Pupil Capture or Service and adjust the focus of the eye cameras by rotating the lens by a few degrees (not revolutions) in the lens housing.

Use `640x480` or `320x240` resolution to get `120fps` and a good view of the eye. Other resolutions will crop the eye images.

### Interfacing with other software or your own code.

Both cameras are fully UVC compliant and will work with OpenCVs video backend, Pupil Capture, and libraries like `libucv` and `pyuvc`.
