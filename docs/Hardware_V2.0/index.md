
---
title: Hardware V2.0
---

# Hardware V2.0

## Introduction

The first version of my individual subsystem for Team 209's Automated Laundry Folding Device was designed to provide garment presence detection, analog signal conditioning, user control, LED status indication, and communication between subsystems. The hardware was designed using KiCad, manufactured as a two-layer PCB, and manually assembled and soldered.

Throughout the design, manufacturing, assembly, and testing processes, I identified several areas where the hardware could be improved. If I were to develop a second version of my hardware, I would focus on improving garment detection reliability, electrical protection, subsystem connections, and ease of assembly.

## 1. Improved Garment Presence Detection

The current hardware design utilizes the PDV-P8103 photoresistor to detect the presence of clothing based on changes in light intensity. As shown in the original schematic, the photoresistor signal is processed through a voltage-divider circuit, operational amplifier, and filter before being transmitted to the analog input of the PIC18F57Q43 microcontroller.

One limitation of this approach is its dependence on surrounding lighting conditions. Changes in ambient lighting, shadows, and garment placement could potentially result in incorrect garment detection.

For Hardware V2.0, I would replace the photoresistor-based detection system with an active infrared (IR) proximity sensor and incorporate an additional mechanically actuated limit switch underneath the garment placement platform. The limit switch would be activated when sufficient pressure is applied to the platform by the garment.

I would program the microcontroller to transmit the signal that initiates the automated folding sequence only when both of the following conditions are satisfied:

- The limit switch remains continuously activated for approximately 10 seconds.
- The infrared sensor simultaneously confirms the presence of a garment throughout the confirmation period.

If either condition becomes false during the confirmation period, the timer would reset, and the folding initiation signal would not be transmitted.

This dual-sensor verification system would reduce the possibility of accidental activation caused by temporary obstructions, changes in lighting, or brief contact with the folding platform. The 10-second confirmation period would also provide the user with additional time to properly position the garment before the folding sequence begins.

The mechanical sensitivity and activation force of the limit switch would need to be carefully selected and tested to ensure that lightweight garments can also be detected reliably.

This improvement would directly support Requirement 2.1 (Automatic Folding Sequence) and contribute to Requirement 6.3 (Unsafe-Condition Response) by reducing unintended activation.

## 2. Improved Power Supply and Voltage Regulation

The current schematic utilizes an L7805ABV-DG linear voltage regulator to convert the external 9 V DC supply into a regulated 5 V supply for the microcontroller and supporting electronic circuitry.

Although the linear regulator is a simple and economical solution, the voltage difference between the input and output is dissipated as heat. As additional sensors and electronic components are introduced in Hardware V2.0, the overall current consumption of the subsystem may increase.

For the second version, I would evaluate replacing the linear voltage regulator with a DC-DC buck converter. A switching regulator could provide improved power efficiency and reduced heat generation if the additional hardware increases the power requirements of the subsystem.

However, appropriate filtering and PCB routing would be necessary to minimize switching noise that could interfere with sensitive electronic signals.

The final decision between a linear regulator and a switching regulator would be based on the measured power consumption, thermal performance, and electrical requirements of the updated subsystem.

## 3. Improved Fuse Holder Integration and Electrical Protection

The original hardware design incorporates a fuse to provide overcurrent protection for the subsystem. However, during the PCB design process, I selected a footprint that did not accurately match the physical dimensions of the actual fuse holder.

This mistake became apparent during the physical assembly of the manufactured PCB. Since the fuse holder could not be directly mounted onto its designated footprint, I had to utilize external wires to connect the fuse holder to the PCB.

Although this provided a practical solution for the first hardware version, it resulted in additional external wiring and a less organized physical assembly.

For Hardware V2.0, I would carefully verify the exact physical dimensions, terminal spacing, and mounting requirements of the selected fuse holder before assigning its footprint in KiCad. I would also compare the footprint against the manufacturer's mechanical drawing and the physical component before submitting the PCB for manufacturing.

This would allow the fuse holder to be mounted directly onto the PCB, eliminating unnecessary external wiring and improving the mechanical stability and organization of the hardware.

Additionally, I would consider incorporating reverse-polarity protection at the power input to reduce the possibility of electrical damage caused by an incorrectly connected power source.

This experience emphasized the importance of verifying not only the electrical specifications of a component but also its physical dimensions and compatibility with the selected PCB footprint.

## 4. Improved Subsystem Connections

The current PCB utilizes standard pin headers and female header connections for electrical communication and integration with other subsystems of the Automated Laundry Folding Device.

