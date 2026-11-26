
# AngleCircle — Custom Four-Layer PCB for Acoustic Source Localization

**AngleCircle** is a custom circular four-layer printed circuit board (PCB) designed in KiCad for an acoustic Direction of Arrival (DOA) estimation system.

The board integrates an ESP32-S3 microcontroller and four digital I²S MEMS microphones distributed around its perimeter.

The primary objective of this project was to integrate the processing unit, power supply circuitry and microphone array into a single hardware module, while eliminating wiring and connection issues encountered during the initial prototyping stage.

The project was developed as part of **AGH Drone Engineering**.

## Design Objectives and Considerations

- Circular PCB geometry adapted to the four-microphone array arrangement.
- Four-layer PCB stack-up enabling separation of signal routing, power distribution and ground planes.
- Continuous return current paths and proper interconnection of ground regions using stitching vias.
- Routing of I²S signals (BCLK, WS/LRCLK and DATA) with consideration for signal integrity and interconnection geometry.
- Integration of the ESP32-S3 microcontroller, digital MEMS microphones and supporting electronic components.
- Schematic capture and multilayer PCB layout design using KiCad.

## Microphone Array Architecture

The four microphones form two measurement pairs used for Time Difference of Arrival (TDOA) estimation.

```text
                  TOP

    MIC 1                   MIC 2
  (Top Left)              (Top Right)
          \                 /
           \               /
            \             /
             \           /
              \         /
               \       /
                \     /
                 \   /
                  X
                 / \
                /   \
               /     \
              /       \
             /         \
            /           \
           /             \

    MIC 3                   MIC 4
 (Bottom Left)          (Bottom Right)

                 BOTTOM

    I2S1: MIC 1 + MIC 4
    I2S0: MIC 2 + MIC 3
```

The firmware architecture divides the microphone array into two diagonal measurement pairs. Each pair is handled by a dedicated I²S controller to ensure synchronization within the pair.

## Technologies and Tools

- ESP32-S3
- SPH0645LM4H digital MEMS microphones
- I²S digital audio interface
- KiCad
- Four-layer PCB design
- Signal integrity considerations
- SMD soldering and assembly
- Hardware bring-up and debugging

## Project Status

- [x] Schematic design
- [x] Four-layer PCB layout
- [x] PCB manufacturing
- [x] Component assembly and SMD soldering
- [x] Hardware bring-up

The custom PCB has been manufactured, assembled and successfully brought up, marking the transition from a wired prototype to a dedicated embedded hardware platform.

## Hardware Overview

### Assembled PCB

![Assembled PCB](images/top.jpeg)
![Assembled PCB](images/bottom.jpeg)
### Electronic Schematic

[View the complete electronic schematic (PDF)](images/schematic.pdf)

