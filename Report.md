## Project Overview
The purpose of this project was to create a "smart juice" machine that could be utilized at a gym or recreational center. The drink machine would allow you to enter your choice of drink and then dispense and mix that drink for you. The smart juice machine also has the capability of dispensing powder (protein powder, C4 powder). Adding the powder and mixing the drinks well were the main challenges of this project.

## Components used
* Diodes
* TIP120 NPN Transistors
* Keypad
* 12V Peristaltic pumps
* 12V Power Supply
* Resistors
* Potentiometer
* LCD display
* DC motor

## Design Process

### Pumping System
* For this project, 4 peristaltic pumps were ran off a 12 volt power supply. Trying to run these pumps of the Arduino board would pull too much current and break the board. Instead, 4 Arduino pins were used to trigger each of the 4 pumps using a simple transistor circuit:
![transistors](https://user-images.githubusercontent.com/33844817/57733180-e4e0e400-766c-11e9-9ae0-729350360ecc.jpg)

The arduino pins connect to the ends of the resistors to trigger the transistors to open and let the 12 volt power supply through to the pumps. The pumps would be wired to connect to the 2 sides of the diode. This circuit allowed us to run all 4 pumps and our 2 DC motors from the same 12 volt supply using 6 Arduino pins (for each motor and pump).

### Keypad/LCD System

### Powder System

### Physical Structure

https://youtu.be/OGRrOnM3m-0 (behind the scenes view)
## References
 