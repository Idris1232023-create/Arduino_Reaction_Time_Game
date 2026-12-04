# Arduino Reaction Time Game

## Project Overview
An Arduino-based Reaction Time Game developed and simulated using Wokwi. The game tests how quickly a player can react to an LED signal by pressing a push button.

The system uses an LCD display to show reaction times and final results, while a buzzer provides sound feedback.

## Features
- LED signal to indicate when the player should react.
- Push button to measure reaction time.
- 16×2 I2C LCD to display results.
- Buzzer for sound feedback.
- False-start detection.
- Calculates average reaction time.
- Records the best reaction time.
- Three game rounds.

## Components
- Arduino Uno
- 16×2 I2C LCD
- LED
- Push button
- Buzzer
- Resistor
- Breadboard and jumper wires

## Pin Connections

| Component | Arduino Pin |
|---|---|
| Push Button | D2 |
| LED | D8 |
| Buzzer | D7 |
| LCD SDA | A4 |
| LCD SCL | A5 |
| LCD VCC | 5V |
| LCD GND | GND |

## Software and Tools
- Arduino C++
- Wokwi Simulator
- LiquidCrystal_I2C Library
- GitHub

## Project Files
- `sketch.ino` – Arduino source code.
- `diagram.json` – Circuit design and connections.
- `libraries.txt` – Required libraries.
- `wokwi-project.txt` – Wokwi project information.

## How It Works
1. The game starts and waits for the player.
2. The player waits for the LED to turn on.
3. When the LED turns on, the player presses the button as quickly as possible.
4. The Arduino calculates the reaction time in milliseconds.
5. The game repeats for three rounds.
6. The LCD displays the average and best reaction times.

## Simulation
The project was developed and tested using the Wokwi online simulator.

## Author
Idris Jibril

## Project Type
Personal Electronics and Embedded Systems Project.
