# Summer School Lab Session
# Software guide
# by R.Marín, J.V.Martí and D.Fornas

## 1.Introduction

The following tutorial will explain you the details to control this robot and dive in the Arduino-ROS-Android environment. You will be using a Ubuntu machine (choose CentOS in the GRUB screen) with user user and password qwerty. All the code you need is in this repository: https://github.com/davidfornas/mobman-summerschool-ros-pkg (this info is in the Wiki also). Follow these steps to download & compile the code:

    $cd ~/ros_workspace/src
    $git clone https://github.com/davidfornas/mobman-summerschool-ros-pkg.git
    $cd ..
    $catkin_make
    $source devel/setup.sh

If the file nonfree.hpp is not found (where SURF detector resides), which happens in 14.04+Indigo:

    $sudo add-apt-repository --yes ppa:xqms/opencv-nonfree
    $sudo apt-get update 
    $sudo apt-get install libopencv-nonfree-dev

These steps may have been already done in your computer.


2. Upload Arduino control code

This step should already have been done in your computer. Open the Arduino IDE, choose where to save the sketchbook (where the sources are). Then copy the VehicleControl folder from the repository to the sketchbook location. Here the main source file can be edited. Mainly only one of the sense5v() or sense12v() functions should be called, depending on your sonar model. After uploading the code, the Arduino shield can be monitored using the serial interface. 

3. Communication between the computer and the robot

In order to communicate both platforms, we will use a Bluetooth connection. The Bluetooth devices simulate a virtual serial port to send and receive commands. Then, these commands are translated to and from ROS messages. The following steps will pair the vehicle and the computer:

1.-Turn on ARDUINO and connect the Bluetooth dongle.
2.-To get the MAC use  -> $hcitool scan
3.-Pair your device with: $bluez-simple-agent hci0 <MAC>
4.-The system will ask for the device password, which is always ‘1234’.
5.-Release the port, if necessary  -> $sudo rfcomm release 0
6.- To generate /dev/rfcomm0  -> $sudo rfcomm bind 0 <MAC>
7.-To get permissions $sudo chmod 777 /dev/rfcomm0 

Then the vehicle can be tested using, for example $echo “SERVO+15+0” > /dev/rfcomm0  or $echo “WHEELS+110+110” > /dev/rfcomm0. For reference, here is the full software architecture:

4. ROS-Arduino Interface: vehicle_interface package

This package is used to communicate with the vehicle through Bluetooth and exposes its topics to ROS. In order to launch this node:

1. Edit vehicle_interface with $rosed vehicle_interface vehicle_interface.launch to edit rfcomm port  in <param name="device" value="/dev/rfcomm0" />. Wheel offsets can be modified to align with the zero position in <param name="rwheel_threshold" value="5" /> and <param name="lwheel_threshold" value="2" />. 
2. Launch ROSCORE with $roscore &
3. Finally $roslaunch vehicle_interface vehicle_interface.launch

The ArduinoSerial class on this package is used to send and receive text strings over the virtual serial port offered by the Bluetooth devices. This class is then used by  the ArduinoInterface class, which is in charge of publishing the data that comes from the Arduino in ROS topics and send the commands to the vehicle that come from other ROS nodes (as topics or services).

4.1 Published topics

The interface publishes in /sonar  a message of type Int32 with the sonar reading. It publishes the sonar servo state as well in /sonar_servo_state (type Int32). A sonar scan topic is also published but is described later.

4.2 Subscribed topics

This package subscribes to a the /wheels_cmd of type Int32MultiArray and sends the received values to the Arduino board (with a Wheels+left_speed+right_speed command). It also subscribes to the sonar servo command in /sonar_servo_cmd (Int32) to move the sonar to a desired position.

4.3 Services

