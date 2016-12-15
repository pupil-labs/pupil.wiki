In order to support isochronous USB transfer on Windows, you will need to install drivers for the cameras in your Pupil headset. 

## Download drivers and tools
1. Download and install [libusbk 3.0.7.0](https://sourceforge.net/projects/libusbk/files/libusbK-release/3.0.7.0/libusbK-3.0.7.0-setup.exe/download).
1. Download [Zadig](http://zadig.akeo.ie/downloads/zadig_2.2.exe).
1. Plug in your Pupil headset 

## Install drivers for your Pupil headset


1. Start ZadiG. 

![Zadig GUI](media/windows_driver_setup/zadig_001.jpg)

From the options menu, uncheck **hide composite devices**, and check **display all devices**.

1. Locate your Pupil headset composite device. It is **very important** that you select the composite parent and not one of the interfaces.
1. Set the driver replacement to `libusbK (v3.0.7.0)` and click **Replace driver**
1. Verify the driver is correctly replaced. Open device manager. Your Pupil headset cameras should be listed under a new category titled: `libusbK USB Devices`.