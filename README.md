
# AngleCircle — Custom Four-Layer PCB for Acoustic Source Localization

**AngleCircle** is a custom circular four-layer printed circuit board (PCB) designed in KiCad for an acoustic Direction of Arrival (DOA) estimation system.

The board integrates an ESP32-S3 microcontroller and four digital I²S MEMS microphones distributed around its perimeter.

The primary objective of this project was to integrate the processing unit, power supply circuitry and microphone array into a single hardware module, while eliminating wiring and connection issues encountered during the initial prototyping stage.

The project was developed as part of **AGH Drone Engineering**.

## Application and Use Case

AngleCircle was developed as a dedicated embedded hardware platform for an acoustic source localization system intended for integration with an unmanned aerial vehicle (UAV) for the **IMAV 2026** and **Droniada 2027**.

The system is designed to estimate the direction of incoming acoustic signals, providing directional information that can support autonomous drone navigation towards sound sources during competition missions.

The project combines custom electronics, embedded firmware, digital signal processing and UAV system integration to address a practical engineering challenge.

The compact PCB integrates the microphone array and processing electronics into a single module, reducing wiring complexity and simplifying integration with the drone.

## Prototype Development and Testing

Before developing the custom PCB, I designed, assembled and tested an initial prototype consisting of:

- An ESP32-S3 microcontroller development board.
- Four digital I²S MEMS microphones.
- Wired connections between the electronic components.
- A custom 3D-printed mechanical structure ensuring consistent microphone positioning.

The prototype was used to validate the acoustic localization concept, microphone array geometry and embedded signal processing algorithms.

Experimental tests were conducted using acoustic signals relevant to the Droniada competition.

### Preliminary Experimental Results

| Parameter | Result |
|---|---|
| Distance from the sound source | 20 m |
| Observed angular estimation error | Within ±7° in most tests |
| Angular measurement range | 0–360° |
| Processing platform | ESP32-S3 |
| Localization method | GCC-PHAT / TDOA |

The initial prototype demonstrated promising localization performance, achieving an angular estimation error within approximately **±7° at a distance of 20 meters in most test cases** using competition-relevant acoustic signals.

These preliminary results motivated the development of a dedicated four-layer PCB to improve hardware integration, mechanical consistency and connection reliability.

The reported results were obtained using the initial wired prototype. Further performance evaluation of the custom PCB is planned.

## Design Objectives and Considerations

- Circular PCB geometry adapted to the four-microphone array arrangement.
- Four-layer PCB stack-up enabling separation of signal routing, power distribution and ground planes.
- Continuous return current paths and proper interconnection of ground regions using stitching vias.
- Routing of I²S signals (BCLK, WS/LRCLK and DATA) with consideration for signal integrity and interconnection geometry.
- Integration of the ESP32-S3 microcontroller, digital MEMS microphones and supporting electronic components.
- Compact hardware architecture designed for UAV integration.
- Reduction of wiring complexity compared to the initial prototype.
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
                  \ /
                   X
                  / \
                 /   \
                /     \
               /       \
              /         \
             /           \
            /             \
           /               \

    MIC 3                   MIC 4
 (Bottom Left)          (Bottom Right)

                 BOTTOM

    I2S1: MIC 1 + MIC 4
    I2S0: MIC 2 + MIC 3
```

The firmware architecture divides the microphone array into two diagonal measurement pairs. Each pair is handled by a dedicated I²S controller to ensure synchronization within the pair.

The acquired audio signals are processed directly on the microcontroller using digital signal processing algorithms.

Generalized Cross-Correlation with Phase Transform (GCC-PHAT) is used to estimate the Time Difference of Arrival (TDOA) between microphones. Based on these measurements and the microphone array geometry, the system estimates the Direction of Arrival (DOA) within a 0–360° range.

## Technologies and Tools

### Hardware and Electronics

- ESP32-S3 microcontroller
- SPH0645LM4H digital MEMS microphones
- I²S digital audio interface
- KiCad
- Four-layer PCB design
- Schematic capture and PCB layout
- Signal integrity considerations
- SMD soldering and assembly
- Hardware bring-up and debugging
- 3D printing and mechanical prototyping

### Embedded Software and Signal Processing

- Embedded C/C++
- Python
- PlatformIO
- Digital Signal Processing (DSP)
- Fast Fourier Transform (FFT)
- Generalized Cross-Correlation with Phase Transform (GCC-PHAT)
- Time Difference of Arrival (TDOA)
- Direction of Arrival (DOA) estimation
- Circular averaging and measurement filtering

## Project Status

- [x] Initial system concept
- [x] Mechanical prototype design and 3D printing
- [x] Wired prototype assembly
- [x] Embedded firmware development
- [x] Preliminary acoustic localization experiments
- [x] Electronic schematic design
- [x] Four-layer PCB layout
- [x] PCB manufacturing
- [x] Component assembly and SMD soldering
- [x] Hardware bring-up
- [ ] Extended performance evaluation of the custom PCB
- [ ] Publication of additional experimental results
- [ ] Video demonstration

The custom PCB has been manufactured, assembled and successfully brought up, marking the transition from a wired proof-of-concept prototype to a dedicated embedded hardware platform.

## Hardware Overview

### Assembled PCB — Top View

![Assembled PCB - Top View](images/top.jpeg)

### Assembled PCB — Bottom View

![Assembled PCB - Bottom View](images/bottom.jpeg)

### Electronic Schematic

[View the complete electronic schematic (PDF)](images/schematic.pdf)

## Demonstration and Further Testing

A video demonstration of the assembled AngleCircle PCB and its acoustic source localization capabilities will be published in this repository soon.

Additional experimental results will also be provided, including localization accuracy measurements, distance-dependent performance evaluation and tests using competition-relevant acoustic signals.

The upcoming demonstrations will present the operation of the custom hardware platform, real-time acoustic signal acquisition and direction-of-arrival estimation.
