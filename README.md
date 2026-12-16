# Production Step Monitoring System

A digital logic project that reads a step number from switches, shows it on a 7 segment display and controls a fan through a relay. It was designed in Proteus and built on breadboards by Group 5 of the EEE department at International Islamic University Chittagong (IIUC).

## Hardware

![Working hardware on breadboard](images/hardware.png)

## Circuit Diagram

![Circuit diagram](images/schematic.png)

## Proteus Simulation

![Simulation in Proteus](images/simulation.png)

## How It Works

1. Nine switches feed a 74147 priority encoder.
2. NOT gates invert the encoder output to give a BCD number (D C B A).
3. A 7448 driver shows that number on the 7 segment display.
4. NOR and NAND gates create the J and K signals from the BCD number.
5. A 555 timer in astable mode clocks the 74107 JK flip flop. An LED shows the clock pulse.
6. The flip flop output drives a transistor which switches the relay and fan.

### Control Logic

J = NOR(A, B, C)

K = NAND(NOR(B, C), A, D)

| Displayed number | J | K | Flip flop output |
|---|---|---|---|
| 0 or 8 | 1 | 1 | Toggles on each clock pulse |
| 1 to 7 | 0 | 1 | Off |
| 9 | 0 | 0 | Holds last state |

## Components

| Component | Quantity |
|---|---|
| 74HC147 priority encoder | 1 |
| 74LS04 NOT gate | 1 |
| 74LS02 NOR gate | 1 |
| 74HC27 3 input NOR gate | 1 |
| 74HC10 3 input NAND gate | 1 |
| 74107 JK flip flop | 1 |
| 7448 BCD to 7 segment driver | 1 |
| NE555 timer | 1 |
| 7 segment display | 1 |
| BC547 transistor | 1 |
| 1N4007 diode | 1 |
| Relay | 1 |
| Fan | 1 |
| Switches | 10 |
| Capacitors | 2 |
| Resistors and potentiometer | As shown in the diagram |
| Breadboard | 3 |

The total project cost was 881 BDT including transport.

## Tools

Proteus for design and simulation. The hardware runs on a 5 V supply.

## Team

| Name | ID |
|---|---|
| Moynul Abedin | ET-231025 |
| Ahmad Rahbar Uddin | ET-231024 |
| Tanzim Ahmed | ET-231028 |
| Md. Muntasir Newaz | ET-231027 |

## Report

[Full project report](DLD_Project_Report.pdf)
