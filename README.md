CAN Based Intelligent Bus Accident Prevention and Automatic Braking System Using LPC2129
A CAN-based automotive safety system that detects obstacles, monitors vehicle speed, and automatically controls motor speed to reduce the risk of bus accidents. The project uses three LPC2129 ARM7 microcontrollers, MCP2551 CAN transceivers, an HC-SR04 ultrasonic sensor, an MCP3204 ADC, a potentiometer, an LCD and a DC motor.

Table of Contents
Project Overview
Introduction and Purpose
Problem Statement and Existing System
Proposed System
Key Features and Main Functions
Hardware Requirements
Software Requirements
Circuit Diagram and Pin Configuration
Working Principle
Communication Protocols
System Block Diagram
Applications
Future Enhancements
Project Demonstration and Conclusion

1. Project Overview
This project implements an intelligent bus accident prevention and automatic braking system using CAN (Controller Area Network) communication.
The system consists of three Electronic Control Units (ECUs), each using an LPC2129 ARM7 microcontroller.
ECU1 – Obstacle Detection: Detects obstacles using an HC-SR04 ultrasonic sensor and measures the distance between the bus and the obstacle.
ECU2 – Main Controller: Receives distance and speed information through CAN communication, processes the data and controls the DC motor using PWM.
ECU3 – Speed Measurement: Measures speed input using a potentiometer connected through an MCP3204 ADC.
The three ECUs communicate through CAN using MCP2551 CAN transceivers.
Based on the obstacle distance, ECU2 automatically adjusts the motor speed and displays the operating condition on a 16×2 LCD.
2. Introduction and Purpose


