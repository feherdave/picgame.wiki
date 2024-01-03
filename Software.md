# Basics

When delving into the realm of microcontrollers, we quickly encounter their inherent limitations: modest program memory, limited RAM, and a lack of built-in support for certain mathematical operations. Let's take a closer look at what the PIC16F627, the centerpiece of this project, brings to the table:

* 1 kW flash (program) memory
* 224 B RAM
* Stack depth: 8 (which will have consequences — more on this later)

Seems a bit modest, doesn't it? However, the PIC16F627 comes with some valuable hardware features that can be harnessed:

* 128 B EEPROM
* 2x 8-bit timers, 1x 16-bit timer
* CCP (Capture/Compare/PWM) module
* Internal 4 MHz oscillator
* Brownout reset / power-on reset

The last two features, in particular, are more hardware-centric, allowing us to streamline certain hardware aspects but these options must be set up using the so-called configuration bits which are then written to a special register during programming of the device.
As you've likely noticed, the project is coded in the C language, and all the examples will follow suit. The rationale behind choosing C is straightforward: at this level, it's notably user-friendly. It's easier to read and comprehend compared to assembly language. While another option could be C++, the truth is, the features offered by C++ aren't necessary for our purposes.
Now, let's delve into each of these hardware features and explore how they will assist us before reviewing specific parts of the software.

## EEPROM vs. constants

In almost every program, constant values are indispensable. These values remain unchanged throughout their lifetime and are typically defined using the 'const' keyword in C, as illustrated below:

<code>const char my_const = 5;</code>

However, this approach comes with a significant drawback: these constant values occupy space in our precious program memory. This is where EEPROM can offer a solution. We can designate variables with pre-set values using the 'eeprom' keyword. This signals to the compiler not to allocate them in program space; instead, they reside in EEPROM memory:

<code>eeprom char my_val = 5;</code>

It's worth noting that EEPROM memory usage differs from conventional RAM. It involves special instructions for reading and writing, and its performance is comparatively slower. Nevertheless, for our purposes, it proves to be an excellent solution.

## Timers and the CCP module

Timers, whether 8 or 16 bits wide, operate as simple modules: they continually count upward. This programmable counting capability is advantageous, especially when precision timing and interrupt triggering are crucial. In our context, Timer 0 takes center stage as the master event source for the system. It orchestrates the frequency for keypad column scanning, keypad evaluation, manages beeping times, and creates precise delays for screen scrolling in the trash truck game.

Upon every Timer 0 overflow, an interrupt is generated, invoking the Interrupt Service Routine (ISR). This is a pivotal moment, offering a brief window to seize control from the user program and attend to other system-related tasks. If the ISR is concise and the clock frequency is sufficiently high, it simulates a semblance of parallel processing. For instance, in the trash truck game, the screen scrolls smoothly at a constant speed while concurrently checking for keypresses, beeping on events, and flashing the LCD backlight in the event of an obstacle—with no system hangs.

Now, regarding beeping—essentially square wave generation in our case—it's crucial to maintain a constant frequency and duty cycle for a pleasant tone. Handling this within the main loop of the program would require constant switching on/off of an output, monopolizing processing time. Alternatively, incorporating it into an ISR poses the challenge of keeping it short and simple.

Enter the CCP (Capture/Compare/PWM) module, specifically using PWM mode. Although this mode occupies Timer 2, it poses no issue since we still have Timer 1 at our disposal for any future plans. With just two registers—CCPR1L and PR2—and the assistance of Timer 2, we can precisely configure the PWM period and duty cycle. While avoiding a deep dive into details here, comprehensive explanations and examples can be found in the PIC16F62X datasheet.

# The source and beyond

In this section, I aim to showcase the overall structure of the software, delve into specific parts, and offer insights into the rationale behind certain design choices.

To begin, let's revisit the earlier mention of the stack size being limited to 8. This size constraint dictates the maximum number of nested function calls. When a function is called, the previous Program Counter (PC) value is stored in the stack to guide the CPU on where to resume once the specific function completes, causing the Stack Pointer (SP) to increase. If the stack reaches its limit and another function call occurs, a stack overflow transpires. This situation resets the SP to 0, rendering the CPU unable to return to the initial point where the first function call happened, as the previous 8 'waypoints' are lost.

Thankfully, the compiler will warn us of potential nesting depth issues. To address this limitation, we have several solutions:

1. Re-design our software: check if we really need to use so much separate functions
2. Use <code>inline</code> functions
3. Use function macros (<code>#define</code>)

The problem with #2 is that it's only an advice to the compiler (which can be forced with __attribute__), moreover the free version of the XC compiler doesn't take care at all of inline functions. Although, e.g. in the LCD driver library I still used them in case someone like to reuse my code.
That's why I used solution #3 a lot, however it's not a very good practice. The biggest problems with it are that we lose type safety completely and since they are not real functions we have no return. Roughly speaking, they are just 'pasted' as is into our code during compile. Anyhow, at least it gives us some kind of encapsulation to make the code more readalbe and better structured.

## Custom libraries

There are a few custom libraries used in the project which of course are written by me. The first is for decoding the HW signals of the keypad (keypad.h) into the actual character, the second is for interfacing the LCD (lcd_hd44780.h).

### keypad.h

This is a pretty small library and quite project specific. It contains all the characters that present on the keypad in an array (eeprom_keys[] - these will be copied into RAM during init to make it easy to use), and the routine (kbd_eval()) for decoding the actually pressed key based on the column selection and the row sense signals:

<code>eeprom char eeprom_keys[] = "123A456B789C*0#D";</code>

<code>char kbd_eval(uint8_t row, uint8_t col);</code>

The kbd_eval() function doesn't directly access the actual PORT bytes so it could be reused in other projects. Only one thing to note is that value of _row_ argument is the raw value of the row sensing input port byte. That means that we must take into account disinct bits represent each row.

### lcd_hd44780.h

It's a tiny library written by me for interfacing any HD44780 compatible LCD using 4-bit mode. It can do the software init of the display - which is required to do when we are unable to fulfill the recommendations of the automatic hardware reset (I found it's better to do the make the LCD work stable)-, and can handle all the write commands supported by the driver. From read operations it supports only reading of BF (busy flag) but if not needed it can be switched off by commenting out `#define LCD_USE_BF`. But without BF check be aware that correct waiting times have to be used after each command for the LCD to work properly.
I don't want to dig too deep into the internals, so let's take a short look at what high level commands are used from the library:

`inline void LCD_init(void);` - Software initialisation of the LCD driver

`void LCD_putc(char chr);` - Puts one character at the current cursor position

`void LCD_puts(const char* str);` - Writes a null terminated string starting from the current cursor position

`void LCD_gotoxy(uint8_t x, uint8_t y);` - Sets cursor position

`#define LCDClearDisplay()` - Clears display

## Flowcharts, functions and friends

### General overview

### Initialisation

### The game menu

### Game A - Type'n'beep

### Game B - Trash truck drive

#### Pseudo-random tile generation

### Interrupt Service Routine (ISR)

