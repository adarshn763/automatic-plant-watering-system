
# Automatic Plant Watering System

## Project Overview
An Arduino-based soil moisture monitoring system that detects the moisture level in soil and provides visual and sound alerts using LEDs and a buzzer.

## Components Required
- Arduino UNO
- Soil Moisture Sensor
- Red LED
- Yellow LED
- Green LED
- 3 x 220 Ohm Resistors
- Buzzer
- Breadboard
- Jumper Wires

## Pin Connections

| Component | Arduino Pin |
|---|---|
| Soil Sensor AO | A0 |
| Soil Sensor VCC | 5V |
| Soil Sensor GND | GND |
| Green LED | D6 |
| Yellow LED | D4 |
| Red LED | D3 |
| Buzzer | D8 |

## Working Conditions

| Soil Condition | LED | Buzzer |
|---|---|---|
| Dry (Above 700) | Red | ON |
| Medium (401-700) | Yellow | OFF |
| Wet (0-400) | Green | OFF |

## Circuit Diagram

![Circuit Diagram](automatic%20plant%20watering%20system.png)

## Source Code
The Arduino source code is available in:
`automatic_plant_watering.ino`

## Features
- Monitors soil moisture levels.
- Provides three-level LED indication.
- Activates buzzer when soil is dry.
- Reads sensor data every 1 second.

## Tools Used
- Tinkercad Circuits
- Arduino UNO
- GitHub

## Author
Adarsh N Poojary
