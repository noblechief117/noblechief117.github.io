---
title: Microcontroller Code
---

# Microcontroller Code

**Name:** Sam Kholmuminov<br>
**Team:** Team 102 – Project Aurora<br>
**Subsystem:** Storage Environment (Board D: Temperature & Light)<br>
**Microcontroller:** PIC18F57Q43 Curiosity Nano<br>
**Tools:** MPLAB X IDE, XC8 compiler v3.10, device pack PIC18F-Q_DFP 1.30.487<br>
**Last updated:** December 7, 2026 (final program)

## What this page is

This page has the **final program** that runs on the PIC of my **Storage Environment board**. It reads both sensors, decides if the storage conditions are out of range, tells the team's hub board over the ribbon cable, drives the two LEDs, and prints everything on the computer once a second so each part of the board can be checked.

The program follows the team's cable table (Cable 3, hub J3 to my J1) on the block diagram page of our [team report](https://asu-egr304-2026-f-102.github.io/): the same signals, the same meanings, the same 3.3 V active-high logic.

The circuit it runs on is on the [Schematics](../04-Schematic/schematic.md) page, and the board is on the [PCB Design](../06-PCB-Design/pcb-design.md) page. The full source code is also printed in the [Appendix](../Appendix/index.md).

## Downloads

| File | What it is |
|:--|:--|
| [Storage_Environment_Board_SK_MPLABX.zip](files/Storage_Environment_Board_SK_MPLABX.zip) | The zipped final MPLAB X project `My Subsystem.X`: the source file `main.c`, the project settings (`nbproject`) and the Makefile |
| [main.c](files/main.c) | The source file on its own, to read without unzipping anything |

