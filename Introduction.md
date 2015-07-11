Summer School Lab Session
Software guide

1.Introduction

The following tutorial will explain you the details to control this robot and dive in the Arduino-ROS-Android environment. You will be using a Ubuntu machine (choose CentOS in the GRUB screen) with user user and password qwerty. All the code you need is in this repository: https://github.com/davidfornas/mobman-summerschool-ros-pkg (this info is in the Wiki also). Follow this steps to download & compile:

    $cd ~/ros_workspace/src
    $git clone https://github.com/davidfornas/mobman-summerschool-ros-pkg.git
    $cd ..
    $catkin_make
    $source devel/setup.sh

If nonfree.hpp is not found (where SURF detector resides), which happens in 14.04+Indigo:

    $sudo add-apt-repository --yes ppa:xqms/opencv-nonfree
    $sudo apt-get update 
    $sudo apt-get install libopencv-nonfree-dev

This steps may be already done in your computer.


2. Upload Arduino control code

Open the Arduino IDE, then create a new file with the .ino file in the Arduino folder of the cloned repository. Only the sense5v() or sense12v() should be called depending on your sonar model. Upload the code, then you can monitor by serial if you want.

The code explained

3. Communication between the computer and the robot

To communicate both platform the Bluetooth is used. This devices simulates a virtual serial port, to send and receive commands that are then translated into and from ROS messages. Steps to pair the vehicle and the computer are the following:

1.-Turn on ARDUINO and connect BT Dongle.
2.-To get the MAC use  -> $hcitool scan
3.- To generate /dev/rfcomm0  -> $sudo rfcomm bind 0 <MAC>
4.-The system will ask for the device password, which is always ‘1234’.
5.-To release later, if needed -> $sudo rfcomm release 0 <MAC>
6.-To get permissions $sudo chmod 777 /dev/rfcomm0 

Then the vehicle can be tested using, for example $echo “SERVO+15+0” > /dev/rfcomm0 .
Here Is the full software architecture:

4. ROS Interface: vehicle_interface package

This package is used to communicate to the vehicle through BT and expose its topics to ROS. To launch this node:

1. Edit vehicle_interface with $rosed vehicle_interface vehicle_interface.launch 
to edit rfcomm port  in <param name="device" value="/dev/rfcomm0" />
2. Launch ROSCORE with $roscore &
3. Finally $roslaunch vehicle_interface vehicle_interface.launch

This package contains the ArduinoSerial class that uses the virtual serial port as well as ArduinoInterface, which is in charge of publish the data that comes from the Arduino and send the commands to the vehicle that come from other ROS nodes.

4.1 Published topics
Poner la lista de topics aqui:

Sonar: /sonar (Int32)
Sonar servo status: /sonar_servo_state (Int32)

4.2 Subscribed topics
Wheel servos command: /wheels_cmd (Int32MultiArray)
Sonar servo command: /sonar_servo_cmd (Int32)

Sonar scan measurement: /sonar_scan (LaserScan)
4.3 Services
Perform sonar scan service: /sonar_scan_service (vehicle_interface/sonarScan)

The default code starts a ros service server advertising a “sonar_scan_service” which offers a simple interface to perform a sonar scan using the sonar sensor placed in the front of the vehicle and the servo that makes it rotate.

This service can be called using the following command:

$ rosservice call /sonar_scan_service    [startAngle] [angleIncr]

The start angle parameter defines the start point in degrees from the servo and the angle increment states the degrees between each measurement. The scan is performed counterclockwise using multiple sonar measurements in order to discard outliers and achieve a more precise result. As a consequence the sonar scan may take a few minutes to perform. As a result a LaserScan message will be returned as the service call response.

Furthermore there is a publishLaserScan method in the arduino_interface, that allows users to perform a sonar scan, and publish the result in the /sonar_scan topic. This topic output can be directly seen in rviz adding a LaserScan display and setting the world fixed frame to /sonar.


5 Vehicle control (I): Teleoperation with vehicle_control package

tenemos:
1 TELEOPERATION
    Keyboard teleop: $rosrun vehicle_control teleop.py
    Sonar teleop: $rosrun vehicle_control sonar_teleop.py




6. Vehicle sensors and perception: Arduino and vehicle_perception package 

sdfdf

6.1 Android
en el bashrc la ROS_IP y ROS_MASTER_URI se han de adaptar a cada caso



6.2 Vehicle_perception: SURF Features
contiene el modulo de deteccion de SURF Features

Pasos para ver la cámara desde el PC:

1 Install ROS All Sensors Driver in your mobile phone, in case you don’t want to buy it we provide an account (xxxx@gmail.com, pass: qwerty) 
2 Connect your mobile to IRSLab2-2.4GHz network.
3 Start ROS Core in your machine (export ROS_IP=machine_ip; export ROS_MASTER_URI=http://machine_ip:11311
4 Start APP, set MASTER URI the same from above. Set robot name if wanted and Camera or All sensors (IMU, pressure,etc). Connect!
5 Use rviz to view the image or $rosrun image_view image_view image:=/robot_name/camera/image  compressed 
6 Use right click to save an image of the object to template. Cut it with GIMP, for example. Save it in vehicle_perception/resources/template.jpg .
7 Start tracking with $roslaunch vehicle_perception vehicle_perception.launch Will publish /error_x and /error_y (int32). Use rviz or  $rosrun image_view image_view to check tracking status in /error image topic. Restart if the circle is not consistently blue when the object is properly found.
8 Edit vehicle_control/src/object_search.cpp node, which is used with $rosrun vehicle_control object search



    Other sensors could be used, like IMU. Robot orientation can be published in TF with...

necesita una template en el directorio resources

6.3: Using IMU
sds

7 Vehicle control (II): Smarter controls

7.1 Object search with SURF Feature detector
 
$rosrun vehicle_control object_search3.-el programa que conduce hacia el objeto
7.2 The maze runner and beyond
    $rosrun vehicle_control maze_navigation

2.-programa sonar_laberinto (TODO) utilizando el barrido sonar generado antes…  (TODO) visualizar en rviz estaría bien 
    

APPENDIX: INTERESTING COMMANDS

ver la cámara: $rosrun image_view, etc…
ver lectura del sonar: $rostopic echo /sonar
CHECK SONAR SERVOS
rostopic pub /sonar_servo_cmd std_msgs/Int32 120 -r 1





