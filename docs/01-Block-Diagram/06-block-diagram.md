---
title: Block Diagram
---

# Block Diagram

**Name:** Sam Kholmuminov  
**Team:** Team 102 – Project Aurora (Natalia Castillo-Diaz, Taylor Callo, Arya Padiyar, Sam Kholmuminov)  
**Subsystem:** Storage Environment (Board D: Temperature & Light)  
**Last updated:** December 7, 2026 (final design)

## My Role

I am responsible for the Storage Environment subsystem. This board watches the temperature and the light inside the medication storage area. It uses a 10 kΩ NTC thermistor and a photocell (light-dependent resistor). The two signals are cleaned up by an MCP6004 quad op-amp (buffers, a gain-of-2 stage for the light, and low-pass filters) and read by the PIC18F57Q43 Curiosity Nano. The PIC decides whether the storage conditions are safe and tells the hub (the Reminder & Alerts board) over the 8-pin ribbon cable: two alert lines, a heartbeat line and one analog level.

## Block Diagram

![Storage Environment Block Diagram](images/individual-block-diagram_SK.png)
**Figure 1:** Block diagram of my board in the final system. Gray ribbon pins are spare. The matching circuit is on the [Schematics](../04-Schematic/schematic.md) page.

## How each block helps meet the team product requirements

The requirement numbers are the ones on the Product Requirements page of our [team report](https://asu-egr304-2026-f-102.github.io/). The requirement my board exists for is **SW7**: *"The device should measure temperature and light conditions and warn the user when the storage conditions are outside the selected safe range."*

*Table 1: Blocks of the diagram and the requirements they serve*

| Block in the diagram | What it does | Requirement it helps meet |
|:--|:--|:--|
| 10 kΩ NTC thermistor and 10 kΩ divider | Turns the temperature of the storage area into a voltage | **SW7**: this is the temperature measurement |
| U3C voltage follower (MCP6004) | Copies the thermistor voltage without loading the divider, and a low-pass filter after it removes noise | **SW7**: a clean, steady reading, so the temperature warning does not flicker on and off |
| Photocell and 3.3 kΩ divider | Turns the light level in the storage area into a voltage (dark when the container is closed, bright when it is open or left in the light) | **SW7**: this is the light measurement |
| U3A voltage follower and U3B gain ×2 amplifier (MCP6004) | Buffers the photocell voltage and stretches it over the ADC range, then filters it | **SW7**: makes "dark" and "lit" far enough apart for a reliable decision |
| PIC18F57Q43 Curiosity Nano, ADC (RA4 and RA1) | Reads both voltages, works out the temperature in °C and the light level, and compares them with the selected safe range (above 27 °C is too warm; a light signal above 2.5 V is too bright) | **SW7**: the "selected safe range" lives here. **SW8**: the decision is made on the board itself, so it works with no internet connection |
| Digital I/O RF2 → TEMP_ALERT and RF3 → LIGHT_ALERT (ribbon pins 2 and 3) | One on/off line for each warning, sent to the hub | **SW7**: "warn the user". The hub is the board with the speaker and the bright LED, so it gives the warning |
| Digital I/O RD4 → HEARTBEAT_D (ribbon pin 5) | A line that keeps changing while my board is alive | **UX4**: if the line stops, the hub knows my board has a problem and can show an error instead of trusting old readings. **M4**: it is part of the basic check of the sensors before the final demonstration |
| DAC1 (RA2) and U3D voltage follower → TEMP_LEVEL (ribbon pin 6) | An analog output for the hub, buffered so the cable cannot disturb the PIC. In the final program it sends a stepping test voltage, which is used to check the analog path to the hub | **SW7**: the hardware path for sending the hub a level, not only a yes/no alert. **M4**: it is part of the basic check before the final demonstration |
| Warning LED D2 (RC5) | Lights on the board itself when it is too warm | **SW7** and **UX4**: a warning that can be seen right at the storage area, even with the cable unplugged |
| Ribbon cable J1 to the hub's J3 (2×4 keyed box header, pin 8 ground) | Carries the four signals and ground to the hub | **M1**: a keyed, shrouded connector stays plugged in and cannot be put in the wrong way round |
| Power: 3.3 V in the final system | Gives every block one supply, at the team's 3.3 V logic level | Keeps my signals compatible with the hub, which all the requirements above depend on |

## Ribbon cable J1 (final)

This table matches Cable 3 (Hub J3 ↔ Environment board J1) on the team block diagram. All signals are 0–3.3 V and active high.

*Table 2: Ribbon cable J1*

| J1 pin | Type | Signal | PIC pin | Direction | Meaning |
|:--|:--|:--|:--|:--|:--|
| 1 | Digital | spare | – | – | not used |
| 2 | Digital | TEMP_ALERT | RF2 | out | high = warmer than 27 °C |
| 3 | Digital | LIGHT_ALERT | RF3 | out | high = light signal above 2.5 V |
| 4 | Digital | spare | – | – | not used |
| 5 | Digital | HEARTBEAT_D | RD4 | out | keeps changing (every 2 seconds) = board alive |
| 6 | Analog | TEMP_LEVEL (DAC through a buffer) | RA2 | out | analog level for the hub (a stepping test voltage in the final program) |
| 7 | Analog | spare | – | – | not used |
| 8 | Ground | Earth | – | – | common ground |

## What changed since the first version

* The light sensor is a **photocell with a gain-of-2 amplifier**. The first diagram had a photodiode with a transimpedance amplifier. I changed it during Component Selection because the photocell gives a much larger signal with a simpler circuit.
* The op-amp is one **MCP6004** (four amplifiers in one package). The first diagram had an MCP6002 and a separate MCP6001.
* The temperature signal goes to **RA4** and the two alerts come from **RF2 and RF3**. In the final build the Curiosity Nano is connected to the board with jumper wires, and these three signals moved to other PIC pins (see the [Schematics](../04-Schematic/schematic.md) page).
* The power note shows both supplies: the on-board 9 V adapter and 5 V regulator, and the 3.3 V USB supply that the final system ran on.

## Source files

| File | What it is |
|:--|:--|
| [individual-block-diagram_SK_source.zip](files/individual-block-diagram_SK_source.zip) | The draw.io source file of the diagram (`individual-block-diagram_SK.drawio`) and the exported image (`individual-block-diagram_SK.png`) |