2.1 Introduction
Road accidents are one of the major challenges in modern transportation. Delayed braking, driver inattention and insufficient distance between vehicles can lead to serious accidents.
To improve vehicle safety, this project introduces an intelligent obstacle detection and automatic motor control system.
The system combines embedded technology, automotive communication protocols and sensor-based monitoring to identify obstacles and control vehicle speed.
The LPC2129 ARM7 microcontroller is used to process sensor information and perform control operations.
2.2 Purpose of the Project
The main objectives are:
To detect obstacles in front of the bus.
To measure the distance between the bus and obstacles.
To monitor the speed input.
To establish communication between multiple ECUs using CAN.
To automatically reduce motor speed when obstacles are detected.
To stop the motor when the obstacle reaches a critical distance.
To improve vehicle safety through automatic control.
3. Problem Statement and Existing System
3.1 Problem Statement
In conventional transportation systems, drivers are responsible for identifying obstacles and applying brakes.
Human reaction delays, poor visibility and driver distractions can increase the possibility of accidents.
Therefore, an intelligent system is required to detect obstacles, monitor vehicle speed and automatically control motor operation based on the distance between the vehicle and the obstacle.
3.2 Existing System
In conventional vehicle systems:
The driver manually identifies obstacles.
Braking mainly depends on driver reaction.
Basic warning systems provide alerts.
Automatic obstacle-based motor control may not be available.
Disadvantages
Human reaction delay.
Driver-dependent braking.
Limited automatic obstacle response.
Increased possibility of collisions.
4. Proposed System
The proposed system uses three LPC2129-based ECUs connected through a CAN communication network.
ECU1 – Obstacle Detection
Uses an HC-SR04 ultrasonic sensor.
Detects obstacles.
Measures distance.
Transmits distance information through CAN.
ECU2 – Main Controller
Receives distance and speed information.
Processes CAN messages.
Selects the operating mode.
Controls the DC motor using PWM.
Displays information on the LCD.
ECU3 – Speed Measurement
Uses a potentiometer for speed input.
Uses MCP3204 ADC for analog-to-digital conversion.
Communicates with the ADC through SPI.
Transmits speed information through CAN.
5. Key Features and Main Functions
5.1 Main Functions
Ultrasonic obstacle detection.
Distance measurement.
Speed input measurement.
CAN-based ECU communication.
Automatic motor speed control.
LCD-based monitoring.
5.2 Special Features
Three-ECU architecture.
Automotive CAN communication.
Real-time obstacle detection.
Automatic speed adjustment.
SPI-based ADC interfacing.
PWM-based motor control.
5.3 Automation and Monitoring
The system changes the motor speed command according to obstacle distance.
Distance
Operating Mode
Motor Speed Command
≥ 100 cm
SAFE
100%
60–99 cm
CAUTION
75%
30–59 cm
ALERT
55%
< 30 cm
BRAKE
0%
6. Hardware Requirements
S.No
Component
Purpose
1
LPC2129 ARM7 × 3
Main ECU controllers
2
MCP2551 CAN Transceiver × 3
CAN communication interface
3
HC-SR04 Ultrasonic Sensor
Obstacle detection
4
MCP3204 ADC
Analog-to-digital conversion
5
Potentiometer
Speed input
6
DC Motor
Vehicle motor representation
7
Motor Driver
Motor control
8
16×2 LCD
Display information
9
Crystal Oscillator
Clock generation
10
Power Supply
Circuit power
11
Connecting Wires
Hardware connections
7. Software Requirements
S.No
Software / Tool
Purpose
1
Embedded C
Programming language
2
Keil µVision
Code development
3
Proteus
Circuit simulation
4
Flash Magic
Microcontroller programming
5
LPC2129 Header Files
Register configuration
6
CAN Driver
CAN communication
7
SPI Driver
ADC communication
8
LCD Driver
LCD interfacing
9
UART Driver
Serial communication
8. Circuit Diagram and Pin Configuration
8.1 ECU1 – Ultrasonic Sensor Interfacing
The HC-SR04 ultrasonic sensor is connected to the LPC2129.
Sensor Pin
LPC2129 Pin
Function
TRIG
P0.4
Trigger signal
ECHO
P0.5
Echo signal
VCC
5V
Power supply
GND
GND
Ground
The microcontroller generates a trigger pulse and measures the echo duration to calculate the obstacle distance.
8.2 ECU2 – LCD and Motor Interfacing
ECU2 acts as the main controller.
It receives CAN messages and controls the motor using PWM.
Main interfaces:
CAN – Receives distance and speed information.
PWM5 – Motor speed control.
LCD – Displays operating information.
UART0 – Serial communication.
8.3 ECU3 – ADC and Potentiometer Interfacing
The potentiometer is connected to the MCP3204 ADC.
The ADC communicates with LPC2129 through SPI.
LPC2129 Pin
SPI Function
P0.4
SCK
P0.5
MISO
P0.6
MOSI
P0.7
Chip Select
Note: These pin assignments are based on the available project information. Confirm the final LCD, CAN and motor connections using the complete circuit and header files.
9. Working Principle
The system operates through the following steps.
Step 1 – System Initialization
All three LPC2129 microcontrollers initialize their required peripherals, including CAN, timers, SPI, PWM, LCD and UART.
Step 2 – Obstacle Detection
ECU1 activates the HC-SR04 ultrasonic sensor and calculates the obstacle distance.
Step 3 – Speed Measurement
ECU3 reads the potentiometer input through the MCP3204 ADC.
Step 4 – CAN Communication
ECU1 transmits distance information using CAN ID 0x100.
ECU3 transmits speed information using CAN ID 0x200.
Step 5 – Data Processing
ECU2 receives both messages and processes the information.
Step 6 – Decision Making
The controller compares the obstacle distance with predefined distance conditions.
Step 7 – Automatic Motor Control
ECU2 adjusts the PWM output according to the selected operating mode.
Step 8 – LCD Display
The LCD displays the distance, speed and operating condition.
10. Communication Protocols
The project uses three major communication protocols.
10.1 CAN – Controller Area Network
CAN is a serial communication protocol widely used in automotive applications.
It enables communication between multiple ECUs.
Our project uses:
CAN ID 0x100 – Distance information.
CAN ID 0x200 – Speed information.
10.2 SPI – Serial Peripheral Interface
SPI is a synchronous serial communication protocol.
It is used between LPC2129 and MCP3204 ADC.
The four SPI signals are:
SCK – Serial Clock.
MOSI – Master Out Slave In.
MISO – Master In Slave Out.
CS – Chip Select.
10.3 UART – Universal Asynchronous Receiver Transmitter
UART is an asynchronous serial communication protocol.
It is initialized in ECU2 and can be used for serial data transmission and monitoring.
11. System Block Diagram
12. Applications
Public transportation buses.
School buses.
Heavy commercial vehicles.
Industrial transportation.
Automated guided vehicles.
Smart transportation systems.
Automotive safety systems.
Embedded automotive research.
13. Future Enhancements
The system can be enhanced by integrating additional technologies.
GPS Module: To identify the vehicle's location.
GSM Module: To send accident alerts.
Camera Integration: To identify pedestrians and vehicles.
Real Speed Sensor: To measure actual wheel speed.
Electronic Braking Actuator: To implement physical braking.
Wireless Monitoring: To monitor vehicle conditions remotely.
Data Logging: To store vehicle speed and obstacle information.
Advanced Driver Assistance: To improve vehicle safety.
14. Project Demonstration and Conclusion
14.1 Project Demonstration
The project demonstration can be performed in the following sequence.
Switch ON all three ECUs.
Show the ultrasonic sensor detecting an obstacle.
Display the measured distance.
Rotate the potentiometer to change the speed input.
Explain CAN communication between the ECUs.
Show the LCD displaying the operating mode.
Move the obstacle closer and demonstrate automatic motor speed reduction.
Bring the obstacle within the critical distance and demonstrate the motor stop command.
Expected Demonstration Output
Distance
Mode
Motor Command
120 cm
SAFE
100%
80 cm
CAUTION
75%
45 cm
ALERT
55%
20 cm
BRAKE
0%
14.2 Conclusion
The CAN Based Intelligent Bus Accident Prevention and Automatic Braking System using LPC2129 demonstrates the implementation of an embedded automotive safety application.
The system integrates three independent ECUs to perform obstacle detection, speed measurement and motor control.
CAN communication enables data exchange between the ECUs, while SPI is used for ADC interfacing and PWM is used for motor speed control.
The system automatically adjusts the motor speed based on obstacle distance and displays the operating condition on an LCD.
