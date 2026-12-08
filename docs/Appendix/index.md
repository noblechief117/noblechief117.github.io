---
title: Appendix
---

# Appendix

**Name:** Sam Kholmuminov<br>
**Team:** Team 102 – Project Aurora<br>
**Subsystem:** Storage Environment (Board D: Temperature & Light)<br>
**Last updated:** December 7, 2026

## What this page is

The appendix has supporting material that is too long for the main pages. For my datasheet that is one thing: the complete source code of the final program.

## Appendix A: source code of the final program (main.c)

This is the full `main.c` of my final MPLAB X project, exactly as it is in the zip on the [Resources](../09-Resources/resources.md) page. I wrote all of it; no code generator (MCC) and no outside library is used, only the compiler's standard headers. What the program does is explained on the [Microcontroller Code](../07-Microcontroller-Code/microcontroller-code.md) page.

* Microcontroller: PIC18F57Q43 Curiosity Nano
* Tools: MPLAB X IDE, XC8 compiler v3.10
* Download: [main.c](../07-Microcontroller-Code/files/main.c)

```c
/*
 * =====================================================================
 *  Board D (Storage Environment) - final program
 *  Team 102, Project Aurora - Sam Kholmuminov (SK)
 *  PIC18F57Q43 Curiosity Nano, MPLAB X + XC8, single file, no MCC
 * =====================================================================
 *
 *  What it does (once per second, printed in PuTTY at 9600 baud over the
 *  Nano's USB serial port):
 *    - VDD      : the PIC's own supply, measured with the chip's internal
 *                 2.048 V reference. 3.3 V on USB (the final system),
 *                 5.0 V on the 9 V adapter. Every other voltage is worked
 *                 out from this number, so the readings are right on
 *                 either supply.
 *    - TEMP     : voltage on RA4 (TEMP_ADC) and the temperature in deg C
 *                 worked out from the NTC table (TDK B57164K 10k, curve 2904).
 *    - LIGHT    : voltage on RA1 (LIGHT_ADC), the photocell voltage before
 *                 the x2 gain stage (R5 = 10k), the photocell resistance
 *                 and a word (dark / dim / room light / bright). Says MAX
 *                 when the gain stage hits the supply rail.
 *    - BTN      : pressed / released (SW1 on RA5; the 10k pull-up R12 is on
 *                 the board, the PIC's weak pull-up is on too).
 *    - TEMP_LEVEL: DAC1 on RA2 steps through 0, 1/4, 1/2, 3/4 and full
 *                 supply every 3 s. It goes through op-amp U3D and R9 to
 *                 ribbon pin 6.
 *    - LEDs     : yellow LED D3 (RD5) blinks once a second. Red LED D2 (RC5)
 *                 is on while the temperature is above TEMP_ALERT_C (27 C).
 *    - RIBBON   : J1 pin 2 TEMP_ALERT on RF2 (high above 27 C),
 *                 pin 3 LIGHT_ALERT on RF3 (high while the light input on
 *                 RA1 is above LIGHT_ALERT_V = 2.5 V),
 *                 pin 5 HEARTBEAT_D on RD4 (changes every 2 s).
 *                 RD1 and RD2 (the pins the PCB routes to J1 pins 2 and 3)
 *                 carry copies of the two alerts, so the program also works
 *                 with the Nano plugged into the PCB sockets.
 *                 J1 pin 4 (RC2) is held high and pin 1 (RC3) is read with
 *                 a weak pull-up; the team does not use these two pins.
 *
 *  Keys in PuTTY (read once a second):
 *    p = pause / continue printing      l = block / one-line log mode
 *    1 = ribbon outputs high            0 = low        a = automatic
 *    any other key, or SW0 on the Nano  = help text
 * =====================================================================
 */

#define _XTAL_FREQ 64000000UL

#include <xc.h>
#include <stdint.h>
#include <stdbool.h>
#include <math.h>

/* ---- configuration bits ---- */
#pragma config FEXTOSC = OFF
#pragma config RSTOSC  = HFINTOSC_64MHZ
#pragma config CLKOUTEN = OFF
#pragma config PR1WAY = ON
#pragma config CSWEN = ON
#pragma config FCMEN = ON
#pragma config MCLRE = EXTMCLR
#pragma config PWRTS = PWRT_OFF
#pragma config MVECEN = ON
#pragma config IVT1WAY = ON
#pragma config LPBOREN = OFF
#pragma config BOREN = SBORDIS
#pragma config BORV = VBOR_1P9
#pragma config ZCD = OFF
#pragma config PPS1WAY = OFF
#pragma config STVREN = ON
#pragma config LVP = ON
#pragma config XINST = OFF
#pragma config WDTCPS = WDTCPS_31
#pragma config WDTE = OFF
#pragma config WDTCWS = WDTCWS_7
#pragma config WDTCCS = SC
#pragma config BBSIZE = BBSIZE_512
#pragma config BBEN = OFF
#pragma config SAFEN = OFF
#pragma config DEBUG = OFF
#pragma config WRTB = OFF
#pragma config WRTC = OFF
#pragma config WRTD = OFF
#pragma config WRTSAF = OFF
#pragma config WRTAPP = OFF
#pragma config CP = OFF

/* ---- delay helper: long delays are done 1 ms at a time, which is safe
 *      for every XC8 version ---- */
static void delay_ms(uint16_t ms)
{
    while (ms--) {
        __delay_ms(1);
    }
}

/* ---- circuit values from the schematic (edit if you change parts) ---- */
#define R_NTC_PULLDOWN   10000.0f   /* R7                                 */
#define R_LDR_PULLDOWN   3300.0f    /* R3                                 */
#define LIGHT_GAIN       2.0f       /* U3B: 1 + R5/R4 = 1 + 10k/10k       */
#define TEMP_ALERT_C     27.0f      /* TEMP_ALERT (J1 pin 2) goes high above */
#define LIGHT_ALERT_V     2.5f       /* LIGHT_ALERT (J1 pin 3) goes high while the light input (RA1) is above this */

/* ---- ADC channels (ADPCH codes) ---- */
#define CH_TEMP   0x04   /* RA4 / ANA4  TEMP_ADC (was RA0)        */
#define CH_LIGHT  0x01   /* RA1 / ANA1  LIGHT_ADC                 */
#define CH_FVR    0x3E   /* FVR buffer 1 (2.048 V) -> gives VDD   */

#define ADC_SAMPLES 16

/* -------------------------------------------------------------------
 *  UART1 on RF0 (TX) / RF1 (RX) = the Nano's USB serial port, 9600 baud
 * ------------------------------------------------------------------- */
static void uart_init(void)
{
    ANSELF &= (uint8_t)~0x03;
    TRISF  &= (uint8_t)~0x01;
    TRISF  |= 0x02;
    RF0PPS  = 0x20;                 /* RF0 <- UART1 TX                  */
    U1RXPPS = 0x29;                 /* UART1 RX <- RF1                  */
    U1BRGL = (uint8_t)(1666 & 0xFF);
    U1BRGH = (uint8_t)(1666 >> 8);  /* 9600 baud at 64 MHz, BRGS = 1    */
    U1CON0 = 0xB0;
    U1CON1 = 0x80;
    U1CON2 = 0x00;
}

static void uart_putc(char c)
{
    while (!U1FIFObits.TXBE) {
    }
    U1TXB = (uint8_t)c;
}

static void uart_puts(const char *s)
{
    while (*s) {
        uart_putc(*s++);
    }
}

static void uart_put_u16(uint16_t v)
{
    char buf[6];
    uint8_t i = 0;
    if (v == 0) {
        uart_putc('0');
        return;
    }
    while (v) {
        buf[i++] = (char)('0' + v % 10);
        v /= 10;
    }
    while (i) {
        uart_putc(buf[--i]);
    }
}

/* print a float with 2 decimals, e.g. 4.98 or -3.50 */
static void uart_put_f2(float v)
{
    uint16_t x;
    if (v < 0.0f) {
        uart_putc('-');
        v = -v;
    }
    x = (uint16_t)(v * 100.0f + 0.5f);
    uart_put_u16(x / 100);
    uart_putc('.');
    uart_putc((char)('0' + (x / 10) % 10));
    uart_putc((char)('0' + x % 10));
}

/* print an unsigned number */
static void uart_put_u(uint16_t v)
{
    char buf[6]; uint8_t n = 0;
    do { buf[n++] = (char)('0' + v % 10); v /= 10; } while (v && n < 5);
    while (n) uart_putc(buf[--n]);
}

/* print a float with 1 decimal */
static void uart_put_f1(float v)
{
    uint16_t x;
    if (v < 0.0f) {
        uart_putc('-');
        v = -v;
    }
    x = (uint16_t)(v * 10.0f + 0.5f);
    uart_put_u16(x / 10);
    uart_putc('.');
    uart_putc((char)('0' + x % 10));
}

/* print a resistance like "18.2 k" or "820" */
static void uart_put_ohms(float r)
{
    if (r >= 999500.0f) {
        uart_puts(">1 M");
    } else if (r >= 1000.0f) {
        uart_put_f1(r / 1000.0f);
        uart_puts(" k");
    } else {
        uart_put_u16((uint16_t)(r + 0.5f));
        uart_putc(' ');
    }
    uart_puts("Ohm");
}

/* -------------------------------------------------------------------
 *  ADC, 12-bit, VDD as reference
 * ------------------------------------------------------------------- */
static void adc_init(void)
{
    ADCON0 = 0x84;          /* ON, right justified                      */
    ADCON1 = 0x00;
    ADCON2 = 0x00;
    ADCON3 = 0x00;
    ADREF  = 0x00;          /* Vref+ = VDD, Vref- = GND                 */
    ADCLK  = 63;            /* TAD = 2 us                               */
    ADACQL = 0xFF;          /* acquisition 8191 Fosc clocks = 128 us    */
    ADACQH = 0x1F;
    ADACT  = 0x00;
    FVRCON = 0x82;          /* FVR on, ADC buffer = 2.048 V             */
}

static uint16_t adc_read_once(uint8_t ch)
{
    ADPCH = ch;
    __delay_us(50);
    ADCON0 |= 0x01;
    while (ADCON0 & 0x01) {
    }
    return (uint16_t)(((uint16_t)ADRESH << 8) | ADRESL);
}

static uint16_t adc_read_avg(uint8_t ch)
{
    uint32_t sum = 0;
    uint8_t i;
    for (i = 0; i < ADC_SAMPLES; i++) {
        sum += adc_read_once(ch);
    }
    return (uint16_t)(sum / ADC_SAMPLES);
}

/* -------------------------------------------------------------------
 *  Pins
 * ------------------------------------------------------------------- */
static void pins_init(void)
{
    /* analog inputs: RA4 TEMP_ADC, RA1 LIGHT_ADC (RA0, the old TEMP pin, is
       left as an unused analog input) */
    ANSELA |= 0x13;
    TRISA  |= 0x13;
    /* RA2 = DAC output: leave it as analog input, the DAC drives it   */
    ANSELA |= 0x04;
    TRISA  |= 0x04;
    /* RA5 = button: digital input, weak pull-up on (R12 on the board pulls
       it up as well). RD7, the old button pin, is left as an unused input. */
    ANSELA &= (uint8_t)~0x20;
    TRISA  |= 0x20;
    WPUA   |= 0x20;
    ANSELD &= (uint8_t)~0x80;
    TRISD  |= 0x80;
    /* RD5 = yellow LED, RC5 = red LED: outputs, off */
    ANSELD &= (uint8_t)~0x20;
    LATD   &= (uint8_t)~0x20;
    TRISD  &= (uint8_t)~0x20;
    ANSELC &= (uint8_t)~0x20;
    LATC   &= (uint8_t)~0x20;
    TRISC  &= (uint8_t)~0x20;
    /* Ribbon J1: RF2 (pin 2), RF3 (pin 3), RD4 (pin 5), RC2 (pin 4) = outputs, low;
       RD1 and RD2 (the old pin 2 / pin 3) are outputs too and copy RF2 / RF3;
       RC3 (pin 1) = input with weak pull-up.
       RF3 is also LED0 on the Nano (active low): LED0 lights while LIGHT_ALERT is 0.
       SW0 on RB4 (pull-up) still shows the help text. */
    ANSELD &= (uint8_t)~0x16;
    LATD   &= (uint8_t)~0x16;
    TRISD  &= (uint8_t)~0x16;
    ANSELC &= (uint8_t)~0x0C;
    LATC   &= (uint8_t)~0x04;
    TRISC  &= (uint8_t)~0x04;
    TRISC  |= 0x08;
    WPUC   |= 0x08;
    ANSELF &= (uint8_t)~0x0C;       /* RF2, RF3 digital                 */
    LATF   &= (uint8_t)~0x0C;       /* both low                         */
    TRISF  &= (uint8_t)~0x0C;       /* both outputs                     */
    ANSELB &= (uint8_t)~0x10;
    TRISB  |= 0x10;
    WPUB   |= 0x10;
}

#define YELLOW_ON()    (LATD |= 0x20)
#define YELLOW_OFF()   (LATD &= (uint8_t)~0x20)
#define YELLOW_TOGGLE() (LATD ^= 0x20)
#define RED_ON()       (LATC |= 0x20)
#define RED_OFF()      (LATC &= (uint8_t)~0x20)
#define BTN_PRESSED()  (!(PORTA & 0x20))      /* RA5, 0 = pressed */
#define TEMP_ALERT(x)  do { if (x) { LATF |= 0x04; LATD |= 0x02; } else { LATF &= (uint8_t)~0x04; LATD &= (uint8_t)~0x02; } } while (0)   /* RF2 (+ RD1) */
#define LIGHT_ALERT(x) do { if (x) { LATF |= 0x08; LATD |= 0x04; } else { LATF &= (uint8_t)~0x08; LATD &= (uint8_t)~0x04; } } while (0)   /* RF3 (+ RD2) */
#define HEARTBEAT(x)   do { if (x) LATD |= 0x10; else LATD &= (uint8_t)~0x10; } while (0)
#define UART_OUT(x)    do { if (x) LATC |= 0x04; else LATC &= (uint8_t)~0x04; } while (0)
#define UART_IN()      ((PORTC & 0x08) ? 1 : 0)
#define SW0_PRESSED()  (!(PORTB & 0x10))

/* -------------------------------------------------------------------
 *  DAC1 on RA2 (8-bit, VDD referenced)
 * ------------------------------------------------------------------- */
static void dac_init(void)
{
    DAC1DATL = 0;
    DAC1CON  = 0xA0;        /* EN=1, OE1=1 (RA2), PSS=VDD, NSS=VSS      */
}

static const uint8_t dac_steps[5] = { 0, 64, 128, 192, 255 };

/* -------------------------------------------------------------------
 *  NTC table: TDK B57164K0103 (10k), R/T curve 2904, B25/100 = 4300 K
 *  ratio = R_T / R_25 for -20 ... 80 C in 5 C steps
 * ------------------------------------------------------------------- */
#define NTC_T0     (-20)
#define NTC_STEP   5
static const float ntc_ratio[21] = {
    11.466f, 8.451f, 6.2927f, 4.7077f, 3.5563f, 2.7119f, 2.086f, 1.6204f,
    1.2683f, 1.0000f, 0.7942f, 0.63268f, 0.5074f, 0.41026f, 0.33363f,
    0.27243f, 0.2237f, 0.18459f, 0.15305f, 0.12755f, 0.10677f
};

/* temperature in C from the NTC resistance (ohms); returns -99 if out of table */
static float ntc_temp(float r_ntc)
{
    float ratio = r_ntc / 10000.0f;
    uint8_t i;
    if (ratio > ntc_ratio[0] || ratio < ntc_ratio[20]) {
        return -99.0f;
    }
    for (i = 0; i < 20; i++) {
        if (ratio >= ntc_ratio[i + 1]) {
            /* interpolate in log(ratio) between point i and i+1 */
            float l0 = log(ntc_ratio[i]);
            float l1 = log(ntc_ratio[i + 1]);
            float l  = log(ratio);
            float f  = (l0 - l) / (l0 - l1);
            return (float)(NTC_T0 + NTC_STEP * i) + (float)NTC_STEP * f;
        }
    }
    return -99.0f;
}

/* -------------------------------------------------------------------
 *  Screen output.  Two modes, key 'l' switches:
 *    block (default): one readable block per second with a reading number
 *                     on top; blocks stack up so you can scroll back.
 *    log:             one short line per second (easy to copy).
 * ------------------------------------------------------------------- */

static uint8_t log_mode = 0;
static uint8_t ribbon_mode = 'a';   /* 'a' automatic, '1' all high, '0' all low */
static uint8_t paused = 0;          /* 'p': stop printing, keep measuring */

static void help(void)
{
    uart_puts("\r\n=== Board D test ===\r\n");
    uart_puts("TEMP = RA4, LIGHT = RA1, BTN = RA5, DAC = RA2 (steps every 3 s)\r\n");
    uart_puts("Yellow LED blinks each second, red LED = hotter than 27 C.\r\n");
    uart_puts("LIGHT_ALERT (pin 3) = high while the LIGHT voltage is above 2.5 V.\r\n");
    uart_puts("Ribbon J1: 2 TEMP_ALERT (RF2), 3 LIGHT_ALERT (RF3), 5 HEARTBEAT (RD4),\r\n");
    uart_puts("           4 UART out (RC2), 1 UART in (RC3), 6 TEMP_LEVEL (DAC RA2), 8 GND\r\n");
    uart_puts("Keys: p = pause/continue printing, l = block/log mode,\r\n");
    uart_puts("      1 = ribbon outputs high, 0 = low, a = automatic, any other key = help.\r\n");
    uart_puts("(keys are read once a second - press once and wait)\r\n\r\n");
}

/* words for the light level, from the photocell resistance */
static const char *light_word(float r_ldr)
{
    if (r_ldr > 100000.0f) return "dark";
    if (r_ldr > 20000.0f)  return "dim";
    if (r_ldr > 4000.0f)   return "room light";
    return "bright";
}

void main(void)
{
    uint8_t  tick = 0, dac_i = 0;
    uint16_t reading = 0;
    float    vdd, v_temp, v_light, r_ntc, v_raw, r_ldr, t_c;
    uint16_t a_fvr, a_temp, a_light;

    pins_init();
    adc_init();
    dac_init();
    uart_init();
    delay_ms(200);
    help();

    while (1) {
        /* ---- help on key / SW0 ---- */
        if (SW0_PRESSED() || !U1FIFObits.RXBE) {
            uint8_t key = 0;
            while (!U1FIFObits.RXBE) {
                key = U1RXB;
            }
            if (key == '\r' || key == '\n' || key == ' ' || key == 0) {
                /* Enter / space: ignore (PuTTY may send them after a key) */
            } else if (key == 'p' || key == 'P') {
                paused = (uint8_t)!paused;
                uart_puts(paused ? "\r\n--- PAUSED (press p to continue) ---\r\n"
                                 : "\r\n--- running ---\r\n");
            } else if (key == 'l' || key == 'L') {
                log_mode = (uint8_t)!log_mode;
            } else if (key == '1' || key == '0' || key == 'a' || key == 'A') {
                ribbon_mode = (key == 'A') ? 'a' : key;
                uart_puts("\r\n--- ribbon mode: ");
                uart_puts(ribbon_mode == 'a' ? "automatic" : (ribbon_mode == '1' ? "ALL HIGH" : "ALL LOW"));
                uart_puts(" ---\r\n");
            } else {
                help();
            }
        }

        /* ---- DAC: new step every 3 s ---- */
        if (tick % 3 == 0) {
            DAC1DATL = dac_steps[dac_i];
            dac_i = (uint8_t)((dac_i + 1) % 5);
        }

        /* ---- measure ---- */
        a_fvr   = adc_read_avg(CH_FVR);
        a_temp  = adc_read_avg(CH_TEMP);
        a_light = adc_read_avg(CH_LIGHT);

        vdd = (a_fvr > 100) ? (2.048f * 4095.0f / (float)a_fvr) : 0.0f;
        v_temp  = vdd * (float)a_temp  / 4095.0f;
        v_light = vdd * (float)a_light / 4095.0f;

        /* ---- work out the numbers ---- */
        t_c = -99.0f; r_ntc = 0.0f; r_ldr = 0.0f;
        if (a_temp > 50 && a_temp < 4045) {
            r_ntc = R_NTC_PULLDOWN * (vdd - v_temp) / v_temp;     /* NTC on top, R7 below */
            t_c = ntc_temp(r_ntc);
        }
        if (a_light > 20 && a_light < 4000) {
            v_raw = v_light / LIGHT_GAIN;                            /* photocell node before the gain */
            r_ldr = R_LDR_PULLDOWN * (vdd - v_raw) / v_raw;          /* photocell on top, R3 below */
        }

        /* ---- ribbon outputs ---- */
        {
            uint8_t ta, la, hb, uo;
            if (ribbon_mode == '1')      { ta = la = hb = uo = 1; }
            else if (ribbon_mode == '0') { ta = la = hb = uo = 0; }
            else {
                ta = (t_c > -98.0f && t_c > TEMP_ALERT_C) ? 1 : 0;
                la = (v_light > LIGHT_ALERT_V) ? 1 : 0;
                hb = (uint8_t)((tick / 2) & 1);
                uo = 1;
            }
            TEMP_ALERT(ta); LIGHT_ALERT(la); HEARTBEAT(hb); UART_OUT(uo);
        }

        if (paused) {
            /* nothing printed; ribbon, LEDs and DAC keep running */
        } else if (log_mode) {
            /* ---- short scrolling line ---- */
            uart_put_u(reading);
            uart_puts(": T ");
            if (t_c > -98.0f) { uart_put_f1(t_c); uart_puts("C"); } else uart_puts("??");
            uart_puts("  L ");
            if (a_light >= 4000)    uart_puts("MAX");
            else if (a_light <= 20) uart_puts("zero");
            else { uart_put_ohms(r_ldr); uart_puts(" "); uart_puts(light_word(r_ldr)); }
            uart_puts("  BTN ");
            uart_puts(BTN_PRESSED() ? "down" : "up");
            uart_puts("  DAC ");
            uart_put_f2(vdd * (float)DAC1DATL / 256.0f);
            uart_puts("V  VDD ");
            uart_put_f2(vdd);
            uart_puts("V  RIB ");
            uart_putc((LATF & 0x04) ? '1' : '0');
            uart_putc((LATF & 0x08) ? '1' : '0');
            uart_putc((LATD & 0x10) ? '1' : '0');
            uart_putc((LATC & 0x04) ? '1' : '0');
            uart_puts(" in ");
            uart_putc(UART_IN() ? '1' : '0');
            uart_puts("\r\n");
        } else {
            /* ---- one block per second, scrolls ---- */
            uart_puts("\r\n=== reading ");
            uart_put_u(reading);
            uart_puts(" ===\r\n");
            uart_puts(" PIC supply  ");
            uart_put_f2(vdd);
            uart_puts(" V");
            if (vdd < 4.5f) uart_puts("   !! not 5 V - set the Nano target voltage to 5.0");
            uart_puts("\r\n ------------------------------------------------\r\n");

            uart_puts(" TEMP    ");
            uart_put_f2(v_temp);
            uart_puts(" V    ");
            if (t_c > -98.0f) {
                uart_put_f1(t_c);
                uart_puts(" C      (thermistor ");
                uart_put_ohms(r_ntc);
                uart_puts(")");
            } else if (a_temp <= 50 || a_temp >= 4045) {
                uart_puts("!! stuck at rail - check RT1 / R7 / U3C");
            } else {
                uart_puts("out of range");
            }
            uart_puts("\r\n");

            uart_puts(" LIGHT   ");
            uart_put_f2(v_light);
            uart_puts(" V    ");
            if (a_light >= 4000)    uart_puts("MAX - too bright for the gain, or wiring");
            else if (a_light <= 20) uart_puts("zero - covered, or check R2 / R3 / U3A / U3B");
            else { uart_puts(light_word(r_ldr)); uart_puts("      (photocell "); uart_put_ohms(r_ldr); uart_puts(")"); }
            uart_puts("\r\n");

            uart_puts(" BUTTON  ");
            uart_puts(BTN_PRESSED() ? "PRESSED" : "released");
            uart_puts("\r\n");

            uart_puts(" DAC out ");
            uart_put_f2(vdd * (float)DAC1DATL / 256.0f);
            uart_puts(" V    (TEMP_LEVEL, ribbon pin 6)\r\n");

            uart_puts(" RED LED ");
            uart_puts((t_c > -98.0f && t_c > TEMP_ALERT_C) ? "ON  (hotter than 27 C)" : "off (27 C or cooler)");
            uart_puts("\r\n");
            uart_puts(" RIBBON  pin2 TEMP_ALERT ");  uart_putc((LATF & 0x04) ? '1' : '0');
            uart_puts("   pin3 LIGHT_ALERT ");      uart_putc((LATF & 0x08) ? '1' : '0');
            uart_puts("   pin5 HEARTBEAT ");        uart_putc((LATD & 0x10) ? '1' : '0');
            uart_puts("\r\n         pin4 UART out ");   uart_putc((LATC & 0x04) ? '1' : '0');
            uart_puts("     pin1 UART in ");        uart_putc(UART_IN() ? '1' : '0');
            uart_puts("     mode: ");
            uart_puts(ribbon_mode == 'a' ? "automatic" : (ribbon_mode == '1' ? "ALL HIGH" : "ALL LOW"));
            uart_puts("\r\n ------------------------------------------------\r\n");
        }

        /* ---- LEDs ---- */
        YELLOW_TOGGLE();
        if (t_c > -98.0f && t_c > TEMP_ALERT_C) {   /* red = too hot (real temperature, */
            RED_ON();                               /* not the 1 / 0 test keys)         */
        } else {
            RED_OFF();
        }

        tick++;
        reading++;
        delay_ms(900);
    }
}
```
