# 4-Way Traffic Light Control System Using PLC

## Project Overview

This project involves the design and development of a **Four-Way Traffic Light Control System** using PLC programming in CODESYS V3.5.

The system controls traffic signals at a four-way intersection using sequential timing logic implemented entirely in Ladder Diagram (LD). Each direction follows a coordinated traffic light sequence to manage vehicle movement.

The project also includes a graphical visualization interface that allows users to monitor the traffic signals and operate the system through Start, Stop, and Reset controls.

## Project Objectives

- Develop a four-way traffic signal control system using PLC programming.
- Implement sequential control using Ladder Diagram logic.
- Configure timer-based operations for automatic signal transitions.
- Coordinate traffic signals across four directions.
- Develop a graphical HMI visualization for monitoring and control.
- Simulate and verify the programmed traffic signal sequence.

## Software and Technologies Used

| Component | Technology |
|---|---|
| PLC Programming Software | CODESYS V3.5 |
| Programming Language | Ladder Diagram (LD) |
| PLC Runtime | CODESYS Control Win V3 |
| Timer Function | TON (On-Delay Timer) |
| Visualization | CODESYS Visualization |
| Simulation | CODESYS Runtime Simulation |

## System Description

The system consists of four traffic signal directions:

- Signal A
- Signal B
- Signal C
- Signal D

Each direction contains three signal indicators:

- Green
- Yellow
- Red

The PLC controls the transition between traffic signals using sequential timer-based logic.

The system includes:

1. **Start:** Initiates the automatic traffic light sequence.
2. **Stop:** Stops the operating sequence.
3. **Reset:** Resets the control sequence.
4. **Timer-Based Control:** Uses TON timer blocks to manage signal transition intervals.
5. **Signal Interlocking:** Uses ladder logic conditions to coordinate signal states.
6. **HMI Visualization:** Displays the traffic signal conditions through a graphical intersection layout.

## Ladder Logic Implementation

The entire control program is developed using Ladder Diagram programming.

The main programming elements include:

- Normally Open (NO) contacts.
- Normally Closed (NC) contacts.
- Output coils.
- TON timer function blocks.
- Internal memory variables.
- Sequential control logic.
- Start/Stop/Reset control logic.

## HMI Visualization

A graphical traffic intersection was developed using CODESYS Visualization.

The interface includes:

- Four-way road intersection layout.
- Traffic signal indicators for all four directions.
- Start button.
- Stop button.
- Reset button.
- Visual indication of traffic signal states.

## Project Screenshots

### 1. PLC Ladder Logic

![PLC Ladder Logic](https://github.com/barathvaj-kv/Traffic-Light-Control/blob/377d3f7796f27b56b464e736076f3b534d569d37/Ladder%20logic/ladder%20logic.jpg)

### 2. HMI Visualization

![Traffic Light HMI]([images/traffic-light-hmi.png](https://github.com/barathvaj-kv/Traffic-Light-Control/blob/377d3f7796f27b56b464e736076f3b534d569d37/Visualization/Traffic%20signal%20visualization.png))

## Learning Outcomes

Through this project, I gained practical experience in:

- PLC programming using Ladder Diagram.
- Implementing sequential control systems.
- Working with TON timer function blocks.
- Developing interlocking logic.
- Configuring CODESYS runtime and simulation.
- Designing HMI visualization interfaces.
- Understanding industrial automation control concepts.

## Future Improvements

- Implement pedestrian crossing functionality.
- Add vehicle detection using simulated sensors.
- Implement emergency vehicle priority.
- Introduce adjustable signal timing through HMI.
- Add fault monitoring and diagnostic indicators.


**Tools:** CODESYS V3.5 | Ladder Diagram | PLC Simulation | HMI Visualization
