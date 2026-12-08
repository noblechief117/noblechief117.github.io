---
title: Resources
---

# Resources

**Name:** Sam Kholmuminov<br>
**Team:** Team 102 – Project Aurora<br>
**Subsystem:** Storage Environment (Board D: Temperature & Light)<br>
**Last updated:** December 7, 2026

## What this page is

This page collects the final project files of my subsystem in one place: the code project, the CAD files, and every design file that is linked on the other pages. All files are stored in this repository, so nothing here points to a shared drive.

![Photo of the finished Storage Environment board, top side](../06-PCB-Design/images/Storage_Environment_Board_SK_photo_final_top.jpg)
**Figure 1:** The finished Storage Environment board that these files describe. More photos are on the [PCB Design](../06-PCB-Design/pcb-design.md#photos-of-the-real-board) page.

## Final code project (MPLAB X)

| File | What it is |
|:--|:--|
| [Storage_Environment_Board_SK_MPLABX.zip](../07-Microcontroller-Code/files/Storage_Environment_Board_SK_MPLABX.zip) | **The zip of my final MPLAB X project**, `My Subsystem.X` |
| [main.c](../07-Microcontroller-Code/files/main.c) | The same source file on its own, to read in the browser |

*Table 1: What is inside the zip*

| File in the zip | What it is |
|:--|:--|
| `My Subsystem.X/main.c` | The whole program. It is one C file that I wrote; the MPLAB Code Configurator (MCC) is not used, so there are no generated files |
| `My Subsystem.X/nbproject/configurations.xml`, `project.xml` | The MPLAB X project settings: device PIC18F57Q43, XC8 compiler v3.10, device pack PIC18F-Q_DFP 1.30.487 |
| `My Subsystem.X/Makefile` | The makefile MPLAB X uses to build the project |
| `My Subsystem.X/dist/default/production/My_Subsystem.X.production.hex` | The compiled program, ready to load on the Curiosity Nano |

To use it: unzip the file, open MPLAB X, choose File → Open Project and pick the folder `My Subsystem.X`. Then plug in the Curiosity Nano and click Make and Program Device. What the program does, the pins it uses and what it prints are explained on the [Microcontroller Code](../07-Microcontroller-Code/microcontroller-code.md) page, and the full listing is in the [Appendix](../Appendix/index.md).

## CAD files for 3D-printed parts

My subsystem has **no 3D-printed parts**, so there is no CAD zip for it. The board is a bare PCB that connects to the hub with the ribbon cable. The mounting holes it would need to be fixed inside an enclosure are one of the changes on my [Hardware V2.0](../08-Hardware-V2.0/hardware-v2.md) page.

## All design files of this datasheet

Each file stays on the page of the assignment it belongs to. This table is a shortcut to all of them.

*Table 2: Every download on this site*

| File | Page it belongs to | What it is |
|:--|:--|:--|
| [individual-block-diagram_SK_source.zip](../01-Block-Diagram/files/individual-block-diagram_SK_source.zip) | [Block Diagram](../01-Block-Diagram/06-block-diagram.md) | The draw.io source file and the PNG of my block diagram |
| [Storage_Environment_Board_SK_BOM.xlsx](../03-BOM/files/Storage_Environment_Board_SK_BOM.xlsx) | [Bill of Materials](../03-BOM/BOM.md) | The final bill of materials in the course template |
| [Storage_Environment_Board_SK_schematic.pdf](../04-Schematic/files/Storage_Environment_Board_SK_schematic.pdf) | [Schematics](../04-Schematic/schematic.md) | High-resolution PDF of the final schematic (revision 6) |
| [Storage_Environment_Board_SK_KiCad.zip](../06-PCB-Design/files/Storage_Environment_Board_SK_KiCad.zip) | [Schematics](../04-Schematic/schematic.md) and [PCB Design](../06-PCB-Design/pcb-design.md) | The complete KiCad project: schematic, PCB, my symbol and footprint libraries, Gerber folder |
| [SamKholmuminov102.zip](../06-PCB-Design/files/SamKholmuminov102.zip) | [PCB Design](../06-PCB-Design/pcb-design.md) | The Gerber and drill files the board was made from |
| [Storage_Environment_Board_SK_pcb.pdf](../06-PCB-Design/files/Storage_Environment_Board_SK_pcb.pdf) | [PCB Design](../06-PCB-Design/pcb-design.md) | PDF of the top and bottom copper layers, 1:1 |
| [Storage_Environment_Board_SK_DFM_report.pdf](../06-PCB-Design/files/Storage_Environment_Board_SK_DFM_report.pdf) | [PCB Design](../06-PCB-Design/pcb-design.md) | Design-for-manufacturing report of the Gerber files |
| [Storage_Environment_Board_SK_Power_Budget.xlsx](../05-Power-Budget/files/Storage_Environment_Board_SK_Power_Budget.xlsx) | [Power Budget](../05-Power-Budget/Power-Budget.md) | The final power budget in the course template |
| [Storage_Environment_Board_SK_Power_Budget.pdf](../05-Power-Budget/files/Storage_Environment_Board_SK_Power_Budget.pdf) | [Power Budget](../05-Power-Budget/Power-Budget.md) | The same power budget as a PDF |
| [Storage_Environment_Board_SK_MPLABX.zip](../07-Microcontroller-Code/files/Storage_Environment_Board_SK_MPLABX.zip) | [Microcontroller Code](../07-Microcontroller-Code/microcontroller-code.md) | The final MPLAB X project (see above) |

## Team resources

Photos and videos of the whole Project Aurora system, and the team's own files, are on the Resources page of our [team report](https://asu-egr304-2026-f-102.github.io/).
