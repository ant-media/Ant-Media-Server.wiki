### **Attention:** We have migrated our documentation to our new platform, Ant Media Resources. Please follow <a href=https://resources.antmedia.io>this link</a> for the latest and up-to-date documentation.
## Getting Transformation Matrixes

To get started you need to:

* Plug 6 Azure Kinect Sensor and complete the Initial Configuration Steps on each machine 
* All of the computers you will use should be on the same network
* Print the calibration pattern “[pattern.jpg](https://drive.google.com/file/d/1hRoHJAE_Oi1zbYEFxRn4jGoHWKOBBqmm/view?usp=sharing)” on a piece of paper (A4)

Step 1: Get and then extract the [ Spaceport Multi-Camera Calibration Tool](https://drive.google.com/drive/folders/1_84DujpcwsAvv4xxXNlS5qIlCNIkDASp?usp=sharing)

Then Choose a computer that will act as a server (this computer may also be a client at the same time), we recommend that it is the most powerful of the available machines.

Step 2: Use the `sendjob` script to start all publishers on the server. In a nutshell, the `sendjob` script will connect to your devices and run publishers on each device at the same time to avoid sync issues. 

Edit following script for your configuration: 
```sh
#!/bin/bash
# $(($(date +%s%N)/1000000))


if pgrep roscore >/dev/null 2>&1
  then
     tput setaf 1; echo "roscore is already running"
  else
     roscore &
     tput setaf 1; echo "roscore just started"
     sleep 4
fi

ssh antmedia@192.168.0.107  << EOF & 
        source /opt/ros/melodic/setup.bash 
        export DISPLAY=:0 
        export ROS_IP=192.168.0.107 
        export ROS_MASTER_URI=http://hal:11311 
        /home/antmedia/Softwares/Azure-Kinect-Sensor-SDK/build/devel/lib/K4A/k4AROSPublisher --postime $1 
EOF

ssh antmedia@192.168.0.103  << EOF & 
        source /opt/ros/melodic/setup.bash 
        export DISPLAY=:0 
        export ROS_IP=192.168.0.103 
        export ROS_MASTER_URI=http://hal:11311 
        /home/alitokur/Softwares/Azure-Kinect-Sensor-SDK/build/devel/lib/K4A/k4AROSPublisher --postime $1 
EOF

ssh antmedia@192.168.0.106  << EOF & 
        source /opt/ros/melodic/setup.bash 
        export DISPLAY=:0 
        export ROS_IP=192.168.0.106 
        export ROS_MASTER_URI=http://hal:11311 
        /home/antmedia/Softwares/Azure-Kinect-Sensor-SDK/build/devel/lib/K4A/k4AROSPublisher --postime $1 
EOF

ssh antmedia@192.168.0.109  << EOF &
        source /opt/ros/melodic/setup.bash
        export DISPLAY=:0
        export ROS_IP=192.168.0.109
        export ROS_MASTER_URI=http://hal:11311
        /home/antmedia/Softwares/Azure-Kinect-Sensor-SDK/build/devel/lib/K4A/k4AROSPublisher --postime $1
EOF

ssh antmedia@192.168.0.102  << EOF &

        source /opt/ros/melodic/setup.bash
        export DISPLAY=:0
        export ROS_IP=192.168.0.102
        export ROS_MASTER_URI=http://hal:11311
	/home/antmedia/Softwares/Azure-Kinect-Sensor-SDK/build/devel/lib/K4A/k4AROSPublisher --postime $1
EOF
```

cd Spaceport-Multi-Camera-Registration-Tool`
`bash sendjob.sh $(($(date +%s%N)/1000000))`

Step 4: In order to run the clients you need the printed calibration pattern. Once printed, attach it to something rigid and place it in a position where it is visible to all sensors.

Step 5: Create a serial.txt. The format should be as follows

null = for reference camera
0 = looking to the same side as the reference camera

1 = looking to the opposite side with the reference camera

Step 6: Then run the `startReg.sh` on the chosen machine.

`cd /VolumetricVideoRegistration/src/registraiton`
`bash startReg.sh`

![](https://i.imgur.com/Qwanjt9.png)

Step 7: Press S to get the image and then Press Q to skip the next step

![](https://i0.wp.com/antmedia.io/wp-content/uploads/2021/01/Screenshot-from-2021-01-27-18-21-08-768x402.png)

Step 8: Find contours with the trackbar for both images and then press space

![](https://i0.wp.com/antmedia.io/wp-content/uploads/2021/01/Screenshot-from-2021-01-27-18-22-50.png)

Note: After you found contours you can press s and then capture a new frame for the same camera pairs. Thus you can expand registration quality.

Step 9: Back to Step 7 until all camera pairs are registered

Result: You are going to get the transformation matrices for each camera in a similar way below.

`1.out`
`2.out`
`3.out`
`4.out`
`5.out`

Once the Transformation matrices of all cameras have been calculated, move these values into binaries/spaceport/TransDir.

Next Step: [Volumetric Capture](https://github.com/ant-media/Ant-Media-Server/wiki/Spaceport-Volumetric-Capture)