# Multi-Function Arduino Robot

## Overview  
This project implements a multi-function robot using an Arduino platform. The robot supports three modes of operation:  
1. Obstacle avoidance using an ultrasonic sensor.  
2. Bluetooth control via a smartphone app.  
3. Voice control (via Bluetooth module + phone app).  
This is based on the tutorial from SriTu Hobby. :contentReference[oaicite:2]{index=2}

## Features  
- Autonomous obstacle avoidance: the robot will detect obstacles and steer accordingly. :contentReference[oaicite:3]{index=3}  
- Remote control via Bluetooth: forward/back/left/right/stop commands from a mobile app. :contentReference[oaicite:4]{index=4}  
- Voice control: voice commands are interpreted (via the Bluetooth module and mobile app) to control the robot. :contentReference[oaicite:5]{index=5}

## Hardware Components  
- Arduino Uno board ×1 :contentReference[oaicite:6]{index=6}  
- L293D motor driver shield ×1 :contentReference[oaicite:7]{index=7}  
- Ultrasonic distance sensor ×1 (for obstacle avoidance) :contentReference[oaicite:8]{index=8}  
- Bluetooth module ×1 (for mobile control) :contentReference[oaicite:9]{index=9}  
- Servo motor ×1 (for ultrasonic sensor scanning) :contentReference[oaicite:10]{index=10}  
- Gear motors ×4 with wheels ×4 (or suitable drive system) :contentReference[oaicite:11]{index=11}  
- Li-ion battery pack / battery holder ×1 (power supply) :contentReference[oaicite:12]{index=12}  
- Jumper wires, chassis (foam board or cardboard), and other mechanical parts. :contentReference[oaicite:13]{index=13}

## Software / Libraries  
- Arduino IDE (version whichever you used)  
- Libraries:  
  - `Servo.h` (for controlling the servo) :contentReference[oaicite:14]{index=14}  
  - `AFMotor.h` (Adafruit Motor Shield library, for motor control) :contentReference[oaicite:15]{index=15}  
- The project code includes three main functions (uncomment as needed):  
  - `Obstacle()` – for obstacle avoidance mode.  
  - `Bluetoothcontrol()` – for Bluetooth control mode.  
  - `voicecontrol()` – for voice control mode.  
  :contentReference[oaicite:16]{index=16}


   git clone https://github.com/yourusername/arduino-multi-function-robot.git

