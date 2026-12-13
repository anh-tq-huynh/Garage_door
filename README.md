# Garage Door Controller

## Overview

The Garage Door Controller is an embedded systems project developed using C++ and the Raspberry Pi Pico SDK. The system controls a garage door using a stepper motor and provides both local and remote control functionality.

The project applies object-oriented programming (OOP) to organise the software into modular components. It also uses EEPROM to store system information, allowing the controller to recover its state after a power interruption.

The project was eventually tested on the test system, which includes the fan and actual sensors, while it was developed in the small-scaled system with simulated sensors. 

Test system

<img width="517" height="589" alt="image" src="https://github.com/user-attachments/assets/0e50ccf6-4e48-4366-a6c7-d4f9ed30daaf" />

Small-scaled simulated system
<img width="848" height="521" alt="image" src="https://github.com/user-attachments/assets/371f5bc0-cd28-4c9c-926d-01c210e39bbc" />



## Technologies

- **Programming language:** C++
- **Development framework:** Pico SDK
- **Programming paradigm:** Object-Oriented Programming (OOP)
- **Display:** OLED
- **Non-volatile memory:** EEPROM
- **Motor control:** Stepper motor
- **Communication:** MQTT

## Key Features

- Local garage door control.
- Remote control through MQTT.
- Stepper motor control for opening and closing the garage door.
- Limit switch integration to detect door positions.
- OLED display for system status and information.
- EEPROM storage to preserve the garage door state after power loss.
- State-based control to manage garage door operations.

## Implementation

The software is developed using C++ and object-oriented programming principles to separate system functionality into modular components.

The controller manages the garage door through different operating states, coordinating motor movements and limit switch inputs to control the door's position.

EEPROM is used to store relevant system information, enabling the controller to restore the previous door state after a power interruption. MQTT communication provides remote control functionality in addition to local operation.

<img width="449" height="580" alt="image" src="https://github.com/user-attachments/assets/27b79307-c889-4486-9c1b-00e769439df5" />
Software implementation diagram 

View [Project Documentation](https://github.com/anh-tq-huynh/Garage_door/blob/main/Garage_Door_Project_Documentation.pdf) for software implementation diagram in better quality and advanced features.


## What We Implemented

- Applying object-oriented programming principles in embedded C++ applications.
- Designing modular software for embedded systems.
- Implementing state-based control logic.
- Integrating and controlling hardware components.
- Working with EEPROM for non-volatile data storage.
- Implementing MQTT communication for remote device control.

## Contributors 
This project was developed collaboratively by:

- [Suzy Zhang](https://github.com/SuzyZhang-Dev) – Implementing stepper motor and limit switch control for garage door movement, and debugging the MQTT service.
- [Anh Huynh](https://github.com/anh-tq-huynh) – Implementing EEPROM-based state storage to retain the system's state, displaying door's state on OLED, developing initial MQTT service for remote control, and integrating state machine to control the system .

## Project Status

Developed as part of collaborative project in IoT & Embedded Systems studies at Metropolia University of Applied Sciences.
