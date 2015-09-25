These installation instructions are proven to work on 64bit Ubuntu 14.04LTS running on a virtual machine and on a Lenovo Thinkpad X201.

## Install Dependencies

Let's get started! Its time for `apt-get`.  Just copy paste into the terminal and listen to your machine purr.

    sudo apt-get install python-opengl mesa-common-dev libglu1-mesa-dev git python-setuptools libusb-1.0-0-dev cmake python-zmq python-dev python-pip libav-tools python-scipy build-essential libglew-dev nasm  pkg-config wget


Install ffmpeg

```
curl https://gist.githubusercontent.com/mkassner/1caa1b45c19521c884d5/raw/b5ce332808b8e26406af0db78115761ea605441c/install_ffmpeg_ubuntu.sh | bash
```

Install OpenCV
```
wget -O OpenCV-2.4.9.zip http://sourceforge.net/projects/opencvlibrary/files/opencv-unix/2.4.9/opencv-2.4.9.zip/download
unzip OpenCV-2.4.9.zip
cd opencv-2.4.9
mkdir build
cd build
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D WITH_TBB=ON -D BUILD_NEW_PYTHON_SUPPORT=ON -D WITH_OPENGL=ON ..
make -j4
sudo make install
sudo sh -c 'echo "/usr/local/lib" > /etc/ld.so.conf.d/opencv.conf'
sudo ldconfig
```

Turbojpeg
```
wget -O libjpeg-turbo-1.3.90.tar.gz http://sourceforge.net/projects/libjpeg-turbo/files/1.3.90%20%281.4%20beta1%29/libjpeg-turbo-1.3.90.tar.gz/download
tar xvzf libjpeg-turbo-1.3.90.tar.gz
cd libjpeg-turbo-1.3.90
./configure --with-pic
sudo make install
```

libuvc
```
git clone https://github.com/pupil-labs/libuvc
cd libuvc
mkdir build
cd build
cmake ..
make && sudo make install
```

udev rules for running libuvc as normal user:
```
echo 'SUBSYSTEM=="usb",  ENV{DEVTYPE}=="usb_device", GROUP="plugdev", MODE="0664"' | sudo tee /etc/udev/rules.d/10-libuvc.rules > /dev/null 
sudo udevadm trigger
```

Install packages with `pip`

    sudo pip install numexpr
    sudo pip install cython
    sudo pip install psutil
    sudo pip install pyzmq
    sudo pip install https://github.com/zeromq/pyre/archive/master.zip

Install `PyAV`
```
cd ~/
git clone https://github.com/pupil-labs/PyAV
cd PyAV
sudo python setup.py install
```

install [glfw3][glfw]

    sudo apt-get install libxrandr-dev libxi-dev libxcursor-dev libxxf86vm-dev libxinerama-dev
    cd ~/
    git clone http://github.com/glfw/glfw
    cd glfw/
    git checkout tags/3.1.1
    cmake -G "Unix Makefiles"  -DBUILD_SHARED_LIBS=TRUE
    sudo make install
    sudo ln -s /usr/local/lib/libglfw.so.3 /usr/lib/libglfw.so.3 
    cd ../
    sudo rm -r glfw

install pupil module `pyuvc`

    cd ~/
    git clone http://github.com/pupil-labs/pyuvc
    cd pyuvc
    sudo python setup.py install

install pupil module `pyglui`

    cd ~/
    git clone http://github.com/pupil-labs/pyglui --recursive
    cd pyglui
    sudo python setup.py install




That's it -- **Done!**

=========================


[opencv]: http://opencv.org/
[atb]: http://anttweakbar.sourceforge.net/doc/
[glfw]: http://www.glfw.org/
[eye_size]: https://github.com/pupil-labs/pupil/blob/v0.3.6/pupil_src/capture/main.py#L103