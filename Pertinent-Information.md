# Team Information

|SI.No|Student Name|SRN|Roll No|Mobile No|
|-----|------------|---|-------|---------|
|1|Shrilaxmi Acharya|01fe21bcv006|105|8217301008|
|2|Sangeeta Melligeri|01fe21bcv022|121|6360449591|
|3|Melvin Tony|01fe21bar001|161|9880305783|
|4|Aditya Usulkar|01fe21bcv013|112|8088404751|


# Introduction

Agribot is a robot designed for agricultural purposes. It is designed to minimize the labor of farmers in addition to increasing the speed and accuracy of the work. It performs the elementary functions involved in farming i.e. ploughing the field, sowing of seeds and covering the seeds with soil. The robot is autonomous and provides the facility for optional switching of the ploughing system when required. PSoC (Programmable System on Chip) controller from Cypress Semiconductor, USA is used to control the robot.

# Water Sprinkler Robot

   Irrigation systems require large piping setups along with many sprinklers in order to achieve proper irrigation. It requires expensive piping as well as sprinkler costs along with high powered motors in order to drive water through such long pipes. Not everyone can afford such expensive sprinklers. There is always a chance of leakages that may cause an oversupply of water.
   To solve this problem we introduce water sprinkler robot which can be helpful to the farmers in irrigation and watering the crops in proper way and it also saves a lot of time. It sprays water evenly without causing any oversupply or undersupply of water which will save water and also helps the plants to grow well.

![](https://nevonprojects.com/wp-content/uploads/2019/12/plant-irrigation-water-sprinkler-robot-1080.jpg)

Fig 1.Water sprinkler robot

![](https://nevonprojects.com/wp-content/uploads/2019/08/Plant-Irrigation-Water-Sprinkler-Agriculture-Robot-bottom.jpg)

Fig 2.Robot model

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


# Seed Sowing Robot

Seed plantation is one of the most important and day-to-day job of the farmers. With the help of automation the work becomes easy and errorless. Robots small sized wheels performs well, the lightweight of the robots do not compact the soil.

![](https://nevonprojects.com/wp-content/uploads/2017/11/seed-sowing-robot.jpg)

Fig 1. Seed sowing robot

![](https://content.instructables.com/ORIG/FRJ/P20T/K612Z3Q3/FRJP20TK612Z3Q3.jpg?auto=webp&frame=1&crop=3:2&width=1001&fit=bounds&md=516dd851118c1dcf056301e8fd0e6ed9)

Fig 2. Robot model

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