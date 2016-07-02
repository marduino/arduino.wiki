Welcome to the arduino wiki!

1. IR remote

Pins:

-2 and 3 of the IR receiver are in GND and +5 respectively

-1 of the IR receiver is connected through a 220-ohm resistor to pin 2 of the Arduino

-A green led is placed across pin 13 and GND on the Arduino to show when it is waiting for data

A quick summary of the Sony TV protocol:

-The whole set is 13 pulses long

-The first pulse, the start pulse, lasts about 2.4 ms (2400 microseconds)

-The following pulses are 1.2 ms (1200 microseconds) for a 1, 0.6 ms (600 microseconds) for a 0

-Each data pulse is about 0.3 ms (300 microseconds) apart

-Every set of 13 pulses is about 20-30 ms apart from each other, repeating when a button is held down


references

1. http://forum.arduino.cc/index.php/topic,17965.html

2. https://www.parallax.com/downloads
