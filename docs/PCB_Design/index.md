
# PCB Design

## Introduction

This page documents the PCB design of my individual subsystem for the laundry folding device.

The PCB was designed using KiCad and incorporates the electronic components required for my subsystem, including the PIC18F57Q43 Curiosity Nano microcontroller, MCP6004 operational amplifier, voltage regulator, sensors, and supporting circuitry.

## PCB Specifications

| Parameter | Specification |
|-----------|---------------|
| Design Software | KiCad |
| PCB Dimensions | 100 mm x 100 mm |
| Copper Layers | 2 (Front and Back) |
| Copper Thickness | 0.5 oz/ft² |
| Power Input | 9V DC |
| Regulated Voltage | 5V DC |
| Ground Planes | Front and Back |
| Design Rules Check | Passed |

## Front PCB Layout

The front copper layer (F.Cu) contains routed electrical connections, component pads, and a copper ground plane.

![Front PCB Layout](https://raw.githubusercontent.com/ZainanZarif/ZainanZarif_EGR304_F26.github.io/main/docs/PCB_Design/images/PCB_F.png)

**Figure 1:** Front copper layer of the individual subsystem PCB.

## Back PCB Layout

The back copper layer (B.Cu) contains additional electrical connections and a ground plane. Both copper layers are used to complete the circuit routing while maintaining required clearances.

![Back PCB Layout](https://raw.githubusercontent.com/ZainanZarif/ZainanZarif_EGR304_F26.github.io/main/docs/PCB_Design/images/PCB_B.png)

**Figure 2:** Back copper layer of the individual subsystem PCB.

## Complete PCB Layout

The following image shows the completed PCB design in KiCad, including component placement, routed connections, copper layers, and ground planes.

![Complete PCB Layout](https://raw.githubusercontent.com/ZainanZarif/ZainanZarif_EGR304_F26.github.io/main/docs/PCB_Design/images/Total.png)

**Figure 3:** Complete PCB layout showing the individual subsystem design.

## Fabricated PCB Before Soldering

After the PCB manufacturing process was completed, the bare PCB was prepared for component installation and soldering. The following images show the front and back sides of the manufactured PCB before any electronic components were mounted.

### Front Side Before Soldering

The front side of the manufactured PCB shows the component pads, mounting holes, silkscreen markings, and personalized ZZ initials before component installation.

![Front PCB Before Soldering](https://raw.githubusercontent.com/ZainanZarif/ZainanZarif_EGR304_F26.github.io/main/docs/PCB_Design/images/BeforeSolderF.jpg)

**Figure 3A:** Front view of the manufactured PCB before component installation and soldering.

### Back Side Before Soldering

The back side of the manufactured PCB shows the copper routing, through-hole pads, and ground plane before the soldering process.

![Back PCB Before Soldering](https://raw.githubusercontent.com/ZainanZarif/ZainanZarif_EGR304_F26.github.io/main/docs/PCB_Design/images/BeforeSolderB.jpg)

**Figure 3B:** Back view of the manufactured PCB before soldering.

## Fabricated and Assembled PCB

Following fabrication, the electronic components were mounted and soldered onto the physical PCB. The completed assembly includes the PIC18F57Q43 Curiosity Nano microcontroller, MCP6004 operational amplifier, voltage regulator, photoresistor, push buttons, status LED, fuse holder, and supporting passive components.

![Fabricated and Assembled PCB](https://raw.githubusercontent.com/ZainanZarif/ZainanZarif_EGR304_F26.github.io/main/docs/PCB_Design/images/PCB_Front_Complete.jpg)

**Figure 4:** Front view of the fabricated and fully assembled individual subsystem PCB.

## PCB Soldering and Assembly

The back side of the PCB shows the soldered through-hole components, microcontroller header connections, and manufactured copper traces. The components were manually soldered to establish electrical connections between the components and their corresponding PCB pads.

![PCB Soldering and Assembly](https://raw.githubusercontent.com/ZainanZarif/ZainanZarif_EGR304_F26.github.io/main/docs/PCB_Design/images/PCB_Solder.jpg)

**Figure 5:** Back view of the assembled PCB showing the solder joints and copper routing.

## PCB Power-Up and Testing

After completing the assembly, the PCB was connected to an external 9V DC power supply for initial hardware testing. The illuminated red status LED demonstrates that power is reaching the LED circuitry. This initial power-up represents an important step in verifying the physical implementation of the subsystem.

![Powered PCB](https://raw.githubusercontent.com/ZainanZarif/ZainanZarif_EGR304_F26.github.io/main/docs/PCB_Design/images/PCB_Working.jpg)

**Figure 6:** Assembled PCB during initial power-up testing with the red status LED illuminated.

## PCB Design Files

The following files contain the completed PCB layout and KiCad design project.

- [Download PCB Layout PDF](PCB_Front_Back.pdf)
- [Download Complete KiCad Project ZIP](https://raw.githubusercontent.com/ZainanZarif/ZainanZarif_EGR304_F26.github.io/main/docs/PCB_Design/Zarif_EGR304_Subsystem%20%289%29.zip)

## PCB Manufacturing Files

The Gerber files for PCB manufacturing were generated using KiCad and include the top and bottom copper layers, board outline, solder mask layers, silkscreen layers, and drill file.

- [Download Gerber Manufacturing Files ZIP](https://raw.githubusercontent.com/ZainanZarif/ZainanZarif_EGR304_F26.github.io/main/docs/PCB_Design/Zarif209.zip)







