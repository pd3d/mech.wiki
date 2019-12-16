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



### References
1. [Raspbian Os](https://www.raspberrypi.org/downloads/raspbian/)
1. [Install OpenCV 4 on your Raspberry Pi](https://www.pyimagesearch.com/2018/09/26/install-opencv-4-on-your-raspberry-pi/)