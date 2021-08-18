# Teensy Basics
NOTE: This workshop was previously designed for Arduino, but is completely compatible with Teensy. You will find, however, that most Arduino-compatible microcontrollers are practically similar.

## Introduction
Arduino is an open-source ecosystem for microcontrollers and their peripherals.
A microcontroller is essentially a tiny computer which can be programmed and interact with the outside world. Microcontrollers are typically programmed in C or C++ and their code is generally classified as “embedded software”. Most microcontrollers have direct access to I/O pins - electrical pins which can be set to output a specific voltage or read a specific voltage. In the context of electric vehicles, microcontrollers are an integral part of interpreting the state of the system, reading driver input, and performing actions according to what is needed. Although they don’t carry the brunt of any work, they are the logic which dictates how other systems operate. Our fuel cell vehicle, Maxwell, had 3 arduino-compatible microcontrollers to control various aspects of the car.
Arduino-style microcontrollers are generally suitable for prototyping only. Many of the same ideas and technologies extend to industrial and commercial settings, though.

If you’re already familiar with Arduinos and basic electronics, skip ahead to the challenges.  Otherwise, keep on reading.  And, of course, I highly recommend using Google when unsure about anything because if you have a question regarding Arduinos; Google is almost guaranteed to have the answer.

##Hardware
The standard Arduino board is an Arduino Uno, but we will be using an Teensy 3.1 instead as it is more space-efficient and has higher processing capabilities.  The Teensy has several “digital” and “analog” pins with several capabilities like PWM, touch sensing, and I2C.  A digital pin is one which can be either on or off - no in between.  Similarly, it can only read on or off - no in between.  An analog pin can be used just like a digital pin, but can also read the voltage of a pin kind of like a multimeter.

For a digital pin, on is typically either 3.3V or 5V when writing (5V for Arduino) and anywhere above 1.7V or so depending on the microcontroller (3.3V for Teensy).  Off is, of course, 0V.  For example, turning a pin on via
`digitalWrite( #, HIGH );`
causes the voltage of pin # to be 5V.  Likewise, reading a pin via
`int a = digitalRead( # );`
causes a to be 0 if pin # is below the threshold voltage or to be a 1 if pin # is above a threshold voltage.

<Insert wiring diagram for Teensy>

Important note: Although the Teensy 3.1 can only output 3.3V for `HIGH`, it can receive inputs of up to 5V. Anything past 5V, however, can damage the board.

## Software
One of the best things about Arduino is the super easy-to-use software.
Download the Arduino IDE software from https://www.arduino.cc/en/Main/Software
Upon launching it for the first time, you should be greeted with a “sketch” screen that looks something like this:

<screenshot>

If not, just click File -> New.
A sketch is just a C++ file in the Arduino IDE. Code starts running in “setup” and goes line by line sequentially.  Once it reaches the end of “setup”, it will move on to “loop” and go line by line. When it finished loop, it’ll just go back to the beginning of loop and repeat forever.

Most commands are fairly straightforward.  Here are some common, useful commands:
* `digitalWrite(#, HIGH/LOW)` - sets digital pin # high or low
* `digitalRead(#)` - reads whether digital pin # is high or low and returns 1 or 0 respectively
* `delay(###)` - waits for ### ms before proceeding to the next line
* `analogRead(#)` - reads the voltage of analog pin # on a scale from 0 to 1023 (linearly maps from 0 to 5V)
* `analogWrite(#, value)` - writes a “PWM” signal to pin # with duty cycle = value/1023

The best way to get acquainted with the language is to read a couple example Arduino programs and then write your own, Googling as you go.  Check out some of the example sketches in File->Examples->Basics to see how the flow of Arduino programs typically go. You can also find hundreds of pages of Arduino documentation and libraries here: https://www.arduino.cc/reference/en/libraries/.

## Wiring
Arduinos are pretty cheap - especially the Chinese knock-offs (or “clones” as people call them).  Don’t be afraid to just try something.  That said, there’s a couple things to always avoid:
* Never directly connect the GND, 5V, VIN, 3.3V, or any such power pins together.
*Try to avoid directly connecting any pin directly to any other pin - this is typically not something you would need to do anyway, but if you do, make sure you are not trying to digitalWrite different values to the same wire.  If possible, always put a resistor in the path between 2 otherwise linked pins (this includes a switch connected to GND on one side).
*Always unplug power (includes USB) when rewiring - not only can it break the Arduino, it can even break your laptop (this actually happened to last year’s president though in a slightly more bad-ass way)
*Never work with stripped wires dangling around - if any wires touch or touch a metal surface or anything like that, again you could be in a bad position.  Try to keep all wires securely socketed in a breadboard.  Avoid alligator clips when possible.

That said, the typical wiring tool people use when prototyping is called a breadboard and it looks like this:

<Insert breadboard images>

A breadboard has built-in wires to make your life easier.  You can see them in the picture on the right.  This way, you can plug a wire into a hole and plugging another wire into any of the other 4 connected holes is as if you’ve connected the two wires.  The images below show a breadboard implementation on the right of the circuit on the left.

<Insert wiring images>

Note that the sets of 5 connected holes are NOT connected across the center gap (i.e., sets of 5, not 10).  On most standard breadboards, two or more pairs of long paths go along the length of the breadboard for +5V and GND connections (indicated by the red and black lines on the top and bottom of the larger breadboard in the image with 2 breadboards)

When designing your circuits, consider searching online for circuits which accomplish similar goals if you’re not confident in your electrical skills, or ask us for help and we’d be glad to help you arrive at a circuit that’ll do what you want.







_Credits to Gerry Chen, September 2018_