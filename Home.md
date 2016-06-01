See the code and README for this project [here](https://github.com/Daniel-Balch/Arduino-GPS-Interface).
# Arduino GPS Display Interface Project
___
### Original Proposal

Daniel Balch 
<br>ECE 387 C (Professor Yamuna Rajasekhar), Miami University
<br>Midterm Project Proposal
<br>26 February 2016

The general goal of this project is to connect a chip interface with an Arduino microcontroller, make use of its basic functions with existing code for the interface, and extend its functionality at both the software and hardware level using one's own code and a minor physical modification or add-on. I decided to use an Adafruit GPS Breakout chip interface for my project, and I intend to add an LCD display that came with my Arduino kit to display coordinates that the GPS provides. I will try to make use of existing code for operating the Breakout's GPS radio and using it to determine the device's geographic location, and will write my own code to display that location as coordinates on the LCD display.

### Development History and Design Details

All code used on the Arduino itself for this project is written in C. My two main programs are [GPS_Interface](https://github.com/Daniel-Balch/Arduino-GPS-Interface/blob/master/GPS_Interface_v1/GPS_Interface.c) and [GPS_Interface_v2](https://github.com/Daniel-Balch/Arduino-GPS-Interface/blob/master/GPS_Interface_v2/GPS_Interface_v2.c). For a large portion of the early stages of this project, I focused on developing the ability for my program to make command and query packets to send to the Adafruit Ultimate GPS Breakout 3 chip interface, related to its settings. I also wrote a lot of code to validate and correctly interpret any packets received from the GPS module, which would include responses to packets sent to it, as well as GPS data packets. Aside from having to get the packets formatted exactly right so that a checksum contained in them would be correct, this part not very difficult, despite being time-consuming. The command packets I am referring to are outlined in reference [1]. Later when I tested a lot of this code I had written, I found numerous bugs that I unfortunately did not have time to fix before a deadline. This led me to create version 2 of the code, which leaves all of the GPS module's settings alone and only attempts to read GPS data from the device.

On a small side note, when I soldered a pin header to the GPS module, I did kind of a messy job since it had been my first time soldering since early high school. I had originally intended to connect a pin socket to the header, so I arranged the header with the long end of the pins sticking upward from the module. But the socket I ordered would not fit because its spacing was off. At that point, the only other easy and reliable way I could think of to connect the module to my circuits was to plug it face-down into a breadboard. This would prove problematic, since the module's antenna is on its top side and it needs to be oriented face-up (in an outdoor location) for the best chance of getting a satellite position fix. I was ultimately able to work around this by placing it on the edge of a small breadboard, and taping that to a larger breadboard that held my other components.

After I had written much of the high-level code for my program, I began to focus more on the low-level aspects of correctly sending and receiving bytes from the Uno to the display and GPS module. I was able to determine that the GPS relies on UART communication, and got some idea of how it should function by looking at code from Adafruit's C++ library for the device.[2] I also found a USART library[3] written by the author of my embedded systems course textbook.[4] USART can usually be run in either synchronous or asynchronous (UART) mode, so I was in luck. However, I did not feel very confident about making use of the USART library because it looked like it would be difficult to implement correctly (and was). So I switched my focus to getting the LCD display working instead.

From the datasheet for the LCD module [5] and a webpage describing its pin connections [6], I connected the LCD module to the Uno. I quickly modified the arrangement, however, to have all LCD pins connected to Port B on the Uno. The pin connections I used are as follows (LCD pins on the left, Uno pins or other elements on the right):
<br><br>    -Pin 1: GND
<br>    -Pin 2: +5V
<br>    -Pin 3: middle pin of 10 k-ohm potentiometer (connected to +5V and GND)
<br>    -Pin 4: Pin 13
<br>    -Pin 5: GND
<br>    -Pin 6: Pin 12
<br>    -Pins 7-10 not connected
<br>    -Pin 11: Pin 11
<br>    -Pin 12: Pin 10
<br>    -Pin 13: Pin 9
<br>    -Pin 14: Pin 8
<br>    -Pin 15: 1 k-ohm resistor (later 2 resistor in parallel due to GPS module current draw) connected to +5 V
<br>    -Pin 16: GND

After wiring up the LCD display and reading about how to set its input, I realized that its communication protocol was so simple and flexible that I tried timing output to it using simple delay_ms and delay_us commands, which worked to my surprise (they do not offer very precise timing, but are okay for low baud rates). After figuring out how to write characters to it, I experimented with it for a while to move the cursor to the 2nd line on the display. Finally, since writing code to put together output bytes for each character that might be used on the display was beyond my abilities in C (especially after considering that the byte for each character would need to be split in half and reversed), I wrote a simple Java program to write a very long switch statement in C that would link the correct bytes with each character I might want sent to the display. I know this wasn't a very elegant solution, but it worked quite well, which was good enough for me, since I was hurrying to finish.

After reading through my AVR textbook[4] some more and poking around in the AVR C libraries on my computer, I was ready to make use of the USART library I mentioned earlier. All of the USART.h and USART.c files in my repository are slightly modified versions of the original code. I also modified setbaud.h on my computer to explicitly define what I believed were the correct CPU frequency for the Uno's atmega328p chip (16 MHz) and a baud rate compatible with the GPS (9600 baud). Physically connecting the GPS module was simple enough: I "cross-wired" RX and TX on the GPS module to the Uno's TX and RX (the rightmost pins on Port D), and otherwise only needed to connect +5V and GND. Unfortunately, while I was able to send and receive from the GPS, it seems as though the characters that the GPS was trying to send to the Uno were never interpreted correctly. In version 2 of my main code, I set the Uno to display the raw text from the GPS if it could not find valid packets in the data stream (in addition to lighting up a red LED I put on the breadboard), and the raw text mostly looked like a meaningless jumble of characters with a few numbers and commas here and there. Either the settings I used with the USART and setbaud code were wrong, the USART code itself is incompatible with the Uno, or my program was somehow causing the Uno to miss a lot of the bytes it was receiving. Admittedly, my code was not very sophisticated or I/O savvy, but I had almost no experience programming for low-level I/O applications, and also was a novice at C programming before starting this project. Even though I have not yet succeeded in my goal of getting the GPS data to be parsed and displayed correctly on the LCD, I feel that this project has been a huge learning experience for me with regard to C programming, microcontrollers, and implementing simple digital communication schemes.

### Demo Videos
These videos are fairly similar to each other, but my program "gives up" on getting good data sooner during the second video. This is indicated by the red LED I added turning on.
<br>[Demo I](https://youtu.be/vIerO2FV3bE)
<br>[Demo II](https://youtu.be/e_yyDcSpcCA)
### References
<br>[1] [MTK3339 Command Sheet](http://www.adafruit.com/datasheets/PMTK_A11.pdf)
<br>[2] [Adafruit GPS Library for Arduino](https://github.com/adafruit/Adafruit-GPS-Library/)
<br>[3] [Elliot Williams's AVR Library](https://github.com/hexagon5un/AVR-Programming)
<br>[4] Williams, Elliot. _Make: AVR Programming_. Maker Media, Inc: 2014, San Francisco, CA.
<br>[5] [LCM Module TC1602A-01T [Datasheet]](https://www.adafruit.com/datasheets/TC1602A-01T.pdf)
<br>[6] [LM1602C "Datasheet" (Pin Description)](http://www.datasheetcafe.com/lcm1602c-datasheet-pdf/)
<br>[7] [Adafruit Ultimate GPS Breakout 3](https://learn.adafruit.com/downloads/pdf/adafruit-ultimate-gps.pdf)
<br>[8] [GPS MCU Datasheet](http://www.adafruit.com/datasheets/GlobalTop-FGPMMOPA6H-Datasheet-V0A.pdf)
<br>[9] [GPS - NMEA sentence information](http://aprs.gids.nl/nmea/#rmc)
