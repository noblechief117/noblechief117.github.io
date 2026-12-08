---
title: Power Budget
---

# Power Budget

**Name:** Sam Kholmuminov<br>
**Team:** Team 102 – Project Aurora<br>
**Subsystem:** Storage Environment (Board D: Temperature & Light)<br>
**Last updated:** December 7, 2026 (final design)

## Overview

The power budget checks one simple thing: can my power source and my regulator supply every part on the board at the same time, with a 25 % safety margin? My board has one power rail (5 V) fed by one linear regulator (L7805CV) from one external source (9 V wall adapter). The parts and the reasons for choosing them are on the [Component Selection](../02-Component-Selection/Component-Selection.md) page.

The budget below is the course power budget template, filled in for my final board.

## The power budget

![Power budget of the Storage Environment board, course template](images/Storage_Environment_Board_SK_Power_Budget.png)
**Figure 1:** Power budget of my board in the course template (final design).

| File | What it is |
|:--|:--|
| [Storage_Environment_Board_SK_Power_Budget.xlsx](files/Storage_Environment_Board_SK_Power_Budget.xlsx) | The spreadsheet, with the totals as formulas |
| [Storage_Environment_Board_SK_Power_Budget.pdf](files/Storage_Environment_Board_SK_Power_Budget.pdf) | The same sheet as a PDF |

The template has sections for a +12 V rail, a +3.3 V rail, a second power source and a battery. My board has none of these, so those sections are left out.

## Where the numbers come from

*Table 1: Worst-case current of every load on the 5 V rail*

| Load | Current | Where the number comes from |
|:--|--:|:--|
| PIC18F57Q43 Curiosity Nano | 25 mA | my estimate for the PIC running at 64 MHz, with margin |
| MCP6004 quad op-amp | 0.68 mA | 170 µA maximum per amplifier × 4 (datasheet) |
| Green power LED D1 | 3 mA | (5 V − 2 V) ÷ 1 kΩ |
| Red LED D2 and yellow LED D3 | 2 × 10 mA | (5 V − 1.7 V) ÷ 330 Ω each, with the lowest LED voltage |
| Photocell divider | 1.5 mA | 5 V ÷ 3.3 kΩ, as if the photocell were 0 Ω in very bright light |
| Thermistor divider | 0.5 mA | 5 V ÷ 10 kΩ, as if the thermistor were 0 Ω |
| Other small loads | 0.95 mA | gain-stage feedback 5 V ÷ 20 kΩ = 0.25 mA, button pull-up 5 V ÷ 10 kΩ = 0.5 mA while pressed, four ribbon lines into the hub's 100 kΩ pull-downs = 0.2 mA |
| **Subtotal** | **51.6 mA** | |
| **With the 25 % safety margin** | **64.5 mA** | 51.63 mA × 1.25 |

## How I used the power budget

I used the budget in four steps, and each step answered one design question.

1. **How much current does the board need?** I listed every part that draws current and took its worst case, not its typical value. The sum is about 52 mA. With the 25 % margin the course asks for, I designed for **about 65 mA**.
2. **Is the regulator big enough, and does it need a heat sink?** The L7805CV can supply 1500 mA, so more than 1400 mA is left over. A linear regulator turns the extra voltage into heat: (9 V − 5 V) × 0.065 A = **0.26 W**. A bare TO-220 package rises roughly 50 °C per watt in free air, so that is about 13 °C. No heat sink is needed. With a 12 V adapter it would be 0.45 W, still fine.
3. **Is the wall adapter big enough?** The regulator passes the 64.5 mA on and uses up to 8 mA itself, so the adapter must give about 73 mA. It is rated for 670 mA, so about **597 mA is left over**.
4. **What size fuse?** The fuse has to be well above the 65 mA the board needs, so it never blows in normal use, and well below the 670 mA the adapter can push into a short circuit. That is why F1 is 500 mA.

## Conclusions

* One 5 V rail is enough for the whole board. The supply has about nine times the current the board needs, so nothing on the power side is close to a limit.
* The regulator stays cool without a heat sink, which kept the board simple.
* Almost half of the budget is the Curiosity Nano and about 40 % is the two indicator LEDs. The sensors and the op-amp together use less than 3 mA. If the board ever had to run from a battery, dimming the LEDs would be the first thing to change.
* A battery is not practical: a 9 V alkaline battery (about 480 mAh) would last only about 480 mAh ÷ 73 mA ≈ 6.5 hours, and a storage monitor has to run all the time. That is why the board uses a wall adapter.
* **In the final system the board was powered from the Curiosity Nano's USB cable at 3.3 V**, because the team's boards talk to each other with 3.3 V signals. Every load in the budget is smaller at 3.3 V than at 5 V (the resistor and LED currents fall with the voltage), so the 5 V budget above is the worst case and covers the USB case too. What this taught me for a next version is on the [Hardware V2.0](../08-Hardware-V2.0/hardware-v2.md) page.
