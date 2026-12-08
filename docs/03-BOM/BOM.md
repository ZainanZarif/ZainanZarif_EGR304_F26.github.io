
---
title: Bill of Materials
tags:
  - EGR 304
  - Individual Subsystem
---

## Overview

This bill of materials lists the components for my EGR 304 individual subsystem, including power regulation, sensing, signal conditioning, control, interconnections, and debugging hardware. Quantities below are the component counts in the schematic; additional prototype and spare quantities are tracked in the purchasing spreadsheet.

## Bill of Materials

*Table 1: Individual subsystem bill of materials.*

| Part Name/Description | Qty | Unit Cost | Total Cost | Manufacturer | Manufacturer Part # | Vendor Link | Datasheet Link | Schematic Reference |
|:---|---:|---:|---:|:---|:---|:---|:---|:---|
| Capacitor, 4.7uF | 1 | $0.57 | $0.57 | TDK | FG14X7R1E475KRT06 | [DigiKey](https://www.digikey.com/en/products/detail/tdk/FG14X7R1E475KRT06/5802748) | [Datasheet](datasheets/leadmlcc_halogenfree_fg_en.pdf) | C1 |
| Capacitor, 0.1 µF | 3 | $0.82 | $2.46 | TDK | FG26C0G1H104JNT00 | [DigiKey](https://www.digikey.com/en/products/detail/tdk/FG26C0G1H104JNT00/7326730) | [Datasheet](datasheets/leadmlcc_halogenfree_fg_en%20%281%29.pdf) | C2, C5, C4 |
| Capacitor, 0.33uF | 1 | $0.37 | $0.37 | TDK | FA28X7R1H334KRU00 | [DigiKey](https://www.digikey.com/en/products/detail/tdk/FA28X7R1H334KRU00/7384656) | [Datasheet](datasheets/leadmlcc_halogenfree_fa_en.pdf) | C3 |
| LED | 1 | $0.21 | $0.21 | Kingbright | WP7113ID | [DigiKey](https://www.digikey.com/en/products/detail/kingbright/WP7113ID/1747663) | [Datasheet](datasheets/WP7113ID.pdf) | D1 |
| 200 mA fuse | 1 | $1.69 | $1.69 | Littelfuse Inc. | F1717-ND | [DigiKey](https://www.digikey.com/en/products/detail/littelfuse-inc/0217-200MXP/777529) | — | F1 |
| Fuse Holder, 5 × 20 mm | 1 | $3.90 | $3.90 | SCHURTER Inc. | 0031.8360 | [DigiKey](https://www.digikey.com/en/products/detail/schurter-inc/0031-8360/640545) | [Datasheet](datasheets/typ_OGN.pdf) | F1 (Holder) |
| 9V DC Wall Adapter | 1 | $10.35 | $10.35 | GlobTek, Inc. | WR9HD1000CCP-F(R6B) | [DigiKey](https://www.digikey.com/en/products/detail/globtek-inc/WR9HD1000CCP-F-R6B/8598259) | [Datasheet](datasheets/WR9HD1000CCP-F%28R6B%29%20Rev.E.pdf) | J1 |
| Barrel Jack Switch | 1 | $0.83 | $0.83 | Same Sky (formerly CUI Devices) | PJ-102AH | [DigiKey](https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/PJ-102AH/408448) | [Datasheet](datasheets/pj-102ah.pdf) | J2 |
| 8-position connector/header | 3 | $0.68 | $2.04 | Molex | 0022032081 | [DigiKey](https://www.digikey.com/en/products/detail/molex/0022032081/26635) | [Datasheet](datasheets/022032081_sd.pdf) | J3, J4, J5 |
| Resistor, 7.5 kΩ | 1 | $0.10 | $0.10 | YAGEO | MF0207FTE52-7K5 | [DigiKey](https://www.digikey.com/en/products/detail/yageo/MF0207FTE52-7K5/9125966) | [Datasheet](datasheets/YAGEO-MF0_DATASHEET.pdf) | R1 |
| Photoresistor (LDR) | 1 | $0.72 | $0.72 | Advanced Photonix | PDV-P8103 | [DigiKey](https://www.digikey.com/en/products/detail/advanced-photonix/PDV-P8103/480610) | [Datasheet](datasheets/DS-PDV-P8103.pdf) | R2 |
| Resistor, 10 kΩ | 7 | $0.10 | $0.70 | YAGEO | CFR-25JB-52-10K | [DigiKey](https://www.digikey.com/en/products/detail/yageo/CFR-25JB-52-10K/338) | [Datasheet](datasheets/YAGEO-CFR_DATASHEET.pdf) | R3, R4, R5, R6, R7, R9, R10 |
| Resistor, 330 Ω | 1 | $0.11 | $0.11 | YAGEO | CFR-25JB-52-330R | [DigiKey](https://www.digikey.com/en/products/detail/yageo/CFR-25JB-52-330R/1636) | [Datasheet](datasheets/YAGEO-CFR_DATASHEET%20%281%29.pdf) | R8 |
| Resistor, 100Ω | 1 | $0.11 | $0.11 | YAGEO | CFR-50JR-52-100R | [DigiKey](https://www.digikey.com/en/products/detail/yageo/CFR-50JR-52-100R/415988) | [Datasheet](datasheets/YAGEO-CFR_DATASHEET%20%282%29.pdf) | R11 |
| Momentary pushbutton, 6 mm | 2 | $0.27 | $0.54 | C&K | PTS645SL43-2-LFS | [DigiKey](https://www.digikey.com/en/products/detail/c-k/PTS645SL43-2-LFS/1146755) | [Datasheet](datasheets/Littelfuse-CK-Tactile-PTS645-Series-Datasheet.pdf) | SW1, SW2 |
| Test point | 6 | $0.27 | $1.62 | Keystone Electronics | 5001 | [DigiKey](https://www.digikey.com/en/products/detail/keystone-electronics/5001/255327) | [Datasheet](datasheets/K75p62.pdf) | TP1, TP2, TP3, TP4, TP5, TP6 |
| Op-amp | 1 | $0.59 | $0.59 | Microchip Technology | MCP6004-I-P | [DigiKey](https://www.digikey.com/en/products/detail/microchip-technology/MCP6004-I-P/523060) | [Datasheet](datasheets/MCP6001-1R-1U-2-4-1-MHz-Low-Power-Op-Amp-DS20001733L.pdf) | U1 |
| PIC18F57Q43 Curiosity Nano | 1 | $10.61 | $10.61 | Microchip Technology | DM164150 | [DigiKey](https://www.digikey.com/en/products/detail/microchip-technology/DM164150/11586705) | [Datasheet](datasheets/PIC18F57Q43-Curiosity-Nano-HW-UserGuide-DS40002186B.pdf) | U2 |
| L7805ABV-DG 5V regulator | 1 | $1.53 | $1.53 | STMicroelectronics | L7805ABV-DG | [DigiKey](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805ABV-DG/3945936) | [Datasheet](datasheets/en.CD00000444.pdf) | U3 |



