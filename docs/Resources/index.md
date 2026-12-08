
# Resources

## Overview

This page provides the final firmware project developed for my individual subsystem of Team 209's Automated Laundry Folding Device.

## Final MPLAB X Firmware Project

The firmware was developed using MPLAB X IDE and MPLAB Code Configurator (MCC) for the PIC18F57Q43 Curiosity Nano microcontroller.

The primary function of the firmware is to detect garment presence and initiate the automated folding process. When a garment is placed over the photoresistor, it blocks the surrounding light, resulting in a change in the analog voltage received by the microcontroller.

The microcontroller processes the conditioned analog signal through its analog-to-digital converter (ADC) to determine whether a garment is present. Once garment presence is detected, the microcontroller transmits a signal through UART communication to my teammate's motor control subsystem, instructing it to activate the motor and initiate the folding sequence.

This establishes communication between the garment detection and motor control subsystems, allowing the folding process to begin automatically based on sensor feedback.

## Microcontroller Source Code

The following source code was developed for the PIC18F57Q43 Curiosity Nano using MPLAB X IDE for communicating with teammate's board.

```c
#include <xc.h>
#include <stdint.h>
#include <stdbool.h>
#include "mcc_generated_files/system/system.h"
#include "mcc_generated_files/uart/uart1.h"

/* ======================= SETTINGS YOU CAN CHANGE ======================= */

/* Commands received from Board 1 (must match Board 1) */
#define CMD_NEAR          'N'
#define CMD_FAR           'F'

/* Commands sent to Board 1 (must match Board 1) */
#define CMD_DARK          '1'     /* motor ON  */
#define CMD_BRIGHT        '0'     /* motor OFF */

#define LIGHT_THRESHOLD   2048u

/* 1 = the reading goes UP when the photoresistor is covered.
 * 0 = the reading goes DOWN when covered.
 */
#define COVERED_READS_HIGHER  1

#define LOOP_DELAY_MS     1u
#define LIGHT_EVERY_MS    20u
#define SEND_EVERY_MS     100u
#define LINK_TIMEOUT_MS   500u

/* ======================================================================= */

#define IR_LED_ON()       (LATCbits.LATC4 = 1)
#define IR_LED_OFF()      (LATCbits.LATC4 = 0)
#define LIGHT_LED_ON()    (LATFbits.LATF3 = 0)
#define LIGHT_LED_OFF()   (LATFbits.LATF3 = 1)

/* Globals you can watch in MPLAB X */
volatile bool     ir_object_near = false;
volatile bool     is_dark        = false;
volatile uint16_t lightValue     = 0;

/* ----------------------------------------------------------------------- */

static void pins_init(void)
{
    /* RF1: UART1 RX, digital input */
    ANSELFbits.ANSELF1 = 0;
    TRISFbits.TRISF1   = 1;

    /* RC4: IR indicator LED, output, off */
    LATCbits.LATC4     = 0;
    ANSELCbits.ANSELC4 = 0;
    TRISCbits.TRISC4   = 0;

    /* RF3: on-board LED0, output, off (high) */
    LATFbits.LATF3     = 1;
    ANSELFbits.ANSELF3 = 0;
    TRISFbits.TRISF3   = 0;

    /* RA0: photoresistor, analog input */
    TRISAbits.TRISA0   = 1;
    ANSELAbits.ANSELA0 = 1;
}

static void adc_init(void)
{
    ADCON0 = 0x00;
    ADCON1 = 0x00;
    ADCON2 = 0x00;
    ADCON3 = 0x00;
    ADREF  = 0x00;
    ADPCH  = 0x00;
    ADPRE  = 0x00;
    ADCAP  = 0x00;
    ADACQH = 0x00;
    ADACQL = 0x20;
    ADCLK  = 0x00;
    ADCON0 = 0b10010100;
}

static uint16_t light_read(void)
{
    ADCON0bits.ADGO = 1;
    while (ADCON0bits.ADGO) { }
    return ((uint16_t)ADRESH << 8) | ADRESL;
}

/* Send the light state to Board 1 */
static void send_light_state(void)
{
    if (UART1_IsTxReady()) {
        UART1_Write(is_dark ? CMD_DARK : CMD_BRIGHT);
    }
}

/* Motor code goes in these later. */
static void ir_near(void)
{
    IR_LED_ON();
    ir_object_near = true;
    /* TODO motor_start() */
}

static void ir_far(void)
{
    IR_LED_OFF();
    ir_object_near = false;
    /* TODO motor_stop() */
}

/* ----------------------------------------------------------------------- */

int main(void)
{
    SYSTEM_Initialize();
    pins_init();
    adc_init();

    /* Self-test: RC4 LED and LED0 blink 3 times */
    for (uint8_t i = 0; i < 3; i++) {
        IR_LED_ON();
        LIGHT_LED_ON();
        __delay_ms(300);

        IR_LED_OFF();
        LIGHT_LED_OFF();
        __delay_ms(300);
    }

    uint16_t ms_since_command = LINK_TIMEOUT_MS;
    uint16_t ms_since_light   = 0;
    uint16_t ms_since_send    = 0;

    while (1)
    {
        /* Board 1's IR sensor -> RC4 LED */
        while (UART1_IsRxReady())
        {
            uint8_t c = UART1_Read();

            if (c == CMD_NEAR) {
                ms_since_command = 0;
                if (!ir_object_near) ir_near();
            } else if (c == CMD_FAR) {
                ms_since_command = 0;
                if (ir_object_near) ir_far();
            }
        }

        if (ms_since_command < LINK_TIMEOUT_MS) {
            ms_since_command += LOOP_DELAY_MS;
        } else if (ir_object_near) {
            ir_far();
        }

        /* Photoresistor -> Board 1's RF2 LED */
        ms_since_light += LOOP_DELAY_MS;

        if (ms_since_light >= LIGHT_EVERY_MS) {
            ms_since_light = 0;
            lightValue = light_read();

#if COVERED_READS_HIGHER
            bool dark_now = (lightValue > LIGHT_THRESHOLD);
#else
            bool dark_now = (lightValue < LIGHT_THRESHOLD);
#endif

            if (dark_now) LIGHT_LED_ON();
            else          LIGHT_LED_OFF();

            if (dark_now != is_dark) {
                is_dark = dark_now;
                send_light_state();
                ms_since_send = 0;
            }
        }

        ms_since_send += LOOP_DELAY_MS;

        if (ms_since_send >= SEND_EVERY_MS) {
            ms_since_send = 0;
            send_light_state();
        }

        __delay_ms(LOOP_DELAY_MS);
    }
}
```

## Subsystem Integration

The following image shows the physical connection between the individual subsystem boards for the Automated Laundry Folding Device.

![Connected Subsystem Boards](files/SubsystemConnected.jpg)

**Figure 1:** Physical integration of the individual subsystem boards for communication and coordinated operation.

## Project Download

The following ZIP file contains the final MPLAB X firmware project developed for my individual subsystem.

- [Download Final MPLAB X Project ZIP](files/Zarif_EGR304_Final_MPLABX.zip)

