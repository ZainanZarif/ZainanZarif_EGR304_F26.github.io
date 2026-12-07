
---
title: Individual Block Diagram
tags:
- tag1
- tag2
---

## Overview

This block diagram illustrates the electrical architecture of my subsystem for Team 209's Automated Laundry Folding Device. It shows how the PIC18F57Q43 Curiosity Nano interfaces with the photoresistor which acts as the garment presence sensor, amplifier & appropriate filter, basic user control and debugging buttons, LED status indicator and power supply.

## Block Diagram

![Individual Block Diagram](images/Block%20Diagram%20Zainan22.drawio.png)

**Figure 1:** Updated individual subsystem block diagram.

## Contribution to Team Product Requirements

Each element of my subsystem contributes to meeting the overall functional, operational, and safety requirements of the Automated Laundry Folding Device.

| Block Diagram Element | Relevant Requirement | Contribution to Product Requirements |
|---|---|---|
| PIC18F57Q43 Curiosity Nano | 2.1 - Automatic folding sequence | Processes sensor readings and user inputs and communicates control signals to support the automated folding sequence. |
| Photoresistor (Garment Presence Sensor) | 2.1 - Automatic folding sequence | Detects the presence of a garment and provides feedback to the microcontroller to support the initiation of the folding process. |
| Amplifier and Filter Circuit | 2.1 - Automatic folding sequence | Conditions the photoresistor signal and reduces unwanted electrical noise to improve the reliability of garment detection. |
| Start Button | 3.3 - Simple operation | Allows the user to initiate the folding process through a simple button press, minimizing the number of required user inputs. |
| Stop Button | 6.1 - Emergency stop | Provides a user input intended to interrupt the folding sequence and stop powered movement through the subsystem's control logic. |
| LED Status Indicator | 3.2 - Cycle status indication | Provides visual feedback regarding the operating status of the subsystem and supports cycle status indication. |
| Power Supply and Voltage Regulator | 2.1 - Automatic folding sequence | Provides a stable regulated voltage to the electronic components, supporting reliable operation throughout the folding sequence. |

Together, these elements support automated operation, garment detection, simple user interaction, visual status indication, and safe interruption of the folding process.



