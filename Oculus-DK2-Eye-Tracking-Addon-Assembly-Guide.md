# Assembly Guide 

This page will guide you through all steps needed to turn your Oculus DK2 into an eye tracking HMD using the Pupil Oculus DK2 eye tracking add-on cups.

### Install lens in cup

[![step0](https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/hmd_assembly/step0.png)](https://youtu.be/AVeUwAFKmAc)

Take the lens out of an existing Oculus lens cup.

[![step1](https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/hmd_assembly/step1.png)](https://youtu.be/ztT9WkDhpow)

Remove the LED ring and insert the lens into the Pupil eye tracking cup.

[![step2](https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/hmd_assembly/step2.png)](https://youtu.be/_Y0_4LDhphY)

Install the LED ring and connect the LED power supply.

### Install cup in DK2

[![step3](https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/hmd_assembly/step3.png)](https://youtu.be/5LqjfgbDydM)

Route the USB cables through the vent holes in the top of the Oculus DK2.

[![step4](https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/hmd_assembly/step4.png)](https://youtu.be/bvdxMYtzVTE)

Connect the eye tracking cup to the USB cable. Remove the old cup and insert the eye tracking cup in the DK2.

### Connection and Camera

Once you plug the usb cables into your computer: 
* the right eye camera will show up with the name: `Pupil Cam 1 ID0`
* the left eye camera will show up with the name: `Pupil Cam 1 ID1`

Both cameras are fully UVC compliant and will work with OpenCVs video backend, Pupil Capture, and libraries like `libucv` and `pyuvc`.
