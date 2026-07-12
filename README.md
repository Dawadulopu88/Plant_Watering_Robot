# Plant_Watering_Robot
Overview
An autonomous embedded systems robot that combines two functionalities: following a predefined path using infrared sensors, and monitoring/watering plants automatically based on real-time soil moisture readings.
Key Features

Autonomous line-following navigation using IR sensors
Real-time soil moisture detection
Automated watering triggered based on moisture threshold
Combines navigation + environmental sensing in a single embedded system

Tech Stack

Microcontroller: Arduino
Sensors: IR Sensors, Soil Moisture Sensor
Language: Embedded C

How It Works

IR sensors detect a marked path (usually a dark line on a light surface) and send signals to the Arduino.
The Arduino processes sensor input and adjusts motor movement to stay on the path.
The soil moisture sensor continuously monitors moisture levels.
When moisture drops below a set threshold, the watering mechanism (pump/valve) is triggered automatically.
