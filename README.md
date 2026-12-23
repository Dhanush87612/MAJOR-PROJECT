CAN Based Intelligent Bus Accident Prevention and Automatic Braking System Using LPC2129

A CAN-based automotive safety system that detects obstacles, monitors vehicle speed, and automatically controls motor speed to reduce the risk of bus accidents. The project is implemented using three LPC2129 ARM7 microcontrollers, MCP2551 CAN transceivers, an HC-SR04 ultrasonic sensor, an MCP3204 ADC, a potentiometer, a 16×2 LCD, and a DC motor.

Table of Contents

1.  Project Overview 
2.  Introduction and Purpose
3.  Problem Statement and Existing System
4.  Proposed System
5.  Key Features and Main Functions
6.  Hardware Requirements
7.  Software Requirements 
8.  Circuit Diagram and Pin Configuration 
9.  Working Principle 
10. Communication Protocols 
11. System Block Diagram 
12. Applications 
13. Future Enhancements 
14. Project Demonstration 
15. Conclusion

---

1. Project Overview

This project implements an intelligent bus accident prevention and automatic braking system using CAN (Controller Area Network) communication.

The system consists of three Electronic Control Units (ECUs), each using an LPC2129 ARM7 microcontroller.

- ECU1 – Obstacle Detection: Uses an HC-SR04 ultrasonic sensor to detect obstacles and calculate the distance between the bus and the obstacle.
- ECU2 – Main Controller: Receives distance and speed information through CAN communication, processes the data and controls the DC motor using PWM.
- ECU3 – Speed Measurement: Uses a potentiometer and MCP3204 ADC to measure the speed-related input.

The three ECUs communicate through CAN using MCP2551 CAN transceivers.

Based on the detected obstacle distance, ECU2 adjusts the motor speed and displays the operating condition on a 16×2 LCD.

2. Introduction and Purpose

2.1 Introduction

Road accidents are a major concern in modern transportation. Delayed braking, driver inattention and insufficient distance between vehicles can increase the risk of accidents.

To improve vehicle safety, this project introduces an intelligent obstacle detection and automatic motor control system.

The system combines embedded technology, automotive communication protocols and sensor-based monitoring to identify obstacles and control motor speed.

The LPC2129 ARM7 microcontroller processes sensor information and performs the required control operations.

2.2 Purpose of the Project

The main purposes of this project are:

1. To detect obstacles in front of the bus.
2. To measure the distance between the bus and an obstacle.
3. To monitor the speed input.
4. To establish communication between multiple ECUs using CAN.
5. To automatically reduce motor speed when an obstacle is detected.
6. To stop the motor when an obstacle reaches a critical distance.
7. To improve vehicle safety through automatic control.

3. Problem Statement and Existing System

3.1 Problem Statement

In conventional transportation systems, drivers are responsible for identifying obstacles and applying brakes.

Human reaction delays, poor visibility and driver distractions can increase the possibility of accidents.

Therefore, an intelligent system is required to detect obstacles, monitor speed and automatically control motor operation based on the distance between the vehicle and the obstacle.

3.2 Existing System

In conventional vehicle systems:

- The driver manually identifies obstacles.
- Braking mainly depends on driver reaction.
- Basic warning systems provide visual or audio alerts.
- Automatic obstacle-based motor control may not be available.

Disadvantages

1. Human reaction delays.
2. Driver-dependent braking.
3. Limited automatic obstacle response.
4. Increased possibility of collisions.
5. Lack of integrated sensor-based monitoring in basic systems.

4. Proposed System

The proposed system uses three LPC2129-based ECUs connected through a CAN communication network.

ECU1 – Obstacle Detection

- Uses an HC-SR04 ultrasonic sensor.
- Detects obstacles in front of the vehicle.
- Measures obstacle distance.
- Calculates distance using echo pulse duration.
- Transmits distance information through CAN ID 0x100.

ECU2 – Main Controller

- Receives distance and speed information.
- Processes CAN messages.
- Selects the operating mode.
- Controls the DC motor using PWM.
- Displays distance, speed and operating status on the LCD.

ECU3 – Speed Measurement

- Uses a potentiometer for speed input.
- Uses MCP3204 ADC for analog-to-digital conversion.
- Communicates with the ADC through SPI.
- Transmits speed information through CAN ID 0x200.

5. Key Features and Main Functions

5.1 Main Functions

1. Ultrasonic obstacle detection.
2. Distance measurement.
3. Speed input measurement.
4. CAN-based communication between ECUs.
5. Automatic motor speed adjustment.
6. LCD-based system monitoring.
7. PWM-based motor control.

5.2 Special Features

- Three-ECU architecture.
- CAN-based automotive communication.
- Real-time obstacle detection.
- Automatic motor speed adjustment.
- SPI-based ADC interfacing.
- PWM-based motor control.
- Independent processing through multiple controllers.

5.3 Automation and Monitoring Capabilities

The main controller adjusts the motor speed command according to the detected obstacle distance.