The whole program is one C file. I did not use the MPLAB Code Configurator (MCC); every register is set by hand in `main.c`, with a comment next to it. The table of the microcontroller modules and pins is on the [Component Selection](../02-Component-Selection/Component-Selection.md#microcontroller-configuration-and-pin-table-final) page.

## What the signals to the hub mean

*Table 1: What my board sends on the ribbon cable. All signals are active high: 0 V means "no", 3.3 V means "yes".*

| J1 pin | Signal | PIC pin | What it means |
|:--|:--|:--|:--|
| 2 | TEMP_ALERT | RF2 | High while the temperature is outside the safe range: colder than 15 °C or hotter than 27 °C |
| 3 | LIGHT_ALERT | RF3 | High while there is too much light: the light signal on RA1 is above 2.5 V |
| 5 | HEARTBEAT_D | RD4 | A 1 Hz "alive" signal: half a second high, half a second low. If it stops, my board has stopped |
| 6 | TEMP_LEVEL | RA2 (DAC1) | The temperature as a voltage: 0 V = 0 °C up to 3.3 V = 50 °C, which is 66 mV per °C |
| 8 | Ground | – | Common ground with the hub |

## What changed since the hardware check-off version

The program for the hardware check-off tested every pin of the PCB one at a time. For the final team system I changed these things:

* **New pins.** The Curiosity Nano is connected to the board with jumper wires in the final build, and four signals moved: temperature input RA0 → **RA4**, pushbutton RD7 → **RA5**, TEMP_ALERT RD1 → **RF2**, LIGHT_ALERT RD2 → **RF3**.
* **TEMP_ALERT covers too hot and too cold.** It used to go high only above 27 °C. Now it is high whenever the temperature is outside the safe range of 15 °C to 27 °C, as the team's cable table says ("too hot/cold").
* **The red LED shows the same warning.** It used to follow the pushbutton. Now it is on whenever TEMP_ALERT is on, so the board shows the warning by itself.
* **LIGHT_ALERT rule.** It used to go high when the photocell was "not dark". Now it goes high while the light signal on RA1 is above **2.5 V**, which means clearly brighter than normal room light.
* **TEMP_LEVEL carries the temperature.** It used to step through five fixed test voltages. Now it is the temperature: 0–3.3 V for 0–50 °C.
* **The heartbeat is 1 Hz and timed by a hardware timer.** It used to change once every two passes of the main loop. Now Timer0 times it, so it stays at 1 Hz no matter how long the printing takes.
* **The read-back of the DAC on RA5 was removed**, because RA5 is now the pushbutton.

## What the program does

Timer0 is the clock of the program. Once a second the program does these things, in this order:

1. **Measures its own supply voltage.** The PIC has a built-in 2.048 V reference. The program measures that reference with the ADC and works backwards to the supply voltage. Every other voltage is worked out from this number, so the readings are right on USB power (3.3 V, the final system) and on the 9 V adapter (5 V rail).
2. **Reads the temperature.** It measures the voltage on RA4, works out the resistance of the thermistor, and looks the temperature up in a table from the thermistor's datasheet.
3. **Reads the light.** It measures the voltage on RA1, divides by the amplifier gain of 2 to get the photocell voltage, works out the photocell's resistance, and picks a word: dark, dim, room light or bright.
4. **Reads the pushbutton** on RA5 and prints "PRESSED" or "released". The button is a test input; it does not change any output.
5. **Decides the two alerts** and sets TEMP_ALERT (pin 2) and LIGHT_ALERT (pin 3) with the rules in Table 1.
6. **Sets TEMP_LEVEL** (pin 6): it turns the temperature into the DAC value for 0–3.3 V = 0–50 °C. Below 0 °C the output stays at 0 V and above 50 °C it stays at 3.3 V. If there is no valid temperature reading, the output is 0 V.
7. **Drives the LEDs:** the yellow LED changes every second (1 second on, 1 second off), which shows that the program is running. The red LED is on while the temperature is outside the safe range.
8. **Prints one block of text** over the Nano's USB cable (9600 baud).
9. **Waits until the second is over.**

The **heartbeat** (pin 5) does not wait for this list. A small function, `hb_service`, is called from every place where the program waits (while a character is being sent, between ADC readings, and in the wait at the end of the second). It looks at Timer0 and changes the pin every half second. That is how the heartbeat stays at 1 Hz even though printing one block takes about half a second.

## Pins the program uses

*Table 2: PIC pins used by the final program*

| PIC pin | Direction | Connected to | What the program does with it |
|:--|:--|:--|:--|
| RA4 | analog in (ANA4) | TEMP_ADC (thermistor → buffer → filter, TP5) | reads the temperature voltage |
| RA1 | analog in (ANA1) | LIGHT_ADC (photocell → buffer → gain 2 → filter, TP4) | reads the light voltage |
| RA2 | analog out | DAC1 → U3D buffer → R9 → ribbon pin 6 (TEMP_LEVEL) | the temperature as 0–3.3 V |
| RA5 | digital in | pushbutton SW1 (10 kΩ pull-up R12; the PIC's weak pull-up is on too) | reads the button, 0 = pressed |
| RC5 | digital out | red LED D2 | on while the temperature is outside 15–27 °C |
| RD5 | digital out | yellow LED D3 | changes every second |
| RF2 | digital out | ribbon pin 2, TEMP_ALERT | high while the temperature is outside 15–27 °C |
| RF3 | digital out | ribbon pin 3, LIGHT_ALERT | high while the light signal is above 2.5 V. RF3 is also LED0 on the Nano, which lights when the pin is low, so LED0 is on while there is no light alert |
| RD4 | digital out | ribbon pin 5, HEARTBEAT_D | 1 Hz square wave |
| RD1, RD2 | digital out | the PCB traces to ribbon pins 2 and 3 | copies of TEMP_ALERT and LIGHT_ALERT, so the same program also works with the Nano plugged into the PCB sockets |
| RC2 | digital out | ribbon pin 4 (not used by the team) | held high |
| RC3 | digital in | ribbon pin 1 (not used by the team) | read with the PIC's weak pull-up and shown in the printout |
| RF0, RF1 | serial | the Nano's own USB chip (not on my PCB) | UART1, 9600 baud, text to the computer |
| RB4 | digital in | SW0 on the Nano itself | shows the help text |
| RA0, RD7 | inputs | the PCB traces of the old temperature and button pins | not used; left as inputs so they cannot disturb anything |

## How the program is put together

*Table 3: The parts of main.c*

| Part | What it does |
|:--|:--|
| configuration bits | 64 MHz internal oscillator, watchdog off, low-voltage programming on (needed for the Nano's debugger) |
| `timer_init`, `timer_now`, `hb_service` | set up Timer0 as a free-running 16-bit counter (488 counts per second), read it, and change the heartbeat pin every 244 counts (half a second). At start the program checks that 100 ms really is about 49 counts and prints the result in the help text |
| `uart_init`, `uart_putc`, `uart_puts`, `uart_put_…` | set up UART1 on RF0/RF1 and print text and numbers. The program prints numbers itself instead of using `printf`, which keeps it small |
| `adc_init`, `adc_read_avg` | set up the 12-bit ADC with the supply as its reference, and average 16 readings so the numbers do not jitter |
| `pins_init` | sets every pin in Table 2 as input or output |
| `dac_init`, `temp_level_code` | turn on DAC1 with its output on RA2, and work out the DAC value for a temperature |
| `ntc_temp` | turns the thermistor resistance into °C with a 21-point table (−20 °C to 80 °C) from the TDK B57164K datasheet, filling in between the points |
| `main` | the once-a-second loop described above |

No interrupts are used. The values that depend on the circuit, the alert limits and the TEMP_LEVEL scale are in one place at the top of the file, so they are easy to change:

```c
#define R_NTC_PULLDOWN   10000.0f   /* R7                                 */
#define R_LDR_PULLDOWN   3300.0f    /* R3                                 */
#define LIGHT_GAIN       2.0f       /* U3B: 1 + R5/R4 = 1 + 10k/10k       */
#define TEMP_HIGH_ALERT_C 27.0f     /* TEMP_ALERT (J1 pin 2) is high above this ...   */
#define TEMP_LOW_ALERT_C  15.0f     /* ... or below this (safe range = 15 to 27 C)    */
#define LIGHT_ALERT_V     2.5f       /* LIGHT_ALERT (J1 pin 3) goes high while the light input (RA1) is above this */
#define TEMP_LEVEL_FULL_V 3.3f      /* TEMP_LEVEL (J1 pin 6): this voltage ...        */
#define TEMP_LEVEL_FULL_C 50.0f     /* ... means this temperature; 0 V means 0 C      */
```

## How the numbers are worked out

* **Supply voltage:** VDD = 2.048 V × 4095 / (ADC reading of the 2.048 V reference).
* **Any pin voltage:** V = VDD × (ADC reading) / 4095.
* **Thermistor:** the thermistor is on top of the divider and R7 (10 kΩ) is below it, so R_thermistor = 10 kΩ × (VDD − V) / V. The table then gives the temperature. At 25 °C the thermistor is 10 kΩ and the pin sits at half the supply.
* **Temperature alert:** TEMP_ALERT and the red LED are on while the temperature is below 15 °C or above 27 °C. The thermistor is about 16.2 kΩ at 15 °C and about 9.1 kΩ at 27 °C. The safe range of 15 °C to 27 °C is ordinary room temperature, where most medication is meant to be kept. Both limits are one line each in the code.
* **Photocell:** the pin voltage is divided by 2 (the gain of U3B) to get the voltage at the photocell. The photocell is on top and R3 (3.3 kΩ) is below it, so R_photocell = 3.3 kΩ × (VDD − V) / V. More than 100 kΩ is called dark, 20–100 kΩ dim, 4–20 kΩ room light, less than 4 kΩ bright.
* **Light alert:** LIGHT_ALERT is on while the light voltage on RA1 is above 2.5 V. On the 3.3 V supply that is a photocell resistance below about 5.4 kΩ. Normal room light on my board is about 12 kΩ, so room light gives no alert and strong direct light does.
* **TEMP_LEVEL:** the wanted voltage is 3.3 V × (temperature / 50 °C). The DAC gives VDD × (value) / 256, so value = wanted voltage × 256 / VDD. Because the program uses the VDD it measured, the scale is right on 3.3 V and on 5 V. Examples: 15 °C → 0.99 V, 22.6 °C → 1.49 V, 27 °C → 1.78 V, 50 °C → 3.3 V. One DAC step is about 13 mV, which is 0.2 °C.
* **Heartbeat:** Timer0 counts 16 MHz / 32768 = 488.28 times a second. The pin changes every 244 counts, which is 0.4997 s, so the heartbeat is 1.0006 Hz.

## What it prints

The Nano shows up on the computer as a serial (COM) port. With a terminal program such as PuTTY at 9600 baud, a block like the one below appears every second.

This block is an **example of the format**. I made it by running the same `main.c` on a PC test program with typical values typed in for my board on USB power in room light (3.28 V supply, 1.55 V on the temperature input, 1.21 V on the light input). It is not a recording from the board.

```text
=== reading 41 ===
 PIC supply  3.28 V   (USB power: signals are 0 to 3.3 V)
 ------------------------------------------------
 TEMP    1.55 V    22.6 C      (thermistor 11.2 kOhm)
 LIGHT   1.21 V    room light      (photocell 14.6 kOhm)
 BUTTON  released
 TEMP_LEVEL 1.50 V  (ribbon pin 6: 0 V = 0 C, 3.3 V = 50 C)
 RED LED off (safe range 15.0 to 27.0 C)
 RIBBON  pin2 TEMP_ALERT 0   pin3 LIGHT_ALERT 0   pin5 HEARTBEAT 1 Hz
         pin4 UART out 1     pin1 UART in 1     mode: automatic
 ------------------------------------------------
```

The TEMP_LEVEL line shows 1.50 V and not exactly 1.49 V because the DAC can only make steps of about 13 mV.

Keys that can be typed in the terminal (the program checks for a key once a second):

*Table 4: Keys*

| Key | What it does |
|:--|:--|
| `p` | pause or continue the printing (the board keeps working) |
| `l` | switch between the block above and one short line per reading |
| `1` | test: hold the ribbon outputs high and TEMP_LEVEL at 3.3 V, so each can be measured with a meter |
| `0` | test: hold the ribbon outputs low and TEMP_LEVEL at 0 V |
| `a` | back to automatic (the outputs follow the sensors and the heartbeat runs) |
| any other key | show the help text, which also shows the result of the timer check |

## How to open, build and load it

1. Unzip the download. Open MPLAB X, choose File → Open Project, and pick the folder `My Subsystem.X`.
2. Check that the XC8 compiler and the PIC18F-Q device pack are installed (Project Properties shows both).
3. Plug the Curiosity Nano into the computer with a USB cable. In Project Properties pick the Curiosity Nano as the tool.
4. Click **Make and Program Device**. The Nano is programmed over the same USB cable, so no separate programmer is needed.
5. Open a terminal on the Nano's COM port at 9600 baud. The blocks start right away.

## How to check the board with it

*Table 5: Checks and what the program shows*

| Check | What to do | What shows it works |
|:--|:--|:--|
| The Nano can be programmed | Make and Program Device over USB | the yellow LED starts changing every second and text appears in the terminal |
| The timer is right | read the help text at the start | "Timer check: … counts in 100 ms (ok …)" |
| Ribbon pin 8 is ground | meter on continuity from J1 pin 8 to TP3 | the meter beeps |
| Ribbon outputs can be written | press `1`, then `0`, and measure J1 pins 2, 3, 5 and 6 | each pin goes to 3.3 V, then to 0 V |
| Temperature level on ribbon pin 6 | press `a`, meter on J1 pin 6 | the voltage matches the TEMP_LEVEL line: about 1.5 V at room temperature, and it rises when the thermistor is warmed |
| Temperature channel and alert | meter on TP5, then warm the thermistor with a finger | the meter matches the TEMP line, the °C number rises, and above 27 °C the red LED turns on and TEMP_ALERT goes to 1 |
| Light channel and alert | meter on TP4, then shine a phone light on the photocell, then shade it | the meter matches the LIGHT line; above 2.5 V LIGHT_ALERT goes to 1, and it goes back to 0 when the photocell is shaded |
| Pushbutton | press SW1 | the BUTTON line says PRESSED |
| Heartbeat | meter or an LED on J1 pin 5 | the pin changes every half second: a meter jumps between about 0 V and 3.3 V, and an LED blinks once a second |

## Sources I used

* [Individual – Subsystem Hardware Verification assignment](https://embedded-systems-design.bitbucket.io/304/individual-assignments/subsystem-verification/)
* Team 102 block diagram and message structure (cable 3, hub J3 to my J1): signal names and meanings, 1 Hz heartbeat, TEMP_LEVEL scale, 3.3 V active-high logic
* [PIC18F57Q43 product page](https://www.microchip.com/en-us/product/PIC18F57Q43) with the data sheet: ADC, fixed voltage reference, DAC, Timer0, UART and pin-select registers
* [PIC18F57Q43 Curiosity Nano Hardware User Guide](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/UserGuides/PIC18F57Q43-Curiosity-Nano-HW-UserGuide-DS40002186B.pdf): USB serial port pins (RF0, RF1), LED0, SW0, target voltage
* [TDK B57164K NTC thermistor data sheet](../03-BOM/datasheets/TDK_B57164K_NTC_thermistor_datasheet.pdf): resistance table (R/T curve 2904)
* My [Schematics](../04-Schematic/schematic.md) and [PCB Design](../06-PCB-Design/pcb-design.md) pages
