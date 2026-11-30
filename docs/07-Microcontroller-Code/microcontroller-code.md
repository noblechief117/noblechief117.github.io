---
title: Microcontroller Code
---

# Microcontroller Code

**Name:** Sam Kholmuminov<br>
**Team:** Team 102 – Project Aurora<br>
**Subsystem:** Storage Environment (Board D: Temperature & Light)<br>
**Microcontroller:** PIC18F57Q43 Curiosity Nano<br>
**Tools:** MPLAB X IDE, XC8 compiler v3.10, device pack PIC18F-Q_DFP 1.30.487<br>
**Last updated:** November 30, 2026

## What this page is

This page has the program that runs on the PIC of my **Storage Environment board**. It is the program I used for the hardware check-off of my soldered PCB. It reads both sensors, drives the two LEDs, reads the pushbutton, drives the ribbon cable pins, and prints everything on the computer once a second so each part of the board can be checked one at a time.

The circuit it runs on is on the [Schematics](../04-Schematic/schematic.md) page, and the board is on the [PCB Design](../06-PCB-Design/pcb-design.md) page.

## Downloads

| File | What it is |
|:--|:--|
| [Storage_Environment_Board_SK_MPLABX.zip](files/Storage_Environment_Board_SK_MPLABX.zip) | The zipped MPLAB X project `My Subsystem.X`: the source file `main.c`, the project settings (`nbproject`), the Makefile, and the compiled `.hex` file |
| [main.c](files/main.c) | The source file on its own, to read without unzipping anything |

The whole program is one C file. I did not use the MPLAB Code Configurator (MCC); every register is set by hand in `main.c`, with a comment next to it.

## What the program does

Once a second it does these things, in this order:

1. **Measures its own supply voltage.** The PIC has a built-in 2.048 V reference. The program measures that reference with the ADC and works backwards to the supply voltage. Every other voltage is worked out from this number, so the readings are right whether the board runs on the 9 V adapter (5 V rail) or on USB (3.3 V).
2. **Reads the temperature.** It measures the voltage on RA0, works out the resistance of the thermistor, and looks the temperature up in a table from the thermistor's datasheet.
3. **Reads the light.** It measures the voltage on RA1, divides by the amplifier gain of 2 to get the photocell voltage, works out the photocell's resistance, and picks a word: dark, dim, room light or bright.
4. **Reads the pushbutton** on RD7.
5. **Steps the DAC** on RA2 through five levels (0, ¼, ½, ¾ and full supply), one step every 3 seconds. This is the TEMP_LEVEL line on ribbon pin 6.
6. **Drives the ribbon cable pins:** TEMP_ALERT goes high when it is warmer than 27 °C, LIGHT_ALERT goes high when the photocell is not dark, and HEARTBEAT_D flips every 2 seconds so the other boards can see that mine is alive.
7. **Drives the LEDs:** the yellow LED blinks once a second (the program is running), and the red LED is on while the button is held.
8. **Prints one block of text** over the Nano's USB cable (9600 baud).

## Pins the program uses

*Table 1: PIC pins used by the program*

| PIC pin | Direction | Connected to | What the program does with it |
|:--|:--|:--|:--|
| RA0 | analog in | TEMP_ADC (thermistor → buffer → filter, TP5) | reads the temperature voltage |
| RA1 | analog in | LIGHT_ADC (photocell → buffer → gain 2 → filter, TP4) | reads the light voltage |
| RA2 | analog out | DAC1 → U3D buffer → R9 → ribbon pin 6 (TEMP_LEVEL) | steps through five levels |
| RA5 | analog in | spare pin on J4 pin 5 | reads the DAC back if a jumper wire is added from J1 pin 6 |
| RD7 | digital in | pushbutton SW1 (10 kΩ pull-up R12) | reads the button, 0 = pressed |
| RC5 | digital out | red LED D2 | on while the button is pressed |
| RD5 | digital out | yellow LED D3 | blinks once a second |
| RD1 | digital out | ribbon pin 2, TEMP_ALERT | high above 27 °C |
| RD2 | digital out | ribbon pin 3, LIGHT_ALERT | high when it is not dark |
| RD4 | digital out | ribbon pin 5, HEARTBEAT_D | flips every 2 seconds |
| RC2 | digital out | ribbon pin 4, UART out | held high (a serial line rests high) |
| RC3 | digital in | ribbon pin 1, UART in | read with the PIC's weak pull-up, so it reads 1 with nothing connected |
| RF0, RF1 | serial | the Nano's own USB chip (not on my PCB) | UART1, 9600 baud, text to the computer |
| RF3, RB4 | out, in | LED0 and SW0 on the Nano itself | LED0 blinks; SW0 shows the help text |

