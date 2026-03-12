# ESP32 Audio Notifier — PCB

KiCad 9 PCB design for a hardware device that polls a REST API for pending TTS audio notifications and plays them through a speaker.

## Overview

The board integrates an ESP32-WROOM-32 as the main microcontroller, a CP2102N for USB-Serial communication (programming and debugging), an AMS1117-3.3 to regulate the 5V USB input down to 3.3V, and a MAX98357A I2S amplifier to drive the speaker.

Power is supplied via USB-C. The board exposes a 2-pin connector for the speaker and a 3-pin connector for an external volume potentiometer. Two buttons (BOOT and RESET) allow manual firmware flashing without any additional hardware.

## Schematic

The CP2102N DTR and RTS lines are connected to the ESP32 EN and IO0 pins through 100nF capacitors, enabling automatic reset and boot mode switching from PlatformIO without pressing any buttons.

The MAX98357A is powered directly from 5V for maximum output power. Its SD pin is tied to 5V to keep the amplifier always active. Volume is controlled via an external potentiometer connected to the GAIN pin.

Decoupling capacitors (10µF and 100nF) are placed on both the 5V and 3.3V rails. USB-C CC1 and CC2 lines have 5.1K pull-down resistors for proper USB power negotiation.

## PCB

2-layer board with a GND copper pour on both F.Cu and B.Cu. Power traces (+5V, +3.3V, GND) are routed at 0.5mm. Signal traces (I2S, UART) at 0.25mm.

## Components

| Reference | Component | Description |
|-----------|-----------|-------------|
| U1 | CP2102N QFN-28 | USB to Serial |
| U2 | AMS1117-3.3 SOT-223 | 3.3V regulator |
| U3 | ESP32-WROOM-32 | Microcontroller |
| U4 | MAX98357A TQFN-16 | I2S amplifier |
| J1 | USB-C Receptacle | Power + programming |
| J2 | Conn 1x02 | Speaker |
| J3 | Conn 1x03 | Volume potentiometer |
| SW1 | Push button SMD | BOOT |
| SW2 | Push button SMD | RESET |
| D1 | LED 0402 | Power indicator |
| R1, R2 | 5.1K 0402 | USB-C CC pull-downs |
| R3, R5 | 10K 0402 | BOOT/RESET pull-ups |
| R4 | 330Ω 0402 | LED resistor |
| C1, C3 | 100nF 0402 | Auto-reset capacitors |
| C2 | 10µF 0402 | 5V decoupling |
| C4 | 10µF 0402 | 3.3V decoupling |

## Fabrication

Gerbers, BOM and CPL are located in `/gerbers` and are ready to upload to JLCPCB for PCBA assembly.