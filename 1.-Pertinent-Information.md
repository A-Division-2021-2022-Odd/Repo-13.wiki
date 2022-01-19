# Team Information

|SI.No|Student Name|SRN|Roll No|Mobile No|
|-----|------------|---|-------|---------|
|1|Shrilaxmi Acharya|01fe21bcv006|105|8217301008|
|2|Sangeeta Melligeri|01fe21bcv022|121|6360449591|
|3|Melvin Tony|01fe21bar001|161|9880305783|
|4|Aditya Usulkar|01fe21bcv013|112|8088404751|


# Introduction

Agribot is a robot designed for agricultural purposes. It is designed to minimize the labor of farmers in addition to increasing the speed and accuracy of the work. It performs the elementary functions involved in farming i.e. ploughing the field, sowing of seeds and covering the seeds with soil. The robot is autonomous and provides the facility for optional switching of the ploughing system when required. PSoC (Programmable System on Chip) controller from Cypress Semiconductor, USA is used to control the robot.

# 1.1 Water Sprinkler Robot

   Irrigation systems require large piping setups along with many sprinklers in order to achieve proper irrigation. It requires expensive piping as well as sprinkler costs along with high powered motors in order to drive water through such long pipes. Not everyone can afford such expensive sprinklers. There is always a chance of leakages that may cause an oversupply of water.
   To solve this problem we introduce water sprinkler robot which can be helpful to the farmers in irrigation and watering the crops in proper way and it also saves a lot of time. It sprays water evenly without causing any oversupply or undersupply of water which will save water and also helps the plants to grow well.

