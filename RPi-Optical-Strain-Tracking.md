# Installation

> NOTES:
> * The following guide assumes that the user understand the steps towards setting-up a fresh Raspbian Os image on his/her Raspberry Pi
> * The following guide was tested on a Raspberry Pi 3 B+
> * The following guide was tested on Raspbian Buster with Desktop [1]


***

1. Expand Pis Filesystem
   * `sudo raspi-config`
   * `Advanced Options > Expand Filesystem`
   * Reboot Pi

1. Ensure that your Pi is up-to-date
   * `sudo apt-get update && sudo apt-get upgrade`

1. Install OpenCV 4 dependencies on your Raspberry Pi
   * `sudo apt-get install build-essential cmake unzip pkg-config`
   * `sudo apt-get install libjpeg-dev libpng-dev libtiff-dev`
   * `sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev`
   * `sudo apt-get install libxvidcore-dev libx264-dev`
   * `sudo apt-get install libgtk-3-dev`
   * `sudo apt-get install libcanberra-gtk*`
   * `sudo apt-get install libatlas-base-dev gfortran`
   * `sudo apt-get install python3-dev`

1. Download OpenCv 4 for your Raspberry Pi
   * `cd ~`
   * `wget -O opencv.zip https://github.com/opencv/opencv/archive/4.0.0.zip`
   * `wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/4.0.0.zip`
   * `unzip opencv.zip`
   * `unzip opencv_contrib.zip`
   * `mv opencv-4.0.0 opencv`
   * `mv opencv_contrib-4.0.0 opencv_contrib`

1. Configure your Python 3 virtual environment for OpenCV 4
   > **NOTE:** This section was based of [2] and corrected using the changes from [3]
   * `wget https://bootstrap.pypa.io/get-pip.py`
   * `sudo python3 get-pip.py`
   * `sudo pip install virtualenv virtualenvwrapper`
   * `sudo rm -rf ~/get-pip.py ~/.cache/pip`
   * Modify `~/.bashrc` to enable the virtual environment call on every shell:
     * `sudo nano ~/.bashrc`
     * Append:
       ```
         export WORKON_HOME=~/.virtualenvs
         export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3
         source /usr/local/bin/virtualenvwrapper.sh
       ```
1. Install Numpy within the virtual environment
   * Ensure that you are within the virtual environment `workon cv`
   * `pip install numpy`

1. CMake and compile OpenCv 4 for Raspberry Pi
   > **NOTE:** This section was based of [2] and corrected using the changes from [4]
   * `cd ~/opencv`
   * `mkdir build`
   * `cd build`
   * Then execute `cmake` with the following flags:
     ```
       cmake -D CMAKE_BUILD_TYPE=RELEASE \
             -D CMAKE_INSTALL_PREFIX=/usr/local \
             -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib/modules \
             -D ENABLE_VFPV3=ON \
             -D BUILD_TESTS=OFF \
             -D OPENCV_ENABLE_NONFREE=ON \
             -D INSTALL_PYTHON_EXAMPLES=OFF \
             -D BUILD_EXAMPLES=OFF ..
     ```

### References
1. [Raspbian Os](https://www.raspberrypi.org/downloads/raspbian/)
1. [Install OpenCV 4 on your Raspberry Pi](https://www.pyimagesearch.com/2018/09/26/install-opencv-4-on-your-raspberry-pi/)
1. [Virtualenv Workon ERROR: Command Not Found](https://stackoverflow.com/questions/34611394/virtualenv-workon-command-not-found)
1. [NEON does NOT get enabled on ARM](https://github.com/opencv/opencv/issues/8945)