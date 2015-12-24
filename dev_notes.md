## Linux capture backend improvements

gstreamer1.0 pipeline:
```shell
 gst-launch-1.0 -e -v -m  v4l2src device=/dev/video3 ! tee name=t t. ! queue ! videoscale ! video/x-raw,format=RGB, width=1280,height=720,framerate=24/1 ! identity check-imperfect-timestamp=false ! fakesink sync=false  t. ! queue ! videoscale ! video/x-raw,width=1280,height=720,framerate=24/1 ! videoconvert ! jpegenc  !  avimux ! filesink location=~/tester.avi
```

No faster than current implementation. 

Waiting for v4l2 to support c930e h264 capture, then we will use dual streaming with raw for preview and h264 direct to file.



## 12.04 for bundle
pyav dependency ffmpeg
use https://gist.github.com/mkassner/1caa1b45c19521c884d5

install opencv without ffmpeg, without prefix and without setting rpath.
```
wget -O OpenCV-2.4.9.zip http://sourceforge.net/projects/opencvlibrary/files/opencv-unix/2.4.9/opencv-2.4.9.zip/download
unzip OpenCV-2.4.9.zip
cd opencv-2.4.9
mkdir build
cd build
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_SKIP_RPATH=ON -D WITH_TBB=ON -D BUILD_NEW_PYTHON_SUPPORT=ON -D WITH_V4L=OFF -D INSTALL_C_EXAMPLES=OFF -D INSTALL_PYTHON_EXAMPLES=OFF -D BUILD_EXAMPLES=OFF -D WITH_QT=OFF -D WITH_OPENGL=OFF -D WITH_FFMPEG=OFF -D WITH_GSTREAMER=OFF ..
make -j4
sudo make install
sudo sh -c 'echo "/usr/local/lib" > /etc/ld.so.conf.d/opencv.conf'
sudo ldconfig
```