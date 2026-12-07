
# Resources

## Overview

This page provides the final firmware project developed for my individual subsystem of Team 209's Automated Laundry Folding Device.

## Final MPLAB X Firmware Project

The firmware was developed using MPLAB X IDE and MPLAB Code Configurator (MCC) for the PIC18F57Q43 Curiosity Nano microcontroller.

The primary function of the firmware is to detect garment presence and initiate the automated folding process. When a garment is placed over the photoresistor, it blocks the surrounding light, resulting in a change in the analog voltage received by the microcontroller.

The microcontroller processes the conditioned analog signal through its analog-to-digital converter (ADC) to determine whether a garment is present. Once garment presence is detected, the microcontroller transmits a signal through UART communication to my teammate's motor control subsystem, instructing it to activate the motor and initiate the folding sequence.

This establishes communication between the garment detection and motor control subsystems, allowing the folding process to begin automatically based on sensor feedback.

## Subsystem Integration

The following image shows the physical connection between the individual subsystem boards for the Automated Laundry Folding Device.

![Connected Subsystem Boards](files/SubsystemConnected.jpg)

**Figure 1:** Physical integration of the individual subsystem boards for communication and coordinated operation.

## Project Download

The following ZIP file contains the final MPLAB X firmware project developed for my individual subsystem.

- [Download Final MPLAB X Project ZIP](files/Zarif_EGR304_Final_MPLABX.zip)