During hardware assembly and subsystem integration, I found that these connections could become loose and that individual wires made the overall wiring arrangement less organized.

For Hardware V2.0, I would replace the existing header connections with dedicated eight-pin ribbon cable connectors. I would preferably utilize polarized and locking connectors to ensure that the cables are securely attached and connected in the correct orientation.

Using an eight-pin ribbon cable would allow multiple electrical connections to be grouped into a single organized cable instead of utilizing several individual wires.

The proposed connector arrangement would provide the following benefits:

- More secure and reliable electrical connections.
- Improved organization of subsystem wiring.
- Reduced possibility of individual wires becoming disconnected.
- Easier assembly and disassembly of interconnected subsystems.
- Reduced possibility of incorrect pin connections.
- Improved accessibility during maintenance and troubleshooting.

This modification would directly support Requirement 5.2 (Modular Components) and Requirement 5.4 (Component Accessibility).

## 5. Improved PCB Silkscreen and Component Identification

Another improvement I would implement in Hardware V2.0 is a more detailed and functional PCB silkscreen.

In the current PCB design, several components and connectors are identified primarily by their schematic reference designators, such as J2 for the power input connector, U1 for the operational amplifier, and D1 for the LED.

Although these reference designators are useful when working with the electrical schematic, they do not immediately communicate the function of each component to someone assembling or connecting the physical PCB.

Similarly, the UART transmission and reception pins are not explicitly identified on the physical PCB. During wiring and subsystem integration, I have to refer back to the schematic or microcontroller pin configuration to confirm which pins correspond to TX, RX, and GND.

For Hardware V2.0, I would include additional descriptive silkscreen labels alongside the standard component reference designators.

| **Component or Connection** | **Current Identification** | **Proposed Silkscreen Label** |
| --- | --- | --- |
| Power Input Connector | J2 | 9V DC INPUT |
| Operational Amplifier | U1 | MCP6004 / OP-AMP |
| Status LED | D1 | STATUS LED |
| UART Transmission Pin | Pin Header | TX |
| UART Reception Pin | Pin Header | RX |
| Ground Connection | Pin Header | GND |
| Regulated Power Connection | Pin Header | 5V |
| Start Pushbutton | SW1 / SW2 | START |
| Stop Pushbutton | SW1 / SW2 | STOP |
| Fuse Holder | F1 | FUSE |
| Garment Presence Sensor | Component Reference | GARMENT SENSOR |

I would retain the original reference designators where sufficient space is available while adding descriptive labels to improve component identification.

These improvements would allow users and team members to identify components, power connections, and communication pins directly from the PCB without repeatedly referring to the schematic.

A more informative silkscreen would simplify assembly, reduce wiring errors, improve maintenance accessibility, and make the hardware more intuitive for individuals who were not directly involved in its original design.

## Summary of Proposed Hardware Improvements

| **Hardware Element** | **Version 1.0** | **Proposed Version 2.0** | **Expected Benefit** |
| --- | --- | --- | --- |
| Garment Presence Detection | PDV-P8103 photoresistor | IR sensor and pressure-actuated limit switch | Improved garment detection reliability |
| Folding Initiation | Existing sensor and user control logic | Dual-sensor verification with a 10-second confirmation period | Reduced accidental activation |
| Voltage Regulation | L7805 linear regulator | DC-DC buck converter, if justified by power requirements | Improved power efficiency and reduced heat generation |
| Fuse Holder | External wired connection due to incorrect footprint | Accurately dimensioned PCB-mounted fuse holder | Improved physical integration |
| Electrical Protection | Fuse protection | Additional reverse-polarity protection | Reduced risk of electrical damage |
| Subsystem Connections | Standard pin headers and individual wires | Eight-pin ribbon cable connectors | More secure and organized wiring |
| PCB Silkscreen | Primarily component reference designators | Descriptive component and signal labels | Easier assembly and reduced wiring errors |

## Conclusion

The development of the first hardware version provided valuable practical experience in schematic design, component selection, PCB footprint verification, manufacturing, soldering, and subsystem integration.

Several of the proposed improvements for Hardware V2.0 are based directly on challenges encountered during the physical assembly and integration of the first PCB, particularly the incorrect fuse holder footprint, loose electrical connections, and limited descriptive silkscreen labeling.

By implementing a more reliable garment detection system, improving component footprint verification, utilizing organized ribbon cable connections, and providing clearer PCB labeling, the second version of the hardware would be more reliable, easier to assemble, and more practical to maintain.

These improvements would help transition the existing prototype toward a more refined and dependable Automated Laundry Folding Device.
