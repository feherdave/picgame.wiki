# Basics

When delving into the realm of microcontrollers, we quickly encounter their inherent limitations: modest program memory, limited RAM, and a lack of built-in support for certain mathematical operations. Let's take a closer look at what the PIC16F627, the centerpiece of this project, brings to the table:

* 1 kW flash (program) memory
* 224 B RAM
* Stack depth: 8 (which will have consequences—more on this later)

Seems a bit modest, doesn't it? However, the PIC16F627 comes with some valuable hardware features that can be harnessed:

* 128 B EEPROM
* 2x 8-bit timers, 1x 16-bit timer
* CCP/PWM module
* Internal 4 MHz oscillator
* Brownout reset / power-on reset

The last two features, in particular, are more hardware-centric, allowing us to streamline certain hardware aspects but these options must be set up using the so-called configuration bits.
Now, let's delve into each of these hardware features and explore how they will assist us. As you've likely noticed, the project is coded in the C language, and all the examples will follow suit. The rationale behind choosing C is straightforward: at this level, it's notably user-friendly. It's easier to read and comprehend compared to assembly language. While another option could be C++, the truth is, the features offered by C++ aren't necessary for our purposes.

## EEPROM vs. constants

## Timers and the CCP module