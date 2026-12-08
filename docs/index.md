---
title: Welcome
---
<center>
<font size= "6">Sam Kholmuminov Datasheet</font><br>
as part of<br>
<font size= "8"> Project Aurora</font><br>
for<br>
<font size= "5"> Team 102 </font><br>

**Final report: December 2026**
</center>

## Introduction

This individual datasheet documents my design process, technical work, calculations, testing, and contributions to Project Aurora for EGR 304. It explains how my individual work supports Team 102's embedded-systems project. Everything on this site describes the board as I finally built and tested it.

### Project Summary

Project Aurora is a smart medication storage device. It helps a person take the right medication at the right time: it reminds the user with sound and light, notices when the medication is taken out and when the cap is opened, and watches the conditions the medication is stored in. The system is built from four circuit boards, one per teammate, each around a PIC18F57Q43 Curiosity Nano. The boards are connected in a hub-and-spoke layout with 8-wire ribbon cables: the Reminder & Alerts board is the hub, and the three sensing boards (weight, cap/lid, and storage environment) each have their own cable to it.

The full project is described in our [team report](https://asu-egr304-2026-f-102.github.io/).

### My Contribution

I designed, built and programmed the **Storage Environment board** (Board D). It measures the temperature and the light inside the storage area with a thermistor and a photocell, cleans up both signals with an op-amp, reads them with the PIC, and tells the hub when the storage conditions are outside the safe range. This is the board that answers the team requirement "the device should measure temperature and light conditions and warn the user when the storage conditions are outside the selected safe range".

![My finished Storage Environment board](06-PCB-Design/images/Storage_Environment_Board_SK_photo_final_top.jpg)
**Figure 1:** My finished Storage Environment board.

*Table 1: The board in short*

| Item | Final design |
|:--|:--|
| Sensors | 10 kΩ NTC thermistor (temperature) and CdS photocell (light) |
| Signal conditioning | MCP6004 quad op-amp: buffers, a gain-of-2 stage for the light signal, low-pass filters |
| Microcontroller | PIC18F57Q43 Curiosity Nano |
| Signals to the hub (ribbon cable) | TEMP_ALERT (pin 2), LIGHT_ALERT (pin 3), HEARTBEAT_D (pin 5, 1 Hz), TEMP_LEVEL (pin 6, 0–3.3 V = 0–50 °C), ground (pin 8) |
| Alert rules | TEMP_ALERT when the temperature is outside the safe range of 15 °C to 27 °C (too cold or too hot); LIGHT_ALERT when the light signal is above 2.5 V |
| Power | Designed for a 9 V wall adapter and a 5 V linear regulator; the final system ran from the Curiosity Nano's USB supply at 3.3 V, the team's logic level |

## Where to find things

The pages are in the order the work was done. Each one opens from the tabs at the top of the site.

1. [Block Diagram](01-Block-Diagram/06-block-diagram.md) — the blocks of my board, the signals between them, the ribbon cable pins, and how each block helps meet the team's product requirements
2. [Component Selection](02-Component-Selection/Component-Selection.md) — the parts I compared for every block, which ones I picked and why, the final major components, and the microcontroller configuration and pin table
3. [Bill of Materials](03-BOM/BOM.md) — every part on the board, where each one comes from and what it costs
4. [Schematics](04-Schematic/schematic.md) — the full KiCad schematic (revision 6, as built) with the image, the PDF and the ECAD project to download
5. [Power Budget](05-Power-Budget/Power-Budget.md) — how much current the board needs, and what I concluded from it
6. [PCB Design](06-PCB-Design/pcb-design.md) — photos of the bare and the finished board, the layout images from KiCad, the Gerber files and the KiCad project
7. [Microcontroller Code](07-Microcontroller-Code/microcontroller-code.md) — the final program that runs on the PIC, what it does and how to check the board with it
8. [Hardware V2.0](08-Hardware-V2.0/hardware-v2.md) — what I would change in a second version of the hardware, and why
9. [Resources](09-Resources/resources.md) — the final MPLAB X code project and every other file to download, in one place
10. [Appendix](Appendix/index.md) — the full source code listing
