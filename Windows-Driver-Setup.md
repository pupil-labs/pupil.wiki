In order to support isochronous USB transfer on Windows, you will need to install drivers for the cameras in your Pupil headset. 

## Download drivers and tools
1. Download and install [libusbk 3.0.7.0](https://sourceforge.net/projects/libusbk/files/libusbK-release/3.0.7.0/libusbK-3.0.7.0-setup.exe/download).
1. Download [Zadig](http://zadig.akeo.ie/downloads/zadig_2.2.exe).
1. Plug in your Pupil headset 

## Install drivers for your Pupil headset


1. Start ZadiG. 
  
  ![Start Zadig](media/windows_driver_setup/zadig_001.jpg)

2. In the `Options` menu **check** `List All Devices`.

  ![Zadig options menu](media/windows_driver_setup/zadig_002.jpg)

3. In the `Options` menu **uncheck** `Ignore Hubs or Composite Parents`. In the dropdown list you should now see devices with the name *Pupil Cam1* followed by an ID. 

  ![Zadig pupil cam](media/windows_driver_setup/zadig_003.jpg)

  You can select **any** of the devices starting with the name *Pupil Cam1*. (Note - The number of devices depends on your headset configuration. For example, if you have a binocular setup, you will see Pupil Cam1 ID2, Pupil Cam1 ID1, Pupil Cam1 ID0.)

4. Select one of the **Pupil Cam1** devices. Select `libusbK (v3.0.7.0)` from the options list (to the right of the green arrow ➡️ ). Click `Replace Driver`. This will replace drivers for all **Pupil Cam1** devices because they share a composite parent.  

  ![Zadig replace driver](media/windows_driver_setup/zadig_004.jpg)

5. Verify the driver is correctly replaced in `Windows Device Manager`. Your Pupil headset cameras should be listed under a new category titled: `libusbK USB Devices`. (Note: Device names will all show up with the same name in Windows - don't worry - just make sure that the number of devices are the same as the number of cameras you have connected.)

  ![Windows device manager libusbK](media/windows_driver_setup/device_manager_check.jpg)
