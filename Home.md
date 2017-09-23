# Arduino ISP Pogo Pin Adapter

## Overview

The ISP (In-circuit Serial Programming) pogo pin adapter is geared toward hobbyists who love to design their own PCB's and program them with an Arduino! It is specifically designed for Atmel microcontrollers that are programmable via SPI ([Serial Peripheral Interface](https://learn.sparkfun.com/tutorials/serial-peripheral-interface-spi)) and is very useful for flashing the Arduino bootloader to the chip. The only thing you have to do is design your PCB with six test point pads placed in a standard 2x3 ISP configuration with 2.54mm (0.1") spacing.

You can order a loose kit or fully-assembled adapter [here](https://www.botletics.com/products/jmbmv09r6hr0xxgv70e3i7arfy8cz9)

## Supported Hardware

Below is a list of supported Atmel microcontrollers that can be programmed with Arduino IDE via SPI:

- ATtiny25/45/85
- ATtiny24/44/84
- ATtiny2313/4313
- ATmega48/88/168/328
- ATmega640/1280/2560

Keep in mind there are many other variants, but I've listed the most common and most supported ones. Most variants
vary in terms of flash memory. The first number indicates the flash memory size in KB. For example, ATtiny25 has 2KB
of flash, ATtiny45 has 4KB, and ATtiny85 has 8KB and is the most common.