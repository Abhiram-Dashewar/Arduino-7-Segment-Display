# 7-Segment Display using Arduino Uno

A simple Arduino Uno project that displays digits 0 to 9 on a seven-segment display. Each digit is shown for one second, and the sequence repeats continuously.

## Project Preview

![Arduino 7-Segment Display Circuit](7-SegmentDisplay.png)

## Features

- Displays digits from 0 to 9.
- Uses seven output pins to control segments A to G.
- Shows each digit for one second.
- Repeats continuously.

## Components Required

- Arduino Uno
- Seven-segment display (or seven LEDs arranged as segments)
- 7 current-limiting resistors (typically 220 ohm to 330 ohm, one per segment)
- Breadboard
- Jumper wires
- USB cable

## Pin Connections

| Segment | Arduino Uno pin |
|---|---:|
| A | 2 |
| B | 3 |
| C | 4 |
| D | 5 |
| E | 6 |
| F | 7 |
| G | 8 |

Connect each segment through its own current-limiting resistor to the assigned Arduino pin.

**Display type:** This sketch uses active-HIGH segment patterns, so it is intended for a **common-cathode** display. Connect the common cathode pin(s) to GND. If using individual LEDs, use the correct polarity and one resistor per segment.

## Working

1. The Arduino configures pins 2 through 8 as outputs.
2. The program selects a digit from 0 to 9.
3. The lookup table turns the required segments ON and the others OFF.
4. The digit remains displayed for 1,000 milliseconds (one second).
5. The program moves to the next digit and repeats after 9.

## Arduino Code

Open [7SegmentDisplay.ino](7SegmentDisplay.ino) in the Arduino IDE.

## Upload Instructions

1. Open the sketch in the Arduino IDE.
2. Connect the Arduino Uno using a USB cable.
3. Select Tools > Board > Arduino Uno.
4. Select the correct port under Tools > Port.
5. Click Upload.

## Concepts Demonstrated

- Arduino digital output pins
- pinMode() and digitalWrite()
- Arrays and two-dimensional lookup tables
- for loops
- Timing with delay()
- Seven-segment digit representation

## Possible Improvements

- Add a push button to pause or reset the count.
- Change the counting speed.
- Add a second digit to build a two-digit counter.
- Use millis() instead of delay().

## Author

**Abhiram Dashewar**

- GitHub: [@Abhiram-Dashewar](https://github.com/Abhiram-Dashewar)

---

An educational project for learning Arduino and basic digital display control.
