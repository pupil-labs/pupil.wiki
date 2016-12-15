In order to support isochronous USB transfer on Windows, you will need to install drivers for the cameras in your Pupil headset. 

1. Download and install [libusbk 3.0.7.0](https://sourceforge.net/projects/libusbk/files/libusbK-release/3.0.7.0/libusbK-3.0.7.0-setup.exe/download).
2. Download and install [Zadig](http://zadig.akeo.ie/downloads/zadig_2.2.exe).
3. Plug in your Pupil headset.
4. Start ZadiG. From the options menu, uncheck **hide composite devices**, and check **display all devices**.
5. Locate your Pupil headset composite device. It is **very important** that you select the composite parent and not one of the interfaces.
6. Set the driver replacement to `libusbK (v3.0.7.0)` and click **Replace driver**
7. Verify the driver is correctly replaced. Open device manager. Your Pupil headset cameras should be listed under a new category titled: `libusbK USB Devices`.