![](https://nevonprojects.com/wp-content/uploads/2019/12/plant-irrigation-water-sprinkler-robot-1080.jpg)

Fig 1.Water sprinkler robot

![](https://nevonprojects.com/wp-content/uploads/2019/08/Plant-Irrigation-Water-Sprinkler-Agriculture-Robot-bottom.jpg)

Fig 2.Working model of the robot

## Function

   Water sprinkler robot moves through the field with a water tank that sprays water all over the field. The robot can be operated using two different modes, by using RF remote which will help to move the robot manually in which we can turn on sprinkler wirelessly whenever we want. Another mode is an autonomous mode in which robot will move automatically and it will detect obstacle using ultrasonic sensors. In this automatic plant watering system is being used by keeping the water pump on it. The robot is made by steel, it has motors with rough terrain wheel which can take full 360-degree rotation from both sides as it moves in front and backward direction.

## Components

* Wheels
* Pipes 
* Sprinkler 
* Electronic Circuit 
* Ultrasonic sensor 
* RF sensor
* Atmega controller 
* Motor driver 
* PCB
* Robotic Chassis
* Battery

## Mechanism

   Water tank moves throughout the field spraying water all over it. It is like a moving water tank that automatically moves all over the field spraying water through it. The robot can be equipped with geo fencing sensors so it will cover complete fields without needing any manual intervention. Initially the battery is connected with dc motor and a 4channel relay. This 4-channel relay used for forward, backward, right, left motion of rover.
### Sprinkler:
An irrigation sprinklers is a device used to irrigate the crops. Sprinkler irrigation is a method of supplying water in a controlled manner in a way similar to rainfall.
### Wheels:
Wheels help us to move the robot from one point to another.
### Pipes:
Water passes through pipes from the tank to the sprinkler.
### Electric circuit:
Robots have built-in electronic circuits that make decisions and responses. When they have a series of more complex electronic circuits, they can perform multiple functions such as moving, sensing and receiving, and sending information.
### Ultrasonic sensor:
Robot will move automatically and it will detect obstacle using ultrasonic sensors.
### RV sensor:
RV sensor will help to move the robot manually in which we can turn on sprinkler wirelessly whenever we want.
### Atmega controller:
Using Atmega 328 microcontroller, robot moves through the field with a water tank that sprays water all over the field. 
### Motor Driver:
The function of motor drivers is to take a low-current control signal and then turn it into a higher-current signal that can drive a motor.
### PCB:
A printed circuit board, or PCB, is used to mechanically support and electrically connect electronic components using conductive pathways, tracks or signal traces etched from copper sheets laminated onto a non-conductive substrate.
### Robotic chassis:
A chassis of a robot will carry the DC motors, batteries, electronics, mounting supports, and more.
### Battery
Battery is an important block because all the components require power supply to operate.

## Link
https://www.ijresm.com/Vol.3_2020/Vol3_Iss5_May20/IJRESM_V3_I5_19.pdf
S. M. Wange, Sanket Garudkar, Akshay Pendurkar, Prashant Roopdas,
Pranav Bhandari “Automatic Water Springler System,” International
Research Journal of Engineering and Technology, Volume 5, no. 6, June2018.
https://nevonprojects.com/plant-irrigation-water-sprinkler-robot/


# 1.2 Seed Sowing Robot

Seed plantation is one of the most important and day-to-day job of the farmers. With the help of automation the work becomes easy and errorless. Robots small sized wheels performs well, the lightweight of the robots do not compact the soil.

![](https://nevonprojects.com/wp-content/uploads/2017/11/seed-sowing-robot.jpg)

Fig 1. Seed sowing robot

![](https://content.instructables.com/ORIG/FRJ/P20T/K612Z3Q3/FRJP20TK612Z3Q3.jpg?auto=webp&frame=1&crop=3:2&width=1001&fit=bounds&md=516dd851118c1dcf056301e8fd0e6ed9)

Fig 2. Working model of the robot

## Function

Step 1. The LCD display asks for number of rotations the wheel
should move in straight and right path simultaneously.
Step 2. As the data is provided, the rotations of the wheels is sensed
by inductive proximity sensor.
Step 3. The main drive is given through 12v dc wiper motor which
is having low torque and higher RPM.
Step 4. The two spur gears rotates speed decreases and torque increases.
Step 5. Then the motion is transferred to shaft and finally wheels.
Step 6. As the wheels rotates the seed dropping disc also rotates
as it is attached with the shaft
Step 7. The plough are make furrows in the soil at the same time
the seeds are placed in the field.
Step 8. The distance between two seeds is calculated.
Step 9. In case any obstacle is detected in the defined path of the
robot IR sensor senses it and the robot pauses until path is cleared.

## Components

* Arduino Uno
*  Breadboard
* Servo motor
* Ultrasonic sensor
* DC motor with encoder 
* DC motos supports
* Motor driver
* Bluetooth device 
* Power source
* Connecting wires
* Tracking system 
* Funnel
* Relover
* Revolver frame
* Plough
* Racks gear support
* Dispenser case
* Base Case
* Screws and Nuts

## Mechanism

### Breadboard:
Thin plastic board used to hold electronic components.
### Servo motor: 
This is a closed-loop servomechanism that uses position feedback to control its motion and final position.
### Ultrasonic sensor : 
This is used to measure distance, It generates high frequency sound and calculate the time interval between the sending of signal and the receiving of echo.
### Encoder built in dc motor:
This is used to Drive the Tracks and connected to the gears through a coupling part.
### Motor driver : 
This is a dual H-Bridge motor driver which allows speed and direction control of two DC motors at the same time.
### Bluetooth device : 
Bluetooth module designed for wireless serial communication and it is paired to a master Bluetooth device such as PC, smart phones and tablet.
### Power supply :
This is used to run our robot.
### Connecting wires:
This is used to establish interaction between Adruino uno and all the electronic components included in our design.
### Dispenser casing: 
This casing is needed to hold the dispensing mechanism in place and equally adjust the positioning of the revolver, the servo motor and the funnel in the mounting process.
###  Base casing: 
This is used as embodiment for the tracking mechanism made of gears and motor.
### Screws and nuts:
For robustness and stability the entire body holds a total of 60 available screws and nuts.
### Funnel :
This is used as seed collector, it holds the seed and its inlet is directly connected to the inlet of the revolver
### Revolver : 
Located under the dispenser, it has two types of seeds holder a small and medium size holes. 
### Revolver frame:
This part ensures the seed are maintain in the revolver seed hold and dropped after prescribed angular rotation of the revolver.
### Plough : 
Located under the base casing, digs the exact in the soil before the seeds are dropped by the dispensing unit.
### Racks gear support: 
This parts hold the rotation axis of the tracks in other to insure steady rotation of the gears.

## Link
https://www.instructables.com/SEEDS-SOWING-ROBOT/
Swetha S , Shreeharsha G.H’’solar Operated Automatic Seed Sowing machine’’..International
Journal Of Advanced Agricultural Sciences And Technology 2015, Volume 4, Issue 1, pp. 67
– 71, Article ID Sci – 223 ISSN: 2320 – 026X 



# 1.3  Automated fruit harvesting robot

Automation and labor saving in agriculture have been required recently. However, mechanization and robots for growing fruits have not been advanced. This study proposes a method of detecting fruits and automated harvesting using a robot arm. A highly fast and accurate method with a Single Shot MultiBox Detector is used herein to detect the position of fruit, and a stereo camera is used to detect the three-dimensional position.


![fruit harvesting](https://media.springernature.com/full/springer-static/image/art%3A10.1186%2Fs40648-019-0141-2/MediaObjects/40648_2019_141_Fig14_HTML.jpg?as=webp)

Fig.1 Automated fruit harvesting robot


![afhr](https://media3.giphy.com/media/v4sOCVX9Dhsv6/giphy.gif)

Fig.2 Working Model of fruit harvesting robot


![afhr](https://media.springernature.com/full/springer-static/image/art%3A10.1186%2Fs40648-019-0141-2/MediaObjects/40648_2019_141_Fig2_HTML.png?as=webp)

Fig.3 Flow chart of automated fruit harvesting robot


## Function

The automatic harvesting of fruits by a robot involves 4 big fuctions: 
* Fruit detection and localization on trees using computer vision with a sensor
* Robot arm motion to the position of the detected fruit and fruit harvesting by the end effector without damaging target fruit and its tree
* The harvest time for each fruit is approximately 16 sec
* Detecting the fruit position and calculating the joint angle at that position will take approximately 2 sec

## Components

* Controllers
* Arms
* End Effector
* Drives
* Sensors
* Several screws and nuts 

## Mechanism

###  Controllers:
This is the brain of the robotic arm. It is the processor that holds the program that controls the entire robot. The program is created and fed into the controller by a technician, and depending on how advanced it may be, some processors like those on an EVS robot arm are autonomous. Once they are programmed, they handle the rest of the work on their own. Controllers can either be complex, like those found in heavy manufacturing, or they can be simple, like those found in joysticks.

###  Arms: 
These are the main sections of the robotic arm, and they take up the biggest space. A robotic arm is made up of three parts: a wrist, an elbow, and a shoulder. All these are designed as joints to allow some flexibility for the arm to move with freedom in any direction. It can go forward, backward, up, and down and it can even rotate and spin. Each of the three parts works in tandem with each other to ensure the machine is able to handle the tasks it was designed for.

###  End Effector: 
This is the part that resembles fingers, and in most cases, it comes in the form of two claws. It is the part of the robotic arm that takes care of the actual work by grabbing, pulling, lifting, and dropping. They open and close on command and can be very strong at times enough to lift very heavy loads bigger than the entire arm itself. End effectors have a high level of flexibility, and they can move in any direction and spin at the same time.

###  Drives: 
These are the motors that provide movement for every part of the robot arm. They are located in between the joints,, and they move independently of each other at varying speeds to propel the arm in any direction as dictated by the controller. They rely on belts to move parts as fast or as slow as needed.

###  Sensors: 
These are advanced parts of the robotic arm that are responsible for determining the space around the robot. Robotic sensors are able to detect if there’s an obstacle nearby and the information that they relay back to the controller is what allows the robotic arm to avoid collisions. This is how fast robotic arms are able to work alongside each other and people in close proximity without any accident occurring.


## Links

* https://robomechjournal.springeropen.com/articles/10.1186/s40648-019-0141-2 
  Author :- Onishi, Y., Yoshida, T., Kurita, H. et al. An automated fruit harvesting robot by using deep learning. Robomech J 6, 13 (2019).
* https://www.evsint.com/robotic-arm-mechanism/
* https://itstillworks.com/parts-robotic-arm-5913826.html


# 1.4 Crop weeding robot

 Crop weeding is a one of the most important job for farmers. with the help of robot we can do fast and easy. India is a country of rural. It has approximate 640,867 villages. Most of the villages are associated with agriculture. 57 % (50 – 60%) people are depending upon agriculture for their livelihood. Weed control is vital to agriculture, Because weeds decrease yield, increase production costs, interfere with harvest, and lower production quality. Weeds also impede irrigation water-flow, interfere with pesticide application, and harbour diseases organism. Weeding  robots are one answer to the problem of sustainability. The accuracy that they can provide can reduce the amount of chemicals used significantly, helping Australia move to a more organic farming style. 

![solar weeing robot](https://siamagazin.com/wp-content/uploads/2019/07/efwef-min-2.jpg)

Fig 1.Crop Weeding Robot

![working model of solar weeding robot](https://best-about.net/wp-content/uploads/2018/11/ecorobotix-diagram-1024x612.jpg)

Fig 2.Working model of the robot

![flow char](https://ars.els-cdn.com/content/image/1-s2.0-S0168169907001688-gr4.jpg)

Fig 3.Flow chart

## FUNTION OF SOLAR WEEDING ROBOT
  To overcome the pollution created by exhaust gases after the usage of diesel, solar weeding robot is proposed to replace the existing weeding technique. The machine utilizes solar energy for its operations and reduces the need of diesel, which contributes decrease in pollution and scarcity of diesel in remote area.

## COMPONENTS
* CAMERA
* Raspberry Pi 2 board
* L298 Motor driver
* IR SENSOR\ ULTRASONIC SENSOR
* DC Motor
* SOLAR PANEL 
* ROTAVATOR 
* POWER BUTTON
* Ultrsonic sensor
* SOLAR CELL

## MECHANISM OF SOLAR WEEDING ROBOT

 The solar weeding robot kit includes a solar power panel that collects solar heat energy into an electric energy drive motor, which drives the gears to make the machine run smoothly. Powered by the sun, no batteries. The S5s Security Robot is equipped with solar panels and is capable of performing continuous video monitoring without the use of external power grids.

### Camera:
 The camera should be effective in tracking predefined colors. It should also be easy for a user, to re-configure the camera for changing light Conditions or a new color to be tracked. The camera should have a descent window of view. while still having the ability to distinguish small color blobs. However, if the color to be tracked is green, boundary in the field of vision should be set to avoid recognizing corn instead of weeds.

### Ultra sound sensor:
  An ultrasound range finder is used to locate the distance from itself to the nearest obstacle. It woks by emitting a burst frequency of ultrasound and By measuring the time at which the echo pulse comes back.

### Solar panel: 
  Solar panels are those devices which are used to absorb the sun's rays and convert them into electricity or heat. Description: A solar panel is actually a collection of solar cells, which can be used to generate electricity through photovoltaic effect.

### Ultrasonic sensor:
   To detect obstacles in extreme conditions since the sensor is not affected by dust, moisture, and dirt. Also, an ultrasonic sensor can be used in a dark environment since the light does not affect an ultrasonic sensor's detection ability.

### DC Motor:
 DC motor converts direct current electrical energy into mechanical energy. At the most basic level, DC motors work well in robotics because they allow the robot to be battery powered, which offers great advantages for a variety of robotic applications, particularly mobile and collaborative robots

### Rotavator:
  Rotavator mainly used for seed bed preparation within one or two passes and is suitable in removing & mixing residual of maize, wheat, sugarcane etc., thereby, helps to improve soil health and save fuel, cost, time & energy as well.
 

# Link        

https://www.mcgill.ca/bioeng/files/bioeng/NicolasFrancoeurLeblond2006.pdf
www.robotshop.ca
Ting KC, Lin T, Davidson PC. Integrated urban controlled environment agriculture sys-tems. In: Kozai T, Fujiwara K, Runkle ES, editors. LED Lighting for Urban Agriculture. Singapore: Springer Singapore; 2016. pp. 19-36                                                                                                


 





