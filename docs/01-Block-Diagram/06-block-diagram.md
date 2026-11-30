---
title: Block Diagram
---

# Block Diagram

**Name:** Sam Kholmuminov  
**Team:** Team 102 – Project Aurora  
**Subsystem:** Storage Environment (Board D: Temperature & Light)  
**Last updated:** November 30, 2026 (as built)

## My Role

I am responsible for the Storage Environment subsystem. This board watches the temperature and the light inside the storage area. It uses a 10 kΩ NTC thermistor and a photocell (light-dependent resistor). The two signals are cleaned up by an MCP6004 quad op-amp (buffers, a gain-of-2 stage for the light, and low-pass filters) and read by the PIC18F57Q43 Curiosity Nano. The PIC tells the rest of the team what it sees over the 8-pin ribbon cable: two alert lines, a heartbeat line, one analog temperature level, and the team UART.

The board normally runs on a 9 V wall adapter through a fuse and a 5 V linear regulator (L7805), so all signals are 0–5 V. For bench work it can also run from the Curiosity Nano's USB cable alone; the signals are then 0–3.3 V.

## Block Diagram

![Storage Environment Block Diagram](images/individual-block-diagram_SK.png)

This diagram matches the board as it was built and checked off. The matching circuit is on the [Schematics](../04-Schematic/schematic.md) page.

## Ribbon cable J1

| J1 pin | Type | Signal | PIC pin | Direction |
|:--|:--|:--|:--|:--|
| 1 | Digital | UART in | RC3 | into my board |
| 2 | Digital | TEMP_ALERT | RD1 | out |
| 3 | Digital | LIGHT_ALERT | RD2 | out |
| 4 | Digital | UART out | RC2 | out |
| 5 | Digital | HEARTBEAT_D | RD4 | out |
| 6 | Analog | TEMP_LEVEL (DAC through a buffer) | RA2 | out |
| 7 | Analog | spare (not connected to the PIC) | – | – |
| 8 | Ground | Earth | – | – |
