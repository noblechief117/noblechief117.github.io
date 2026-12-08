---
title: Hardware V2.0
---

# Hardware V2.0

**Name:** Sam Kholmuminov<br>
**Team:** Team 102 – Project Aurora<br>
**Subsystem:** Storage Environment (Board D: Temperature & Light)<br>
**Based on:** schematic revision 6 (final) and PCB revision 1 (as manufactured)<br>
**Last updated:** December 7, 2026

## What this page is

My board works: it measures the temperature and the light in the storage area and sends its warnings to the team hub. But building it, testing it and connecting it to the other boards showed me several things I would do differently. This page lists what I would change in a **Version 2.0** of the hardware and why. Every change points to the part of the schematic it belongs to.

The first version is described on the [Schematics](../04-Schematic/schematic.md) and [PCB Design](../06-PCB-Design/pcb-design.md) pages.

## The schematic this discussion is based on

![Full schematic of the Storage Environment board, revision 6](../04-Schematic/images/Storage_Environment_Board_SK_schematic.png)
**Figure 1:** The final schematic of version 1 (revision 6). The numbers of the boxes (1 to 8) are the section numbers I use below. A [high-resolution PDF](../04-Schematic/files/Storage_Environment_Board_SK_schematic.pdf) is on the Schematics page.

## Summary of the changes

*Table 1: What I would change in Version 2.0*

| # | Schematic section | Problem in version 1 | Change in version 2.0 | Why |
|:--|:--|:--|:--|:--|
| 1 | 1 – Power input | The board makes 5 V, but the team's signals are 3.3 V, so the final system could not use my regulator | Replace the 5 V regulator with a **3.3 V regulator** | The board can then run from its own adapter and still match the team's logic level |
| 2 | 1 – Power input | The barrel jack footprint faces into the board, so the jack hangs on two wires | **Turn J2 around** so the plug opening is at the board edge | A plug can go in and the jack is held by the board, not by wires |
| 3 | 1 – Power input | Nothing protects the board if + and − of the supply are swapped | Add a **Schottky diode** in series after the fuse | A wrong adapter or a wiring mistake cannot damage the regulator |
| 4 | 2 – Microcontroller | The Nano did not make reliable contact in its sockets, so it ended up on jumper wires | **Soldered pin headers, machined sockets and test pads** on the used pins | No loose wires in the final product |
| 5 | 2 – Microcontroller | Four signals are on different pins on the sheet and in the final build | **Draw and route the final pin map** (RA4, RA5, RF2, RF3) | Schematic, PCB and code agree again |
| 6 | 2 – Microcontroller | Two separate jumpers choose the power source and can be set wrong | **One slide switch** "USB / ADAPTER" | Two regulators can never drive the rail at the same time |
| 7 | 3 – Ribbon cable | The digital outputs go straight from the PIC to the cable, and they can only be measured on the connector pins | **Series resistors and test points** on every ribbon signal; unused UART nets removed | Protection against shorts, and easier testing |
| 8 | 5 – Light sensor | The light signal hits the top of its range in strong light | **Adjustable gain** (trimmer for R5) | The range can be set for the real place the board sits in |
| 9 | PCB only | No mounting holes; sensors fixed on the board; no pin numbers at J1 | **Mounting holes, sensor headers, better silkscreen** | The board can be fixed inside the product and is harder to connect wrong |

## 1. Power input (schematic section 1)

![Schematic section 1: power input and 5 V linear regulator](images/Storage_Environment_Board_SK_v2_power_input.png)
**Figure 2:** Section 1 of the schematic: barrel jack J2, fuse F1, regulator U2 and the power LED D1.

**Change 1: a 3.3 V rail instead of 5 V.** This is the most important change. I designed the board around a 5 V rail made by U2 (L7805CV). But the team's rule is that all signals between the boards use 3.3 V logic. A PIC on a 5 V supply sends 5 V highs, so my 5 V rail did not fit the team system. In the final system I solved it without new parts: I unplugged the adapter and ran the whole board from the Nano's USB regulator at 3.3 V. That works, but it means the jack, the fuse and the regulator in Figure 2 are not used in the final product, and the board needs a USB cable.

In version 2.0 I would replace U2 with a 3.3 V regulator in the same TO-220 package, for example the ST LD1117V33:

