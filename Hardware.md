The hardware of the device is really simplistic. It can be powered by any kind of DC supply ranging from 3.5 to 5V (such as 3 x AA batteries, a 3.7V lithium battery, or any USB power bank), eliminating the need for a specific power supply unit (PSU). The microcontroller is configured to use its internal oscillator, which is precise enough for this purpose, eliminating the requirement for an external crystal. The entire circuitry around the microcontroller serves only three main functions (in descending order of complexity):
* interfacing the keypad
* interfacing the LCD
* interfacing the speaker

# Determining I/O's

The I/O requirements of connected devices are the following:

<table>
 <tr>
  <th>Device</th>
  <th>Signal</th>
  <th>Function</th>
  <th>Direction</th>  
 </tr>
 <tr>
  <td rowspan="8">Keypad</td>
  <td>CS #1</td>
  <td>Column select #1</td>
  <td>O</td>
 </tr>
 <tr>
  <td>CS #2</td>
  <td>Column select #2</td>
  <td>O</td>
 </tr>
 <tr>
  <td>CS #3</td>
  <td>Column select #3</td>
  <td>O</td>
 </tr>
 <tr>
  <td>CS #4</td>
  <td>Column select #4</td>
  <td>O</td>
 </tr>
 <tr>
  <td>RS #1</td>
  <td>Row sense #1</td>
  <td>I</td>
 </tr>
 <tr>
  <td>RS #2</td>
  <td>Row sense #2</td>
  <td>I</td>
 </tr>
 <tr>
  <td>RS #3</td>
  <td>Row sense #3</td>
  <td>I</td>
 </tr>
 <tr>
  <td>RS #4</td>
  <td>Row sense #4</td>
  <td>I</td>
 </tr>
 <tr>
  <td rowspan="8">LCD</td>
  <td>RS</td>
  <td>Register select</td>
  <td>O</td>
 </tr>
 <tr>
  <td>R/*W</td>
  <td>Read / *Write</td>
  <td>O</td>
 </tr>
 <tr>
  <td>E</td>
  <td>Enable</td>
  <td>O</td>
 </tr>
 <tr>
  <td>D7</td>
  <td>Data bit 7</td>
  <td>I/O</td>
 </tr>
 <tr>
  <td>D6</td>
  <td>Data bit 6</td>
  <td>I/O</td>
 </tr>
 <tr>
  <td>D5</td>
  <td>Data bit 5</td>
  <td>I/O</td>
 </tr>
 <tr>
  <td>D4</td>
  <td>Data bit 4</td>
  <td>I/O</td>
 </tr>
 <tr>
  <td>BL</td>
  <td>Back light control</td>
  <td>O</td>
 </tr>
 <tr>
  <td>Speaker</td>
  <td>SPK</td>
  <td>Pulse output</td>
  <td>O</td>
 </tr>
</table>

Sum requirement is 17 I/O pins but the problem is that PIC16F627 has only 16. To overcome this problem we must use a multiplexed signal for the keypad column selection. This will enable us to use only 2 outputs instead of 4 without losing functionality.
So with this in mind, let's modify the table and also add the corresponding I/O pins of the PIC:

<table>
 <tr>
  <th>Device</th>
  <th>Signal</th>
  <th>Function</th>
  <th>Direction</th>
  <th>Pin name (number)</th>
 </tr>
 <tr>
  <td rowspan="6">Keypad</td>
  <td>CSE #1</td>
  <td>Column select (encoded) #1</td>
  <td>O</td>
  <td>RB0 (6)</td>
 </tr>
 <tr>
  <td>CSE #2</td>
  <td>Column select (encoded) #2</td>
  <td>O</td>
  <td>RB1 (7)</td>
 </tr>
 <tr>
  <td>RS #1</td>
  <td>Row sense #1</td>
  <td>I</td>
  <td>RB4 (10)</td>
 </tr>
 <tr>
  <td>RS #2</td>
  <td>Row sense #2</td>
  <td>I</td>
  <td>RB5 (11)</td>
 </tr>
 <tr>
  <td>RS #3</td>
  <td>Row sense #3</td>
  <td>I</td>
  <td>RB6 (12)</td>
 </tr>
 <tr>
  <td>RS #4</td>
  <td>Row sense #4</td>
  <td>I</td>
  <td>RB7 (13)</td>
 </tr>
 <tr>
  <td rowspan="8">LCD</td>
  <td>RS</td>
  <td>Register select</td>
  <td>O</td>
  <td>RA4 (3)</td>
 </tr>
 <tr>
  <td>R/*W</td>
  <td>Read / *Write</td>
  <td>O</td>
  <td>RA7 (16)</td>
 </tr>
 <tr>
  <td>E</td>
  <td>Enable</td>
  <td>O</td>
  <td>RA6 (15)</td>
 </tr>
 <tr>
  <td>DB7</td>
  <td>Data bit 7</td>
  <td>I/O</td>
  <td>RA3 (2)</td>
 </tr>
 <tr>
  <td>DB6</td>
  <td>Data bit 6</td>
  <td>I/O</td>
  <td>RA2 (1)</td>
 </tr>
 <tr>
  <td>DB5</td>
  <td>Data bit 5</td>
  <td>I/O</td>
  <td>RA1 (18)</td>
 </tr>
 <tr>
  <td>DB4</td>
  <td>Data bit 4</td>
  <td>I/O</td>
  <td>RA0 (17)</td>
 </tr>
 <tr>
  <td>BL</td>
  <td>Back light control</td>
  <td>O</td>
  <td>RB2 (8)</td>
 </tr>
 <tr>
  <td>Speaker</td>
  <td>SPK</td>
  <td>Pulse output</td>
  <td>O</td>
  <td>RB3 (9)</td>
 </tr>
</table>

Now we are good to go, we even have one more spare pin, namely RA5. That happens to be the MCLR pin so we could use that for a reset signal but that's not neccessary. I will tell you later why.

# Interfacing the keypad

The keypad itself is a 4-column by 4-row rubber keypad. Scanning is achieved by cyclically applying a high-level voltage to each column, one at a time, and then checking the voltage on the row sense inputs. Once we identify the selected column and the high state row, determining the pressed character becomes straightforward.

To optimize I/O usage, I mentioned earlier that we're utilizing encoded signals. This is feasible because we have 4 columns, necessitating representation of 4 different states. We accomplish this using 2 binary signals (specifically RB1 & RB0 outputs) since their combinations result in exactly four distinct states:

|Column #|RB1|RB0|
|--------|---|---|
|0|0|0|
|1|0|1|
|2|1|0|
|3|1|1|

It's a simple mapping. The only challenge was solving the '2-to-4' conversion, which I addressed using the CD4028 BCD-to-decimal converter — a perfect fit for this task.
Have a look at the following time diagram on how it's working:

![picgame_cs_timediag](https://github.com/feherdave/picgame/assets/82935051/ca204646-d380-4466-af52-365741c827c5)

The only thing to watch out is that it has push-pull outputs, meaning if an output is in low state it sinks current! This becomes crucial when the user presses multiple keys simultaneously in the same row, like when '1' and 'A' are pressed together while row #1 is selected. In such cases, a short circuit could occur between two output pins of the CD4028, which is something we want to avoid. To prevent this issue, diodes have been added to all used outputs of the CD4028, inhibiting current flow 'backwards' to the decoder IC.

# Interfacing the LCD

For interfacing the LCD (actually the LCD driver) we are using several control signals (RS, R/W and E) and 4 pins of the data lines (DB7 to DB4, since we are using 4-bit communication mode). There's nothing really special about this. The only thing I found important is: because of 4-bit mode, DB3 to DB0 pins are not used. But they can't be just simply grounded because read operation is used for checking the busy flag (BF) of the driver (more details can be found on this signal in the HD44780 manual). In a nutshell: the BF tells whether the driver is finished with the latest command or not. So, when we select read operation then all data pins become outputs. And when this happens it's not a good idea to connect them directly to ground so there are some grounding resistors used.
For the backlight control there is a simple driver circuit with an NPN transistor which could be any other low signal or switching type or it could be even a MOSFET. Only the LED serial resistance (R11) value is important for the long life of the LCD backlight LED.

# Interfacing the speaker

The speaker, salvaged from an old PC case eons ago, serves the purpose of providing audible feedback by generating various beeping sounds at a moderate volume level. To accomplish this, we employ the PWM output of the PIC, generating square waves with an almost 50% duty cycle. These waves are channeled to the speaker through a resistor (R5) and a capacitor (C4). There's no complexity here — calculate the minimum acceptable resistor value to limit the output current within the PIC's specified limits - as if the resistor was the only load on the output. This value can then be adjusted (of course raised only) for desired sound levels. I've found 470 Ohms to be an effective choice. The capacitor functions as a DC decoupler and should have a high enough value to allow frequencies of 500 Hz and above to pass through. Practically any value within the microfarad range would suffice.