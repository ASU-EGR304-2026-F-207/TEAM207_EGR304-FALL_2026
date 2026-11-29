---
title: Team Block Diagram
---

## Introduction
The block diagram represents Team 207’s Dorm Room Relaxing Light, a system designed to create a comfortable lighting environment by combining user controls with environmental sensing. Although each subsystem performs a different task, they all use a Microchip PIC18F57Q43 Curiosity Nano microcontroller and communicate through connectors to operate as one complete system.

The first subsystem focuses on user interaction and system control. It includes an OLED screen, several buttons, and LEDs. The OLED screen provides information to the user while the buttons allow the user to change or control system settings. The microcontroller uses PWM to control the LEDs, allowing their brightness or lighting behavior to be adjusted.

The second subsystem focuses on temperature sensing. A temperature sensor measures the surrounding temperature and sends its signal through an operational amplifier before reaching the microcontroller's analog-to-digital converter (ADC). The microcontroller can then interpret the temperature data and use it as part of the lighting system's control.

The third subsystem focuses on ambient light sensing. A light sensor detects the amount of light in the room and sends the signal through an operational amplifier to the ADC. This allows the system to determine the surrounding light level and potentially adjust the LEDs accordingly.

Overall, the three subsystems have distinct purposes: user control, temperature measurement, and light measurement. Working together, they allow the relaxing light to respond to both the user's inputs and the surrounding environment, creating a more adaptable and personalized lighting system.

## Images

**Figure 1:** Team 207 Block Diagram
![Team 207 Block Diagram](team207-block-diagram2.png)
[Drawio.com](https://app.diagrams.net/#G1_G6MJIzGkZMXay39FLlBgE4gDPBz6y6s#%7B%22pageId%22%3A%22D7A3hRXi8sjnXgM3Vncy%22%7D)

## Team UART Communication Connections

All inter-board UART communication uses:

- **Baud Rate:** 9600 baud
- **Data Bits:** 8
- **Parity:** None
- **Stop Bits:** 1
- **Format:** ASCII
- **Common Ground:** Required between all communicating boards

### Connection Table

| Pin | From | To | Type | Description |
|---|---|---|---|---|
| RA3 → RF1 | Main Controller RA3 / UART3 TX | Microphone Board RF1 / RX | UART | Main controller transmit line to the microphone board |
| RF0 → RA4 | Microphone Board RF0 / TX | Main Controller RA4 / UART3 RX | UART | Sends microphone status `M,0` or `M,1` to the main controller |
| RC2 → RA4 | Main Controller RC2 / UART1 TX | Ambient-Light Board RA4 / RX | UART | Main controller transmit line to the ambient-light board |
| RA3 → RC3 | Ambient-Light Board RA3 / TX | Main Controller RC3 / UART1 RX | UART | Sends ambient-light status `L,0` or `L,1` to the main controller |
| GND → GND | Main Controller GND | Microphone Board GND | Ground | Provides the common electrical reference required for UART communication |
| GND → GND | Main Controller GND | Ambient-Light Board GND | Ground | Provides the common electrical reference required for UART communication |

### Microphone Board Communication

The microphone board communicates with the Main Controller through UART3.

| Message | Main Controller Response |
|---|---|
| `M,0\r\n` | RA6 and RA7 status LEDs ON |
| `M,1\r\n` | RA6 and RA7 status LEDs OFF |

The microphone status does **not** affect the Q1-Q5 RGB LED arrays.

### Ambient-Light Board Communication

The ambient-light board communicates with the Main Controller through UART1.

| Message | Main Controller Response |
|---|---|
| `L,0\r\n` | Dark condition — Q1-Q5 RGB LED arrays permitted |
| `L,1\r\n` | Bright condition — Q1-Q5 RGB LED arrays disabled |

### Communication Fault Monitoring

The Main Controller monitors both UART communication channels. A channel is considered faulted if a valid message has not been received for more than **5 seconds**.

| Trouble LED | Status |
|---|---|
| Solid ON | Both communication channels healthy |
| 1 flash | Ambient-Light Board communication fault |
| 2 flashes | Microphone Board communication fault |
| 3 flashes | Both communication channels faulted |

A valid message from a faulted channel immediately restores that channel's communication status.