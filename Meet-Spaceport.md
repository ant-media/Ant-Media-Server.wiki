# Spaceport 1.1
Volumetric video is a field of media production technique that captures a three-dimensional space such as a place, person, or any object. Spaceport developed by Ant Media creates an end-to-end solution to capture dynamic scenes and offers a truly three-dimensional viewing experience with 6 Degrees of Freedom. It supports video playback on 

* VR Goggles 
* Web Browsers 
* Mobile Devices

This document shows how you can install Spaceport and it is laid out in a fashion that allows you to use it as a reference while you’re building Spaceport. It is intended for readers who have prior exposure to Azure SDK and ROS.

## 1. Initial Configuration
Before moving forward, you have to have already installed ROS and Ubuntu 18.04. ROS Melodic Morenia is supported until April 2023, when Ubuntu 18.04 will reach EOL as well. So, you can install ROS Noetic by then.
If you want to perform a quick installation, you can follow these steps. However, keep in mind that not all details are mentioned in the steps here. For a detailed description visit [here](http://wiki.ros.org/melodic/Installation/Ubuntu).

Step 1: The first step is adding the ROS repository to your ubuntu sources.list

`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc)main" > /etc/apt/sources.list.d/ros-latest.list'`

Step 2: Add Official ROS repo keyring

`sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654`

Step 3: And finally, update your packages list

`sudo apt update`

Step 4: Install ROS Melodic desktop package on Ubuntu 18.04

`sudo apt install ros-melodic-desktop-full`

Step 5: Let’s configure our environment. This is a very important step, once we have it done, working with ROS will be smooth.

`echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc`
`source ~/.bashrc`

We are almost there!

Step 6: To install this tool and other dependencies for building ROS packages, run:

`sudo apt install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential`

Step 7:  With the following, you can initialize rosdep.

`sudo apt install python-rosdep`
`sudo rosdep init`
`rosdep update`

Now, you have ROS Melodic installed and ready to use!

Step 8:At this point, we must have everything in place. Let’s try some ROS commands to make sure the installation has finished successfully.

`roscore`

Your terminal must be stuck here, therefore, you can not execute anything else while you have the roscore process there. Roscore is running and ready to serve other ROS processes!

## 2.Spaceport Network Setup

![](blob:https://imgur.com/0acf7d52-160e-465a-85e3-04452ce40eb9)

To run Spaceport on multiple machines, all the devices must be on the same local network. While working on multiple machines, you need only one roscore running. Choose one device for it- we will call it master. The next part of the tutorial is explained over 3 computers and 6 camera setup. For convenience, the devices are assigned sequential IP addresses. You can customize the devices and network settings for yourself In this scenario, hal is both master and client. marvin1 and marvin2 are clients.

Network Options for configuration are:

`hal    (192.168.1.51)   (master)`

`marvin1(192.168.1.50)   (client)`

`marvin2(192.1.168.1.52) (client)`

Step 1: We have to tell what the hostname means. To do it edit /etc/hostnames file with sudo privileges for all computers:

`sudo gedit /etc/hosts`

Add the following lines to the host file:

`192.168.1.51 hal`

`192.168.1.50 marvin1`

`192.1.168.1.52 marvin2`

Step 2: For all devices open the .bashrc file. Add the following line:

`gedit ~/.bashrc`

`export ROS_MASTER_URL=http://hal:11311`

Step 3: Basic check – Please Try to ping each machine from itself.

ping hal

In the terminal, you should see similar lines below:

`PING hal(192.168.1.50) 56(84) bytes of data.`

`64 bytes from hal(192.168.1.50): icmp_seq=1 til=64 time=0.309ms`

`64 bytes from hal (192.168.1.50): icmp_seq=1 til=64 time=0.233ms`

`64 bytes from hal (192.168.1.50): icmp_seq=1 til=64 time=0.293ms`

`64 bytes from hal (192.168.1.50): icmp_seq=1 til=64 time=0.296ms`

Step 4: Then please try to ping between all machines

Now, you are ready. After completing this tutorial you should be able to configure your devices to work together and exchange data with each other.