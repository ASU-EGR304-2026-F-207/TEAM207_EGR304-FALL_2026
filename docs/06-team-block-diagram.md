---
title: Team Block Diagram
---

## Introduction

The block diagram represents Team 207's **Dorm Room Relaxing Light**, a system designed to create a comfortable lighting environment by combining user controls with environmental sensing. Although each subsystem performs a different task, they use Microchip PIC18F57Q43 Curiosity Nano microcontrollers and communicate through dedicated digital connections to operate as one complete system.

The first subsystem is the **Main Controller**, which manages the RGB lighting system and user controls. Push buttons allow the user to adjust LED brightness and select different colors. The microcontroller uses hardware PWM outputs to control five MOSFET-driven LED banks. The Main Controller also receives digital status signals from the Microphone Board and Ambient-Light Board and responds to those environmental inputs.

The second subsystem is the **Microphone Board**. A microphone circuit detects sound in the room and processes the signal before it reaches the microcontroller. The Microphone Board provides a digital HIGH/LOW status signal to the Main Controller. The signal is HIGH during quiet conditions and LOW when the programmed sound threshold is exceeded. The Main Controller uses this signal to control two microphone-status LEDs. The microphone status does **not** affect the Q1-Q5 RGB LED arrays.

The third subsystem is the **Ambient-Light Board**. A light sensor detects the amount of ambient light in the room and provides the sensor signal to its microcontroller. The Ambient-Light Board processes this measurement and provides a digital HIGH/LOW status signal to the Main Controller. A LOW signal indicates a dark condition and permits operation of the RGB LED arrays. A HIGH signal indicates a bright condition and disables the RGB LED arrays.

Overall, the three subsystems have distinct purposes: user and RGB lighting control, sound detection, and ambient-light detection. Working together, they allow the relaxing light to respond to both user inputs and environmental conditions.

## Images

**Figure 1:** Team 207 Block Diagram

![Team 207 Block Diagram](BlockDiagram3.png)

[Drawio.com](https://app.diagrams.net/#G1_G6MJIzGkZMXay39FLlBgE4gDPBz6y6s#%7B%22pageId%22%3A%22D7A3hRXi8sjnXgM3Vncy%22%7D)

## Team Digital Communication Connections

Inter-board communication uses dedicated **digital HIGH/LOW GPIO signals** rather than UART serial communication.

Each remote board actively drives its output either HIGH or LOW. All communicating boards must share a **common ground** so that the digital signals have the same electrical reference.

The Main Controller uses internal weak pull-ups on its communication inputs. This provides a defined fail-safe HIGH state if either remote board is disconnected.

### Connection Table

| Pin | From | To | Type | Description |
| --- | --- | --- | --- | --- |
| RF0 -> RA4 | Microphone Board RF0 | Main Controller RA4 / `Mic_Coms_RX` | Digital GPIO | Sends the microphone sound-detection status to the Main Controller |
| RA3 -> RC3 | Ambient-Light Board RA3 | Main Controller RC3 / `Light_Coms_RX` | Digital GPIO | Sends the ambient-light status to the Main Controller |
| GND -> GND | Microphone Board GND | Main Controller GND | Ground | Provides the common electrical reference for the microphone status signal |
| GND -> GND | Ambient-Light Board GND | Main Controller GND | Ground | Provides the common electrical reference for the ambient-light status signal |

### Microphone Board Communication

The Microphone Board communicates with the Main Controller using a single digital GPIO output.

The Microphone Board uses **RF0** as its output, which connects to **RA4 (`Mic_Coms_RX`)** on the Main Controller.

| Microphone Board RF0 | Main Controller RA4 | Condition | Main Controller Response |
| --- | --- | --- | --- |
| HIGH | HIGH | Quiet / no sound trigger | RA6 and RA7 status LEDs OFF |
| LOW | LOW | Sound threshold exceeded | RA6 and RA7 status LEDs ON |
| Disconnected | HIGH through internal pull-up | No microphone signal | RA6 and RA7 status LEDs OFF |

The microphone status does **not** affect the Q1-Q5 RGB LED arrays.

### Ambient-Light Board Communication

The Ambient-Light Board communicates with the Main Controller using a single digital GPIO output.

The Ambient-Light Board output connects to **RC3 (`Light_Coms_RX`)** on the Main Controller.

| Ambient-Light Output | Main Controller RC3 | Condition | Main Controller Response |
| --- | --- | --- | --- |
| LOW | LOW | Dark | Q1-Q5 RGB LED arrays permitted |
| HIGH | HIGH | Bright | Q1-Q5 RGB LED arrays disabled |
| Disconnected | HIGH through internal pull-up | No light-board signal | Q1-Q5 RGB LED arrays disabled |

The internal weak pull-up on RC3 provides fail-safe behavior. If the Ambient-Light Board is disconnected, the Main Controller reads a HIGH state and prevents the RGB arrays from operating.

## Main Controller Self-Test Connections

The Main Controller includes dedicated self-test outputs that allow its input and output functions to be demonstrated without the Microphone Board or Ambient-Light Board.

| Pin | From | To | Type | Description |
| --- | --- | --- | --- | --- |
| RF4 -> RC3 | Main Controller `Light_Coms_TX` | Main Controller `Light_Coms_RX` | GPIO Loopback | Simulates the Ambient-Light Board during self-test |
| RF5 -> RA4 | Main Controller `Mic_Coms_TX` | Main Controller `Mic_Coms_RX` | GPIO Loopback | Simulates the Microphone Board during self-test |

During **Normal Mode**, RF4 and RF5 are configured as high-impedance inputs so they do not interfere with signals from the remote boards.

During **Test Mode**, RF4 and RF5 become digital outputs and are driven LOW.

The RF4 LOW signal causes RC3 to read LOW, simulating a dark condition and permitting operation of the RGB arrays.

The RF5 LOW signal causes RA4 to read LOW, simulating a detected-sound condition and illuminating the two microphone-status LEDs.

**PB3 / RD3** toggles between Normal Mode and Test Mode.

## Main Controller Status Indicator

The Main Controller uses the **RF7 Trouble LED** as a firmware and operating-mode indicator rather than as a communication-fault indicator.

| RF7 Status LED | Operating State |
| --- | --- |
| 1 flash per second | Normal Mode |
| Approximately 3 flashes per second | Test Mode |

In **Normal Mode**, the RF7 LED uses the following pattern:

`500 ms ON -> 500 ms OFF -> repeat`

In **Test Mode**, the RF7 LED uses the following pattern:

`167 ms ON -> 167 ms OFF -> repeat`

This provides a visual indication that the Main Controller firmware is operating and clearly identifies when the built-in self-test mode is active.