Welcome to the DriverStation wiki!
![](https://www.dropbox.com/s/o1fh6z4dijekbvw/DriverStaionApp1.jpg?raw=1)
![](https://www.dropbox.com/s/xypaca1izbfi95c/DriverStationApp2.jpg?raw=1)

# Dev Environment Setup
1. Create Debug and Profile folders
1. Create Release folder:  /home/robot/executable/DriverStation/
1. Install QT Creator 4.7.2
1. Install eROS and perform:
  > cd ~/catkin_ws/src/eROS/src/Communication/MessageGeneration/
  > python message_generator.py -g message.xml
1. Install gstreamer tools:
  > sudo apt-get install libgstreamer1.0-0 gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-doc gstreamer1.0-tools libgstreamer-plugins-base1.0-dev libgstreamer-plugins-good1.0-dev
  > sudo cp /usr/lib/x86_64-linux-gnu/gstreamer-1.0/include/gst/gstconfig.h /usr/include/gstreamer-1.0/gst/
1. Install Opencv
  > Follow: https://docs.opencv.org/2.4/doc/tutorials/introduction/linux_install/linux_install.html?highlight=installation
  > sudo apt-get install libopencv-dev
  