# Smart Drainage Blockage Detection and Early Warning System

Team project built in a 24-hour hackathon (Fusion Hackathon, 2026).

## Problem
Blocked drains cause water overflow and flooding, and the blockage is usually noticed only after the damage is done.

## Solution
A prototype that monitors the water level in a drain and gives an early warning before it overflows.

## How it works
- An HC-SR04 ultrasonic sensor measures the water level.
- An Arduino UNO reads the sensor and decides the alert status.
- Status is shown with green, yellow and red LEDs, a buzzer and a 16x2 I2C LCD display.
- Live readings are streamed over USB serial to a web dashboard on a laptop.

## Components
- Arduino UNO
- HC-SR04 ultrasonic sensor
- Green, yellow and red LEDs
- Buzzer
- 16x2 I2C LCD display

## Team
Built by our first-year team at KPR Institute of Engineering and Technology, Coimbatore.