Distance| Operating Mode| Motor Speed Command
≥ 100 cm| SAFE| 100%
60–99 cm| CAUTION| 75%
30–59 cm| ALERT| 55%
< 30 cm| BRAKE| 0%

The LCD displays the operating mode, obstacle distance and motor speed command.

6. Hardware Requirements

The following hardware components are used in the project.

S.No| Hardware Component| Purpose
1| LPC2129 ARM7 Microcontroller × 3| ECU controllers
2| MCP2551 CAN Transceiver × 3| CAN communication
3| HC-SR04 Ultrasonic Sensor| Obstacle detection
4| MCP3204 ADC| Analog-to-digital conversion
5| Potentiometer| Speed input
6| 16×2 LCD| Display information
7| DC Motor| Vehicle motor representation
8| Motor Driver| Motor speed control
9| Crystal Oscillator| Clock generation
10| Regulated Power Supply| Circuit power
11| Connecting Wires| Hardware connections
12| Supporting Components| Circuit interfacing

7. Software Requirements

The following software and development tools are used.

S.No| Software / Tool| Purpose
1| Embedded C| Programming language
2| Keil µVision IDE| Code development
3| LPC2129 Device Header| Register configuration
4| CAN Driver| CAN communication
5| SPI Driver| ADC communication
6| PWM Driver| Motor control
7| LCD Driver| LCD interfacing
8| UART Driver| Serial communication
9| Proteus| Circuit simulation
10| Flash Magic| Microcontroller programming

8. Circuit Diagram and Pin Configuration

The project contains three individual ECU circuits.

8.1 ECU1 – Ultrasonic Sensor Interfacing

The HC-SR04 ultrasonic sensor is connected to the LPC2129 microcontroller.

Sensor Pin| LPC2129 Pin| Function
TRIG| P0.4| Trigger signal
ECHO| P0.5| Echo signal
VCC| 5V| Power supply
GND| GND| Ground

The microcontroller generates a trigger pulse and measures the echo duration to calculate obstacle distance.

Distance Calculation:

Distance (cm) = Echo Time (µs) / 58

8.2 ECU2 – LCD and Motor Interfacing

ECU2 acts as the main controller.

LPC2129 Interface| Function
CAN| Receives distance and speed data
PWM5 – P0.21| Motor control output
LCD Data Pins| LCD data
LCD RS| Register select
LCD EN| Enable signal
UART0 TXD – P0.0| Serial transmission
UART0 RXD – P0.1| Serial reception

The main controller processes CAN messages and generates PWM signals to adjust the motor speed.

8.3 ECU3 – ADC and Potentiometer Interfacing

The potentiometer is connected to the MCP3204 ADC.

The ADC communicates with the LPC2129 through SPI.

LPC2129 Pin| SPI Signal
P0.4| SCK
P0.5| MISO
P0.6| MOSI
P0.7| Chip Select

The LPC2129 acts as the SPI master, while MCP3204 acts as the SPI slave.

Note: Verify all final pin assignments against the actual circuit and header files before hardware implementation. The sensor and ADC voltage levels must also be checked.

9. Working Principle

The project operates through the following sequence.

1. All three LPC2129 microcontrollers initialize their required peripherals.
2. ECU1 activates the HC-SR04 ultrasonic sensor.
3. The ultrasonic sensor detects obstacles and measures their distance.
4. ECU1 calculates the distance using the echo pulse duration.
5. ECU3 reads the potentiometer input through MCP3204 ADC.
6. The ADC converts the analog voltage into digital data through SPI communication.
7. ECU1 transmits distance information using CAN ID 0x100.
8. ECU3 transmits speed information using CAN ID 0x200.
9. ECU2 receives both CAN messages.
10. The main controller processes the received distance and speed information.
11. ECU2 compares the obstacle distance with predefined conditions.
12. The controller selects SAFE, CAUTION, ALERT or BRAKE mode.
13. PWM output is adjusted according to the selected operating mode.
14. The motor driver controls the DC motor.
15. The LCD displays distance, speed and operating condition.
16. The process continuously repeats to monitor obstacle conditions.

10. Communication Protocols

The project uses three major communication protocols.

10.1 CAN – Controller Area Network

CAN is a serial communication protocol widely used in automotive applications.

It enables communication between multiple Electronic Control Units.

In this project:

- CAN ID 0x100 – Obstacle distance information.
- CAN ID 0x200 – Speed information.

MCP2551 transceivers provide the physical-layer interface between the microcontrollers and the CAN bus.

10.2 SPI – Serial Peripheral Interface

SPI is a synchronous serial communication protocol.

It is used between the LPC2129 and MCP3204 ADC.

SPI uses four main signals:

1. SCK – Serial Clock.
2. MOSI – Master Out Slave In.
3. MISO – Master In Slave Out.
4. CS – Chip Select.

The LPC2129 acts as the SPI master and MCP3204 acts as the SPI slave.

10.3 UART – Universal Asynchronous Receiver Transmitter