In this check-off program the two ribbon UART pins (RC2, RC3) are tested as plain on/off pins. That is what the check-off asks for (every assigned pin can be written or read). The serial messages between the boards use the same two pins and are added when the team's boards are connected together.

## How the program is put together

*Table 2: The parts of main.c*

| Part | What it does |
|:--|:--|
| configuration bits | 64 MHz internal oscillator, watchdog off, low-voltage programming on (needed for the Nano's debugger) |
| `uart_init`, `uart_putc`, `uart_puts`, `uart_put_…` | set up UART1 on RF0/RF1 and print text and numbers. The program prints numbers itself instead of using `printf`, which keeps it small |
| `adc_init`, `adc_read_avg` | set up the 12-bit ADC with the supply as its reference, and average 16 readings so the numbers do not jitter |
| `pins_init` | sets every pin in Table 1 as input or output |
| `dac_init` | turns on DAC1 with its output on RA2 |
| `ntc_temp` | turns the thermistor resistance into °C with a 21-point table (−20 °C to 80 °C) from the TDK B57164K datasheet, filling in between the points |
| `main` | the once-a-second loop described above |

The values that depend on the circuit are in one place at the top of the file, so they are easy to change:

```c
#define R_NTC_PULLDOWN   10000.0f   /* R7                                 */
#define R_LDR_PULLDOWN   3300.0f    /* R3                                 */
#define LIGHT_GAIN       2.0f       /* U3B: 1 + R5/R4 = 1 + 10k/10k       */
#define TEMP_ALERT_C     27.0f      /* TEMP_ALERT (J1 pin 2) goes high above */
#define LIGHT_DARK_OHM   100000.0f  /* photocell above this = dark = box shut */
```

## How the numbers are worked out

* **Supply voltage:** VDD = 2.048 V × 4095 / (ADC reading of the 2.048 V reference).
* **Any pin voltage:** V = VDD × (ADC reading) / 4095.
* **Thermistor:** the thermistor is on top of the divider and R7 (10 kΩ) is below it, so R_thermistor = 10 kΩ × (VDD − V) / V. The table then gives the temperature. At 25 °C the thermistor is 10 kΩ and the pin sits at half the supply.
* **Photocell:** the pin voltage is divided by 2 (the gain of U3B) to get the voltage at the photocell. The photocell is on top and R3 (3.3 kΩ) is below it, so R_photocell = 3.3 kΩ × (VDD − V) / V. More than 100 kΩ is called dark, 20–100 kΩ dim, 4–20 kΩ room light, less than 4 kΩ bright.
* **DAC:** the output is VDD × (step) / 256, with the steps 0, 64, 128, 192 and 255.

## What it prints

The Nano shows up on the computer as a serial (COM) port. With a terminal program such as PuTTY at 9600 baud, a block like this appears every second. This one is from my board running on USB at 3.3 V under bright lab lights:

```text
=== reading 42 ===
 PIC supply  3.28 V   !! not 5 V - set the Nano target voltage to 5.0
 ------------------------------------------------
 TEMP    1.55 V    22.6 C      (thermistor 11.2 kOhm)
 LIGHT   3.27 V    MAX - too bright for the gain, or wiring
 BUTTON  released
 DAC out 1.64 V    (RA5 reads 1.76 V, needs the jumper wire)
 RIBBON  pin2 TEMP_ALERT 0   pin3 LIGHT_ALERT 1   pin5 HEARTBEAT 0
         pin4 UART out 1     pin1 UART in 1     mode: automatic
 ------------------------------------------------
```

The "not 5 V" note is only a reminder that the board is on USB power and not on the adapter. The light line says MAX because the photocell was directly under the lab's ceiling lights; with a hand over it the line shows a voltage, the photocell resistance and the word dim or dark.

Keys that can be typed in the terminal (the program checks for a key once a second):

*Table 3: Keys*

| Key | What it does |
|:--|:--|
| `p` | pause or continue the printing (the board keeps working) |
| `l` | switch between the block above and one short line per reading |
| `1` | force all four ribbon outputs high, so each can be measured with a meter |
| `0` | force all four ribbon outputs low |
| `a` | back to automatic (the alerts follow the sensors) |
| any other key | show the help text |

## How to open, build and load it

1. Unzip the download. Open MPLAB X, choose File → Open Project, and pick the folder `My Subsystem.X`.
2. Check that the XC8 compiler and the PIC18F-Q device pack are installed (Project Properties shows both).
3. Plug the Curiosity Nano into the computer with a USB cable. In Project Properties pick the Curiosity Nano as the tool.
4. Click **Make and Program Device**. The Nano is programmed over the same USB cable, so no separate programmer is needed.
5. Open a terminal on the Nano's COM port at 9600 baud. The blocks start right away.

## How I used it to check the board

*Table 4: Check-off steps and what the program shows*

| Check | What I do | What shows it works |
|:--|:--|:--|
| The Nano can be programmed | Make and Program Device over USB | the yellow LED starts blinking and text appears in the terminal |
| Ribbon pin 8 is ground | meter on continuity from J1 pin 8 to TP3 | the meter beeps |
| Ribbon outputs can be written | press `1`, then `0`, and measure J1 pins 2, 3, 4 and 5 | each pin goes to the supply voltage, then to 0 V |
| Ribbon input can be read | jumper wire from J1 pin 1 to pin 8 | "UART in" changes from 1 to 0 |
| Analog output on ribbon pin 6 | meter on J1 pin 6 | the voltage steps every 3 seconds and matches the "DAC out" line |
| Temperature channel | meter on the thermistor divider, then on TP5, then warm the thermistor | both meter readings match the TEMP line, the °C number rises, and TEMP_ALERT goes to 1 above 27 °C |
| Light channel | meter on the photocell divider, then on TP4, then shade the photocell | TP4 is twice the divider voltage, the LIGHT line follows, and LIGHT_ALERT goes to 0 when it is covered |
| LEDs and button | press SW1 | the red LED turns on and the BUTTON line says PRESSED |

## Sources I used

* [Individual – Subsystem Hardware Verification assignment](https://embedded-systems-design.bitbucket.io/304/individual-assignments/subsystem-verification/)
* [PIC18F57Q43 product page](https://www.microchip.com/en-us/product/PIC18F57Q43) with the data sheet: ADC, fixed voltage reference, DAC, UART and pin-select registers
* [PIC18F57Q43 Curiosity Nano Hardware User Guide](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/UserGuides/PIC18F57Q43-Curiosity-Nano-HW-UserGuide-DS40002186B.pdf): USB serial port pins (RF0, RF1), LED0, SW0, target voltage
* [TDK B57164K NTC thermistor data sheet](../03-BOM/datasheets/TDK_B57164K_NTC_thermistor_datasheet.pdf): resistance table (R/T curve 2904)
* My [Schematics](../04-Schematic/schematic.md) and [PCB Design](../06-PCB-Design/pcb-design.md) pages
