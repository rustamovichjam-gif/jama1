# jama1
This is my secondproject in GIT-Hub and this is calculator with lcd screen and touchpad coded in C++
Arduino 4x4 Keypad + 16x2 LCD Calculator

Simple calculator project using an Arduino UNO, a 4×4 matrix keypad and a 16×2 character LCD.
Supports addition, subtraction, multiplication and integer division using keypad keys.

Features

Enter multi-digit integers.

Operations: A = +, B = -, C = *, D = /.

# acts as = (compute result).

* clears the current input (reset).

Results are shown on the 16×2 LCD.

Basic divide-by-zero protection (shows error and resets).

Hardware Required

Arduino UNO (or compatible)

4×4 matrix keypad

16×2 character LCD (HD44780-compatible)

10K potentiometer for LCD contrast (optional but recommended)

Jumper wires

Breadboard (optional)

Wiring / Pin mapping (as used in the code)

LCD (using LiquidCrystal with pins LiquidCrystal(rs, en, d4, d5, d6, d7)):

RS → Arduino 7

EN → Arduino 6

D4 → Arduino 5

D5 → Arduino 4

D6 → Arduino 3

D7 → Arduino 2

VSS → GND

VDD → 5V

VO → pot wiper (pot ends to 5V and GND)

RW → GND

(Backlight pins if present) → 5V (through resistor) and GND

Keypad (rows and columns matched to code):

Row pins → {9, 8, 10, 11} (connect to keypad row pins)

Column pins → {A0, A1, A2, A3} (connect to keypad column pins)

Note: Physical keypad pin order varies by model. If the mapping doesn't work, try permuting rows/cols until keys match expected characters.

Software / Libraries

Arduino IDE (1.8.x or newer)

Libraries:

Keypad (https://playground.arduino.cc/Code/Keypad/
)

LiquidCrystal (bundled with Arduino IDE)

Install Keypad via Library Manager if you don't have it.

Code

Use the calculator sketch you have (the one that contains #include <Keypad.h> and #include <LiquidCrystal.h>).
For convenience, here is the same sketch header (ensure you upload entire sketch from your editor):
