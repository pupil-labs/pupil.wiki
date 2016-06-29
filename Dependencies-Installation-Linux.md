These installation instructions are tested using **Ubuntu 14.04 or higher** running on many machines. Do not run Pupil on a VM unless you know what you are doing.

## Install Dependencies

Let's get started! Its time for `apt-get`.  Just copy paste into the terminal and listen to your machine purr.

    sudo apt-get install python-opengl mesa-common-dev libglu1-mesa-dev git python-setuptools libusb-1.0-0-dev cmake python-zmq python-dev python-opencv python-scipy python-pip libav-tools build-essential libglew-dev nasm pkg-config wget libopencv-dev


Install ffmpeg (we need a more recent version that the apt one.)
```
curl https://gist.githubusercontent.com/mkassner/1caa1b45c19521c884d5/raw/b5ce332808b8e26406af0db78115761ea605441c/install_ffmpeg_ubuntu.sh | bash
```


Turbojpeg
```
wget -O libjpeg-turbo.tar.gz http://sourceforge.net/projects/libjpeg-turbo/files/1.4.2/libjpeg-turbo-1.4.2.tar.gz/download
tar xvzf libjpeg-turbo.tar.gz
cd libjpeg-turbo-1.4.2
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
    pip install msgpack_python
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
    git checkout tags/3.1.2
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


Finally, we install 3D eye model dependencies:

```shell
sudo apt-get install libgoogle-glog-dev libatlas-base-dev libeigen3-dev
sudo add-apt-repository ppa:bzindovic/suitesparse-bugfix-1319687
sudo apt-get update
sudo apt-get install libsuitesparse-dev
# install ceres-solver
git clone https://ceres-solver.googlesource.com/ceres-solver
cd ceres-solver
mkdir build && cd build
cmake .. -DBUILD_SHARED_LIBS=ON 
make -j3
make test
sudo make install
sudo sh -c 'echo "/usr/local/lib" > /etc/ld.so.conf.d/ceres.conf'
sudo ldconfig
#we also need boost and boost-python bindings
sudo apt-get install libboost-dev
sudo apt-get install libboost-python-dev
```



Phew -- **Done!**

=========================


[opencv]: http://opencv.org/
[atb]: http://anttweakbar.sourceforge.net/doc/
[glfw]: http://www.glfw.org/
[eye_size]: https://github.com/pupil-labs/pupil/blob/v0.3.6/pupil_src/capture/main.py#L103