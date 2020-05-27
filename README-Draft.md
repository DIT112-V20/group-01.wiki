[1. Project Overview](https://github.com/DIT112-V20/group-01#1)

[6. Team](https://github.com/DIT112-V20/group-01/wiki/README-Draft#team)

# **Project Overview**
## What is the idea of our project?
Our main idea of the project is a car with capabilities of autonomously driving and detecting obstacles around.
Additionally the car can be manually controlled by users. The project also relates to development of an Android application that allows the users to control and interact with the car.

## Why will we make it?
Our aim with the project is to simulate a real world driving experience, and introduce users to some aspects of self-driving cars.

## How are we going to make it?
We're working on two platforms, an Arduino car and a mobile application.
For the Arduino car, we are going to create an Arduino sketch that holds the car's functions, and for the mobile application we are using Android Studio to create a simple UI.
The communication between the car and the application will be easily done through Google Firebase. Using a Real-time Database, if any changes occur to one of the platforms, the other will be notified of these changes using API's provided by the database. 

# Features
## Obstacle Avoidance
This insures the car does not hit any obstacles when it's in Autonomous Driving mode. Using the LIDAR sensor, the car will detect objects from a good distance, giving it enough time to decrease speed until it fully-stops to avoid hitting them.
## Manual Control
Using the mobile application, the user will be able to manually control the speed and the direction of the car.
In the manual control screen, there are four direction buttons (Forward, backward, right, left), when the user presses one of them the car starts moving in that direction and stops when the button is released. And there's a speed SeekBar that allows the user to increase/decease the speed of the car.
## Autonomous Driving
Using the mobile application, the user will have the choice to activate the Autonomous Driving mode.
In the autonomous driving screen, when the user presses the "on" button, the car starts moving  forward until it detects an obstacle, it will  then stop, change its direction, and keep moving until the user presses the "off" button.
## Displaying Covered Distance 
In Autonomous Driving mode, once the car stops, the application will display to the users the distance driven by the car. 

# Resources
## Software 
**Arduino IDE:** used to implement the logic to the car's functions.

**Android Studio:** used to develop the application as an interface between the user and and the car.
## Hardware
* Android phone
* Smart car
* 1x Micro LiDAR sensor
* 2x Odometers
* Microcontroller

# Installation
## Import the code
Download the [package](https://github.com/DIT112-V20/group-01/archive/master.zip) from our Github page.
## Setup the car
* Download [Arduino IDE](https://www.arduino.cc/en/main/software)
* Install the following libraries: [SmartCar shield library](https://www.arduinolibraries.info/libraries/smartcar-shield), [Firebase library](https://www.arduinolibraries.info/libraries/firebase-esp32-client), [Distance sensor library](https://www.arduinolibraries.info/libraries/vl53-l0-x)
* Compile the [Arduino sketch](https://github.com/DIT112-V20/group-01/blob/master/manualCon/manualCon.ino) Using Arduino IDE.
## Setup the app
* Download [Android Studio IDE](https://developer.android.com/studio)
* Upload the application on your device using [Andriod Studio](https://developer.android.com/training/basics/firstapp/running-app)

# User Manual

# Team
* Karam Khatib guskarkh@student.gu.se
* Kareem Abdeldayem gusabdka@student.gu.se
* Luai Obaid gusalklu@student.gu.se
* Mohammad Nablo gusnabmo@student.gu.se
* Rodan Uca gusucaro@student.gu.se