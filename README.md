# 🚦 4-Way Traffic Signal Control System using CODESYS

## Project Overview

This project implements an automated four-way traffic signal control system using **CODESYS V3.5** and **Ladder Diagram (LD) programming**.

The system simulates a four-way road intersection where traffic signals operate sequentially across four directions (A, B, C and D).

The control system uses cascaded ON-delay (TON) timers to manage signal transitions, ensuring an organized traffic sequence. It also incorporates start, stop and reset controls, along with interlocking logic to prevent conflicting traffic movements.

A graphical four-way junction visualization is developed in CODESYS to demonstrate the operation of the traffic signals in a simulated environment.

## Project Objectives

- Develop a four-way traffic signal control system using PLC programming.
- Implement automatic sequential traffic signal operation.
- Use TON timers to control signal durations.
- Implement start, stop and reset functionality.
- Establish interlocking logic between traffic directions.
- Design a graphical four-way junction visualization.
- Simulate and test the complete control sequence using CODESYS.

## Software and Technologies

| Component | Description |
|---|---|
| PLC Software | CODESYS V3.5 |
| Programming Language | Ladder Diagram (LD) |
| Timer Function | TON (ON-Delay Timer) |
| Control Method | Sequential Control |
| Visualization | CODESYS Visualization |
| Testing | CODESYS Simulation |

## System Architecture

The system consists of two main components:

**1. PLC Control Logic**

The PLC program is developed using Ladder Diagram programming and consists of 29 networks (rungs).

The control logic includes:
- Start/Stop holding circuit.
- Reset control.
- 12 cascaded TON timer stages.
- Sequential traffic signal control.
- Green, yellow and red output logic.
- Additional red-light control logic.

**2. Graphical Visualization**

A four-way road intersection is created using CODESYS Visualization.

The visualization includes:
- Four traffic signal units.
- Red, yellow and green indicators.
- Start button.
- Stop button.
- Reset button.

## Traffic Signal Operation

The system controls four traffic directions in a sequential manner.

Each direction follows three signal phases:

| Signal | Duration |
|---|---:|
| Green | 10 seconds |
| Yellow | 3 seconds |
| Red clearance | 1 second |

### Sequence of Operation

| Step | Direction A | Direction B | Direction C | Direction D |
|---|---|---|---|---|
| 1 | Green | Red | Red | Red |
| 2 | Yellow | Red | Red | Red |
| 3 | Red | Red | Red | Red |
| 4 | Red | Green | Red | Red |
| 5 | Red | Yellow | Red | Red |
| 6 | Red | Red | Red | Red |
| 7 | Red | Red | Green | Red |
| 8 | Red | Red | Yellow | Red |
| 9 | Red | Red | Red | Red |
| 10 | Red | Red | Red | Green |
| 11 | Red | Red | Red | Yellow |
| 12 | Red | Red | Red | Red |

After completing the sequence, the system automatically returns to Direction A and repeats the cycle.

## Ladder Logic Implementation

The PLC program consists of 29 networks divided into the following functional sections:

### 1. Start and Stop Control
Implements the system start/stop holding circuit to control the operation of the traffic signal sequence.

### 2. Timer-Based Sequential Control
Uses 12 TON timers connected in a cascaded sequence.

The timers generate the internal sequence signals (o1 to o12), which control the transition between traffic signal phases.

The timer durations are configured as follows:

- 10 seconds for green signal phases.
- 3 seconds for yellow signal phases.
- 1 second for red clearance phases.

### 3. Traffic Signal Output Logic
Controls the red, yellow and green indicators for all four traffic directions using internal sequence signals.

### 4. Interlocking and Red Signal Logic
Uses contact-based logic to coordinate traffic signal outputs and provide red signal conditions when the corresponding direction is not permitted to proceed.

### 5. Reset Control
Provides reset functionality for restarting the traffic signal sequence.

## Graphical Visualization

The CODESYS Visualization provides a graphical representation of a four-way road intersection.

It displays the traffic signals and provides operator controls for starting, stopping and resetting the system.

### Four-Way Traffic Junction

![Four-Way Traffic Junction](images/traffic-junction.webp)

## Ladder Logic Screenshot

![Ladder Logic]()



## Key Features

- Four-way traffic signal automation.
- 29-network Ladder Diagram implementation.
- 12 cascaded TON timers.
- Automatic sequential operation.
- Start, stop and reset controls.
- Traffic signal interlocking logic.
- Individual red, yellow and green signal control.
- Graphical traffic junction visualization.
- PLC simulation using CODESYS V3.5.

## Applications

- Traffic signal automation.
- PLC programming and training.
- Industrial automation.
- Sequential control systems.
- Automation engineering projects.

## Future Improvements

- Vehicle detection using sensors.
- Adaptive traffic signal timing.
- Pedestrian crossing control.
- Emergency vehicle priority.
- HMI-based monitoring and control.
- Real-time traffic density monitoring.

## Project Files

The repository includes the CODESYS project file, ladder logic screenshots and graphical visualization for reference.

## Author

Developed as a practical PLC programming and industrial automation project using CODESYS V3.5.

**Technologies:** CODESYS V3.5 | PLC | Ladder Diagram | TON Timers | Sequential Control | Industrial Automation