The default code starts a ros service server advertising a “/sonar_scan_service” (of type  (vehicle_interface/sonarScan) which offers a simple interface to perform a sonar scan using the sonar sensor placed in the front of the vehicle and the servo that makes it rotate. This service can be called using the following command:

$ rosservice call /sonar_scan_service [startAngle] [angleIncr]

The start angle parameter defines the start point in degrees from the servo and the angle increment states the degrees between each measurement. The scan is performed counterclockwise using multiple sonar measurements in order to discard outliers and achieve a more precise result. As a consequence, the sonar scan may take a few minutes to perform. As a result, a LaserScan (type sensors_msgs/LaserScan) message will be returned as the service call response.

Furthermore there is a publishLaserScan method in the arduino_interface, that allows users to perform a sonar scan, and publish the result in the /sonar_scan topic programmatically. This topic output can be directly seen in rviz adding a LaserScan display and setting the world fixed frame to /sonar. Build the complete TF tree of the robot remains as interesting future improvement that can be done with measures from the CAD models, for example.

Task: check if the behaviour of your sonar with a sonar scan. If you are confident with this, you can test it in the maze.

NOTE: If the Sonar Scan service is called from command line, the sonar scan message will be printed in the terminal but will not be published so it can not be viewed with the RViz tool. If you want to do this edit interface.cpp to uncomment the line interface.publishLaserScan(10,10); and compile the packages with catkin_make in ~/ros_workspace. Remember to comment again this line and compile it when it has been tested because leaving it this way will prevent a good teleoperation of the vehicle.


5 Vehicle control (I): Teleoperation with vehicle_control package

This package contains the nodes that will be used to control the vehicle, manually or autonomously. The first part allows a manual control and consists of two Python scripts that allow to teleoperate the wheel servos (teleop.py) and the sonar servo (sonar_teleop.py). 

    Keyboard teleop: $rosrun vehicle_control teleop.py
    Sonar teleop: $rosrun vehicle_control sonar_teleop.py

Task: Test both programs and feel free to add new key bindings and possibilities to these programs. For example, you can allow new preprogrammed paths or try to turn a fixed amount of degrees (relative angular displacements can be further improved later with the use of the tablet IMU). Programming joystick teleop is also possible, ask us for a test joystick if you are willing to try.


6. Vehicle sensors and perception: Arduino and vehicle_perception package 

    The perception systems of the robot consists on the onboard sonar and all the sensor that can provide a device like a tablet. 

6.1 Android

All tablets have an App installed called ROS Sensors and Camera. Source files and the programming behind them are out of the scope of this session, but feel free to ask for details.

    As the application starts, the ROS_MASTER_URI must be provided. In the computer with ROS you are using, the ROS_IP and ROS_MASTER_URI environment variables must be properly set:
$export ROS_IP=x.x.x.x 
$export ROS_MASTER_URI=http://x.x.x.x:11311
(This variables can be set up in your .bashrc file in your home folder to avoid using this commands in every new shell)

1. Connect your mobile to IRSLab2-2.4GHz network, please ask us for the password.
2. Start ROS Core in your computer.
$export ROS_IP=machine_ip
$export ROS_MASTER_URI=http://machine_ip:11311
3. Start the app on the mobile, set the MASTER_URI (the same from above).
4. Click on Connect!
5. Use rviz to view the image or
$rosrun image_view image_view image:=/camera/image compressed

    Using the roscore terminal, we can get all the different topics published in the system, like the camera topic (/camera/image) and some sensors under the /android namespace. The most relevant during this part of the tutorial is /android/imu.


6.2 Vehicle_perception: SURF Features

This program uses a SURF Features matching algorithm to track an object, so the vehicle can then go towards it. It needs a rectangular template of the object to track. Then it obtains the key features of the template images and the images from the camera and matches both images. To start the detection follow the next steps:

1. While viewing the image with  $rosrun image_view image_view image:= /camera/image compressed, use right click to save an image of the object. Edit the image with GIMP or other image editor. Save it in vehicle_perception/resources/template.jpg .

2. Edit the launch file in repository/vehicle_perception/launch to match the template name of your newly created template file.

3 Start tracking with $roslaunch vehicle_perception vehicle_perception.launch .  This program will publish /error_x and /error_y (int32). Use rviz or $rosrun image_view image_view image:=/debug to check tracking status in /debug image topic or in the /status string topic ($rostopic echo /status). Restart the node if the circle is not consistently blue when the object is properly found. Sometimes if the first detection is bad the algorithm can not properly recover from it.



    Task: Test the above steps. If you want you can try to improve the algorithm output, using the corners of the image to obtain object orientation or to estimate its size.

6.3: Using IMU

    The vehicle_perception systems of a robot are very important. An interesting sensor provided by the onboard tablet is the IMU sensor, which is published in /android/imu. The orientation and acceleration measured by the sensor can be visualized with the rviz_imu_plugin. As an alternative, the program imu_to_tf is in charge of publishing the IMU rotation data into TF (as a transformation between /world and /imu). To visualize its, follow these steps:

1. Launch $rosrun vehicle_perception imu_to_tf
2. Open rviz $rosrun rviz rviz
3. Set world fixed frame id to /world
4. Add a TF viewer 

    To use rviz_imu_plugin:
    
    1. Install imu_tools: $sudo apt-get install ros-indigo-imu-tools
    2. Open rviz and Add an IMU display under the rviz_imu_plugin folder. There you can various visualization parameters and enable acceleration visualization.

    Task: Use the orientation provided by the IMU to make absolute angular rotations with the robot. The Python script can be modified to subscribe to TF or directly to the IMU topic. 

7 Vehicle control (II): Smarter controls

    The following additional sections cover some possibilities for the robot like searching an object or exploring a maze. These are two examples but the possibilities are also infinite. Try to make your own applications that use the robot sensors and actuators.

7.1 Object search with SURF Feature detector

    Using the feature matching algorithm and the template centroid, a simple object tracker can be implemented. To test our object search algorithm run it with $rosrun vehicle_control object_search

Task The algorithm is rather simple as it subscribes to the x_error topic and moves to center the object on the screen. You can improve it in various ways. For example, when the object is centered the robot could move forward to approach the object continuously.

7.3 The maze runner and beyond
    
The idea behind the sonar scan is not to use it in very interesting applications like SLAM because its resolution and speed is rather limited. Instead, we can use it to test where an obstacle or wall. 

Task: If the sonar on your vehicle is working properly, use the sonar scan to navigate the maze. Additionally, you can use the feature matching to find the locate in the maze. 

7.2 The robot gripper
    
Some robots have attached a small gripper that can be used to carry some objects. To use the gripper you need to follow this guide:

Modify the VehicleControl Arduino sketch uncommenting all the lines that refer to jaw_servo. The computers on the lab may have problem uploading Arduino code but we can provide a laptop to upload it.
Upload it to the Arduino board.
Test the gripper with $echo “OPEN+0+0” > /dev/rfcomm0 and $echo “CLOSE+0+0” > /dev/rfcomm0

Task: To properly operate the gripper you will need to develop the code in Arduino interface to send commands with the form of “OPEN+0+0” and “CLOSE+0+0” to the Arduino board. You will need as well to create a program analog to teleop.py to teleoprate the jaw. Autonomous grasping is a challenging skill, so we encourage you to try to implement it with this platform.

Here you can see a possible implementation (check arduino_interface.cpp and arduino_interface.h files) from other students:

https://github.com/davidfornas/mobman-summerschool-ros-pkg/compare/devel

APPENDIX: CUSTOM PROTOCOL

The communication over Bluetooth between the Arduino board and the computer uses text string to ask the robot for actuation or sensing. The commands are the following:
General command structure: COMMAND+FIRST_ARG+SECOND_ARG
Move WHEELS at given speed: WHEELS+LEFT_SPEED+RIGHT_SPEED
Move sonar SERVO to a position: SERVO+POSITION+0
Query sonar: SONAR+0+0
And the sonar will reply the sonar value.
Open/close gripper if the robot has it:
OPEN+0+0
CLOSE+0+0

NOTE: Continuous servos stop at 90, move forward at >90, move backward at <90. Position servos range from 0 to 180. Default is at 90.

APPENDIX: INTERESTING COMMANDS

Here is a list of some usefull commands:

View camera: $rosrun image_view image_view image:=/camera/image  compressed
Read sonar topic: $rostopic echo /sonar
Move sonar servo directly from Bluetooth:
$rostopic pub /sonar_servo_cmd std_msgs/Int32 120 -r 1





