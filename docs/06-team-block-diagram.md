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

## Message Structure Design and Decision-Making Process

The original software proposal called for communication between the three controllers using independent UART connections and ASCII-formatted messages. The initial design used messages such as `L,0\r\n` and `L,1\r\n` for the Ambient-Light Board and `M,0\r\n` and `M,1\r\n` for the Microphone Board. This structure was selected because ASCII messages are easy to read during development and could have been expanded later to transmit numerical sensor values. The Main Controller software was designed to receive each message, store incoming characters in a buffer, identify the carriage-return and line-feed delimiters, validate the message identifier and value, and then update the appropriate system state.

During integration and testing, the team determined that the UART message structure was unnecessarily complicated for the information that ultimately needed to be transferred. Neither remote controller needed to send a large range of values to the Main Controller. The Ambient-Light Board only needed to communicate whether the RGB lighting should be permitted or disabled, while the Microphone Board only needed to communicate whether its sound-detection threshold had been exceeded. Each interface therefore represented only two possible states.

The team decided to replace the formatted UART messages with dedicated digital **HIGH/LOW GPIO signals**. This eliminated the need for baud-rate configuration, ASCII conversion, receive buffers, end-of-message delimiters, message parsers, and UART communication timeouts. Instead, each remote controller continuously provides a defined digital state that can be read directly by the Main Controller.

For the Ambient-Light interface, the final signal structure is **LOW for a dark condition and HIGH for a bright condition**. A LOW signal permits operation of the RGB LED arrays, while a HIGH signal disables them.

For the Microphone interface, the final signal structure is **HIGH during quiet conditions and LOW when the sound-detection threshold is exceeded**. A LOW microphone signal causes the Main Controller's microphone-status LEDs to illuminate.

Internal weak pull-ups were enabled on the Main Controller's communication inputs. This was an important part of the final communication design because a disconnected GPIO input would otherwise be electrically undefined. With the pull-ups enabled, the absence of a remote-board signal produces a defined HIGH state. The Ambient-Light input therefore defaults to the RGB arrays being disabled, while the Microphone input defaults to the microphone-status LEDs being off.

The final communication structure is less flexible than the original ASCII protocol for transmitting numerical information, but it is better matched to the actual requirements of the completed system. The simplified interface reduced software complexity and provided signals that could be directly verified with a multimeter during integration. The final UML diagrams reflect this simplification by replacing UART reception, buffering, message parsing, and communication-fault processing with direct digital-input decisions followed by the appropriate output-control functions.

## Top Five Software Design Changes Since the Software Proposal

1. **UART communication was replaced with digital GPIO communication.**

   The original software proposal specified two independent 9600-baud UART interfaces using ASCII messages between the Main Controller and the remote sensor boards. During development and integration, this approach introduced significantly more complexity than was necessary for signals that ultimately contained only two meaningful states.

   The final design uses dedicated HIGH/LOW GPIO connections instead. As reflected in the updated UML diagrams, the Main Controller can now read the environmental states directly rather than waiting for and processing serial data.

2. **Formatted ASCII messages and message parsers were eliminated.**

   The original software required messages such as `L,0\r\n`, `L,1\r\n`, `M,0\r\n`, and `M,1\r\n`. This required receive buffers, character-by-character processing, message delimiters, message validation, and separate parsing functions.

   Once the team determined that each remote board only needed to communicate a binary condition, the ASCII protocol no longer provided a useful advantage. The final software reads `Light_Coms_RX` and `Mic_Coms_RX` directly, substantially reducing the communication portion of the program and simplifying the corresponding UML program flow.

3. **Fail-safe communication behavior was implemented using internal weak pull-ups.**

   Direct GPIO communication created a new design consideration because an input with its source disconnected can float between HIGH and LOW. During testing, this allowed the Main Controller to interpret a disconnected Ambient-Light input as a valid permissive condition. This could allow the RGB LEDs to remain user-operable even though no valid light-board signal was present.

   The issue was resolved by enabling the PIC18F57Q43's internal weak pull-ups on the Ambient-Light and Microphone inputs. A disconnected input now defaults HIGH. This keeps the RGB arrays disabled when the Ambient-Light Board is unavailable and keeps the microphone-status LEDs off when the Microphone Board is unavailable.

4. **The original operating-mode software was replaced with a dedicated built-in self-test mode.**

   Earlier software designs used the third push button for additional lighting modes and later considered more complicated multi-state communication tests. As system integration became a larger concern, the team determined that the button would provide more value as a simple Normal/Test control.

   The final design uses PB3 to toggle between only two states: **Normal Mode** and **Test Mode**. In Normal Mode, the external boards control the communication inputs. In Test Mode, dedicated Main Controller GPIO outputs simulate the required external LOW signals so that the RGB controls, microphone indicators, push buttons, and input-processing functions can be demonstrated without the remote boards. The updated UML diagrams reflect this as a simple two-state decision rather than a sequence of multiple operating or test states.

5. **Communication-fault processing was replaced with a simple operating-status heartbeat.**

   The original UART proposal included communication-valid flags, five-second message timeouts, and multiple Trouble LED flash codes for identifying failed UART channels. Once UART was removed, message-arrival timeouts no longer applied because the external conditions are represented continuously by GPIO logic levels.

   The RF7 Trouble LED was therefore repurposed as an operating-status indicator. It flashes approximately **once per second during Normal Mode** and approximately **three times per second during Test Mode**. This provides immediate confirmation that the Main Controller firmware is executing and makes the selected operating mode visually identifiable without retaining unnecessary UART fault-monitoring software.

## Software Design Change Summary

Overall, the software evolved from a relatively complex message-oriented architecture into a simpler state-oriented architecture. The original UART design was capable of transmitting more information, but that additional capability was unnecessary for the final binary sensor states required by the system.

The final GPIO-based design reduced the amount of communication software, eliminated UART message parsing and timeout logic, provided fail-safe behavior through internal pull-ups, and made system integration easier to verify using direct voltage measurements. The updated UML diagrams support these changes by showing a more direct relationship between the environmental inputs, user controls, software decisions, and system outputs.