UART is an asynchronous serial communication protocol.

UART0 is initialized in ECU2 and can be used for serial data transmission and debugging.

11. System Block Diagram

The complete system consists of three ECUs connected through CAN communication.

                 ECU1
          +------------------+
          |     LPC2129      |
          |                  |
          | HC-SR04 Sensor   |
          |                  |
          | Distance Data    |
          +--------+---------+
                   |
                   | CAN ID 0x100
                   |
             +-----v------+
             |            |
             |   CAN BUS  |
             |            |
             +-----+------+
                   |
                   |
                   v
          +------------------+
          |       ECU2       |
          |                  |
          |     LPC2129      |
          |                  |
          | Main Controller  |
          |                  |
          +----+---------+---+
               |         |
               |         |
               v         v
              LCD       PWM
                          |
                          v
                    Motor Driver
                          |
                          v
                       DC Motor


                 ECU3
          +------------------+
          |     LPC2129      |
          |                  |
          |  Potentiometer   |
          |       |          |
          |   MCP3204 ADC    |
          |       |          |
          |      SPI         |
          +--------+---------+
                   |
                   | CAN ID 0x200
                   |
                   +----------> CAN BUS

Signal Summary:

- ECU1 sends obstacle distance information through CAN.
- ECU3 sends speed information through CAN.
- ECU2 receives both messages.
- ECU2 processes the information and controls the motor.
- The LCD displays the operating condition.

12. Applications

The proposed system can be applied in:

1. Public transportation buses.
2. School buses.
3. Heavy commercial vehicles.
4. Industrial transportation vehicles.
5. Automated guided vehicles.
6. Smart transportation systems.
7. Automotive obstacle detection systems.
8. Embedded automotive research and development.

13. Future Enhancements

The project can be further improved by integrating additional technologies.

1. GPS Module: To identify the geographical location of the vehicle.
2. GSM Module: To send accident alerts and emergency notifications.
3. Camera Integration: To identify pedestrians and vehicles.
4. Real Speed Sensor: To measure actual wheel speed instead of using a potentiometer.
5. Electronic Braking Actuator: To implement physical braking.
6. Wireless Monitoring: To monitor vehicle conditions remotely.
7. Data Logging: To store obstacle distance, speed and braking events.
8. Advanced Driver Assistance: To improve vehicle safety and obstacle detection.
9. Fault Detection: To identify sensor and communication failures.

14. Project Demonstration

The project demonstration can be performed using the following steps.

1. Switch ON all three ECUs.
2. Show obstacle detection using the HC-SR04 ultrasonic sensor.
3. Display the measured obstacle distance.
4. Rotate the potentiometer to change the speed input.
5. Explain CAN communication between the three ECUs.
6. Show the received distance and speed information in ECU2.
7. Demonstrate automatic motor speed adjustment.
8. Move the obstacle closer to demonstrate CAUTION and ALERT modes.
9. Bring the obstacle within the critical distance to demonstrate BRAKE mode.
10. Show the LCD displaying the current operating condition.

Expected Demonstration Output

Obstacle Distance| Operating Mode| Motor Speed Command
120 cm| SAFE| 100%
80 cm| CAUTION| 75%
45 cm| ALERT| 55%
20 cm| BRAKE| 0%

15. Conclusion

The CAN Based Intelligent Bus Accident Prevention and Automatic Braking System using LPC2129 demonstrates an embedded automotive safety application using multiple Electronic Control Units.

The system integrates obstacle detection, speed measurement and automatic motor control through three LPC2129 ARM7 microcontrollers.

CAN communication enables data exchange between the ECUs, while SPI is used for ADC interfacing and PWM is used for motor speed control.

The system detects obstacles, processes distance and speed information, and automatically adjusts the motor speed according to predefined conditions.

The LCD provides information about obstacle distance, speed and operating mode.

This project provides practical experience in ARM7 microcontrollers, Embedded C programming, CAN communication, SPI, ADC, PWM, timers and automotive embedded systems.

The system can be further enhanced by integrating GPS, GSM, camera-based obstacle detection and an electronic braking actuator.

---

Repository Structure

A suggested repository layout is:

CAN-Based-Intelligent-Bus-Accident-Prevention/
│
├── README.md
│
├── ecu1.c
│
├── ecu2.c
│
├── ecu3.c
│
├── can2_init.h
│
├── delay.h
│
├── uart_header.h
│
└── all_lcd_header.h

Project Information

- Project Title: CAN Based Intelligent Bus Accident Prevention and Automatic Braking System Using LPC2129
- Microcontroller: LPC2129 ARM7
- Number of ECUs: 3
- CAN Transceiver: MCP2551
- Obstacle Sensor: HC-SR04 Ultrasonic Sensor
- ADC: MCP3204 (12-bit)
- Speed Input: Potentiometer
- Display: 16×2 LCD
- Motor: DC Motor
- Communication Protocols: CAN, SPI and UART
- Motor Control: PWM
- Programming Language: Embedded C
- IDE: Keil µVision
