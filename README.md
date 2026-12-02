TM1638 Logic Gate Demonstrator — Arduino Nano Tutorial

Turn a TM1638 LED display module into a hands-on logic gate demonstrator! In this tutorial, we wire up an Arduino Nano and use the TM1638's built-in buttons, LEDs, and 7-segment display to demonstrate AND, OR, and XOR gates in real time.

Press buttons to set logic inputs A and B, watch LED1 and LED2 show the input states, and see LED3 display the gate's output. Switch between gates with a single button press — no breadboard spaghetti required.

What you'll learn:

How to wire the TM1638 to an Arduino Nano (just 5 wires)

How to install and use the ErriezTM1638 library

How to read the module's 8 buttons and control the 8 LEDs

Why the physical button labels don't match the library's bit order — and how to fix it

How to implement AND, OR, and XOR logic in code

Momentary vs. toggle input modes for clearer teaching demos

Parts used:

Arduino Nano

TM1638 LED Display Module (8 buttons, 8 LEDs, 8-digit display)

5 jumper wires

ErriezTM1638 library (available on GitHub)

Wiring:

TM1638	Arduino Nano
VCC	5V
GND	GND
STB	D4
CLK	D2
DIO	D3
Chapters:
0:00 — Intro
0:30 — What you need
1:15 — The concept
2:00 — Button mapping explained
2:45 — The logic code
3:45 — Live demo (AND / OR / XOR)
4:45 — Toggle mode
5:30 — Wrap-up

Code and library:

ErriezTM1638 library: https://github.com/Erriez/ErriezTM1638

Full sketch included in the video — paste it into the Arduino IDE and upload.

If this tutorial helped you, subscribe and turn on notifications for more hands-on electronics builds. Drop a comment with the logic gate you'd like to see added next — NAND, NOR, or a full quiz mode!