* It gives 3.3 V at up to 800 mA; the board needs about 65 mA.
* From a 9 V adapter it turns (9 V − 3.3 V) × 0.065 A = 0.37 W into heat. That is about a 19 °C rise for a bare TO-220 package, so it still needs no heat sink.
* Its pin order is different from the L7805 (ground, output, input instead of input, ground, output), so the footprint has to be drawn again and not just renamed. Its datasheet also asks for a 10 µF capacitor on the output, so C2 would change from 0.1 µF to 10 µF.
* Nothing else has to change. The PIC and the MCP6004 op-amp both work at 3.3 V, and both sensor dividers compare a resistor with a resistor, so their readings do not depend on the supply voltage. The final system already proved this, because it ran at 3.3 V.
* The LED resistors would get smaller so the LEDs stay bright: R10 and R11 from 330 Ω to 150 Ω, which gives (3.3 V − 2 V) / 150 Ω ≈ 9 mA, and R1 from 1 kΩ to 470 Ω.
* The rail name on the sheet would change from +5V to +3V3.

**Change 2: turn the barrel jack around.** On the PCB the footprint of J2 is placed the wrong way: the plug opening points into the board, and R1 and D1 sit right in front of it, so a plug cannot go in. I could not simply turn the part around, because that would swap + and −. So on my board the jack hangs on two short wires (see the photos on the [PCB Design](../06-PCB-Design/pcb-design.md#photos-of-the-real-board) page). In version 2.0 the footprint is rotated by 180° and moved to the board edge. Before ordering I would also print the layout 1:1 on paper and put every real connector on it with its plug in. With the jack and its plug on the paper, a mistake like this is easy to see.

**Change 3: reverse-polarity protection.** In Figure 2 the 9 V goes from J2 through the fuse straight into C3 and U2. If the supply is ever connected backwards, the electrolytic capacitor C3 and the regulator see −9 V. The fuse does not help against that. This became a real risk on my board, because I had to wire + and − to the jack by hand. In version 2.0 a Schottky diode (for example a 1N5819, 40 V, 1 A) sits between F1 and the VIN net. It costs about 0.4 V, which does not matter with 9 V in and 3.3 V out, and a backwards supply then simply does nothing.

## 2. Microcontroller connections (schematic section 2)

![Schematic section 2: Curiosity Nano with the power jumpers JP1 and JP2](images/Storage_Environment_Board_SK_v2_nano.png)
**Figure 3:** Section 2 of the schematic: the Curiosity Nano U1 with its net names, and the two power jumpers JP1 and JP2 in the top right corner.

**Change 4: a solid connection for the Nano.** The Nano plugs into two 28-pin sockets. On my board, somewhere between the Nano, its pin headers and the sockets, some pins did not make reliable contact, and some signals did not get through. I fixed it by putting the Nano on a breadboard next to the board and connecting it with jumper wires. That is fine on a lab bench, but jumper wires can pull out, and our product requirement M1 says that electrical connections need to stay connected during normal use. In version 2.0 I would solder the pin headers to the Nano, use machined (round-pin) sockets, which grip each pin much harder, and put a small test pad next to every Nano pin the board uses. With the pads a meter can check each connection from the Nano pin to the pad in a few seconds.

**Change 5: draw the final pin map.** Figure 3 shows TEMP_ADC on RA0, BTN on RD7, TEMP_ALERT on RD1 and LIGHT_ALERT on RD2. In the final build these four signals are on RA4, RA5, RF2 and RF3. Version 1 handles this with a table on the Schematics page, but a schematic that does not match the real wiring is a trap for the next person who works on the board. In version 2.0 the sheet, the copper and the code would all use the final pins, so the final program runs with the Nano plugged straight into the board.

**Change 6: one switch instead of two jumpers.** In Figure 3, JP1 connects my rail to the Nano's VTG pin, and JP2 connects VOFF to ground, which turns the Nano's own regulator off. For adapter power both must be on. For USB power JP2 must be off and the adapter must be unplugged. If JP2 is off while the adapter is plugged in, two regulators drive the same rail. Nothing on the board stops that, and the rule is not printed anywhere. In version 2.0 one two-pole slide switch marked "USB / ADAPTER" replaces both jumpers: in the ADAPTER position it grounds VOFF and connects the regulator output to the rail; in the USB position it opens both. The Nano's VTG pin stays connected to the rail all the time. One movement changes both things, so a wrong combination is not possible.

## 3. Ribbon cable to the hub (schematic section 3)

![Schematic section 3: team ribbon cable connector J1](images/Storage_Environment_Board_SK_v2_ribbon.png)
**Figure 4:** Section 3 of the schematic: the 2×4 ribbon cable connector J1 and its eight nets.

**Change 7: protect and expose the ribbon signals.** In Figure 4, TEMP_ALERT, LIGHT_ALERT and HEARTBEAT_D go directly from PIC pins to J1. Only TEMP_LEVEL has a series resistor (R9, section 7). The ribbon cable is the one place where my board meets wiring that I do not control. If a pin is shorted there, the PIC pin takes the full current. In version 2.0 each of the three digital outputs gets a 330 Ω series resistor. A short is then limited to 3.3 V / 330 Ω = 10 mA. The hub reads these lines with 100 kΩ pull-down resistors, so the 330 Ω changes the voltage it sees by less than 1 %.

I would also add a labelled test point for each of the four signals. At the hardware check-off and again during team integration I had to measure them on the pins of J1, which are only 2.54 mm apart, so a meter probe slips easily from one pin to the next.

Last, the two UART nets on pins 1 and 4 would be removed. The team does not use them, so in version 2.0 pins 1, 4 and 7 are simply spare pins that go to the spare header.

## 4. Light sensor range (schematic section 5)

![Schematic section 5: photocell, buffer, gain stage and low-pass filter](images/Storage_Environment_Board_SK_v2_light_sensor.png)
**Figure 5:** Section 5 of the schematic: photocell R2 with R3, buffer U3A, gain stage U3B with R4 and R5, and the filter R6/C5.

**Change 8: adjustable gain.** The gain of U3B is 1 + R5/R4. I first built it with R5 = 33 kΩ (gain 4.3). In normal room light the output was already at the top of its range, so the PIC could not tell room light from bright light. I changed R5 to 10 kΩ (gain 2), which fixed room light, but directly under the bright lab lights the signal still reaches the top. With a gain of 2 that happens whenever the photocell drops below the value of R3, 3.3 kΩ.

The right gain depends on where the board ends up: inside a closed storage box it is dark most of the time, on an open shelf it is not. I can only find it by trying. So in version 2.0 R5 becomes a 20 kΩ trimmer, which sets the gain anywhere from 1 to 3 with a screwdriver, with no soldering. The LIGHT_ALERT limit of 2.5 V can then be put in the middle of the range for the real enclosure. This is what requirement SW7 needs: a warning when the storage conditions are outside the selected safe range, and not a signal that is stuck at its limit.

## 5. Changes on the PCB only

These three changes do not alter the circuit, but they belong to a version 2.0 of the hardware:

* **Mounting holes.** The board has no holes for screws, so it cannot be fixed inside the product. Four 3 mm holes in the corners would hold it in place, which also helps requirement M1.
* **Sensors on headers.** The photocell and the thermistor are soldered to the edge of the board, so the whole 96 mm × 90 mm board has to sit where the temperature and the light are measured. With a 2-pin header for each sensor, the two small sensors could sit inside the storage area on short cables and the board could sit next to the hub.
* **Better silkscreen.** I would print the pin numbers next to J1, the signal name next to each test point, and the meaning of the two switch positions. While wiring the board to the hub I had to look up the pin order of the 2×4 connector more than once.

## What stays the same

The sensor circuits themselves worked well and would not change: the 10 kΩ thermistor with its 10 kΩ divider, the buffers, the two low-pass filters, the MCP6004 op-amp, the DAC buffer with R9, the fuse, the debug LEDs and the pushbutton. The Curiosity Nano, the ribbon connector and the through-hole parts also stay, so version 2.0 can be built and tested with the same tools and the same program.

## Sources I used

* My [Schematics](../04-Schematic/schematic.md), [PCB Design](../06-PCB-Design/pcb-design.md), [Power Budget](../05-Power-Budget/Power-Budget.md) and [Microcontroller Code](../07-Microcontroller-Code/microcontroller-code.md) pages
* Team 102 product requirements (SW7, M1) and the team block diagram and message structure (3.3 V active-high signals, 100 kΩ pull-downs on the hub inputs), on our [team report](https://asu-egr304-2026-f-102.github.io/)
* [ST LD1117 datasheet](https://www.st.com/resource/en/datasheet/ld1117.pdf): fixed 3.3 V version, pin order, output capacitor
* [PIC18F57Q43 Curiosity Nano Hardware User Guide](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/UserGuides/PIC18F57Q43-Curiosity-Nano-HW-UserGuide-DS40002186B.pdf): VTG and VOFF, external supply
