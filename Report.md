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

A full list of parts, their prices, and quantities, as well as a time estimation, can be found [here](https://github.com/juice-bar/Project-/wiki/Cost-Time-Tables).

## Design Process

### Pumping System
* For this project, 4 peristaltic pumps were run off a 12-volt power supply. Trying to run these pumps of the Arduino board would pull too much current and break the board. Instead, 4 Arduino pins were used to trigger each of the 4 pumps using a simple transistor circuit:
<img src="https://user-images.githubusercontent.com/33844817/57733180-e4e0e400-766c-11e9-9ae0-729350360ecc.jpg" data-canonical-src="Transistors" width="250" height="300" />

The Arduino pins connect to the ends of the resistors to trigger the transistors to open and let the 12-volt power supply through to the pumps. The pumps would be wired to connect to the 2 sides of the diode. This circuit allowed us to run all 4 pumps and our 2 DC motors from the same 12 volt supply using 6 Arduino pins (for each motor and pump).

### Keypad/LCD System
The system used both a 4x3 keypad membrane and an LCD display as the user's interface. These two components functioned properly for a prototyping standpoint but used up a combined total of 13 pins on the Arduino Mega board. If the system was commercialized something like a touchscreen display would be a better use of pin space, more user-friendly and more aesthetically pleasing. The keypad served as the input to the system. In total, the machine could produce 8 drinks and values for each were stored in keys '1-8'. Key '9' was reserved for a dispensement of powder and key '0' was used to activate the stirrer. After selecting a drink, or powder/stirring function, pressing '#' would confirm your order and begin dispensing your drink, while '*' terminates the selection and allows the user to select a new drink. This is done through two switch statements in the code. 

The LCD displays messages to the user dependant on which key is selected. The limiting factor of the LCD is its size, both physically and in written capability. It can only display a 16x2 amount of text, or 32 characters. Along with that, the display is difficult to read in some lighting and due to small text. Once more, a large touch screen display would be a much better tool used in a future design applications.

### Powder & Mixing System
One of the largest issues we came across when completing this project was the aspect of implementing protein powder into our drink dispenser. Our original plan was to have the protein powder dispense using an apparatus made from an up-cycled salt & pepper shaker like this:

<img src="https://media.giphy.com/media/UTB6khdKjAINPJSqSm/giphy.gif" data-canonical-src="Powder Inside" width="200" height="100" />

<img src="https://media.giphy.com/media/gGwLNUlFWqCOsXh0Y9/giphy.gif" data-canonical-src="Powder Outside" width="200" height="100" />

However, we ran into the issue that the protein powder would not fall simply due to gravity and that it needed something to agitate it. We solved this issue by inserting a dowel rod attached to a DC motor, wired exactly like peristaltic pumps above. The dowel rod had a wide piece of cardboard attached to the end that would spin 180 degrees, agitating the powder and causing a small amount to fall through a hole cut in the bottom of the container holding the powder, sending it into a funnel and into the cup. The final structure for the powder dispenser can be seen below.

<img src="https://i.imgur.com/3GUl9WH.jpg" data-canonical-src="Powder Dispenser" width="150" height="200" />

A downside to our powder dispenser was the inconsistency of which the powder was dispensed. When discussing this during our demo, one professional mentioned using an auger agitator, pictured below, in order to accurately dispense a consistent amount of powder

<img src="https://i.imgur.com/jZPzd11.jpg" data-canonical-src="Auger Agitator" width="200" height="250" />

To the left of the powder dispenser, you can see another pump and dowel rod, which operates the device that blends our beverages. For this, we brainstormed multiple ideas, including having the blender run inside the cup while the drink was being dispensed, or having a blender that only comes down when called upon, but we decided that the best bet for our prototype was to have the blender right next to the drink dispenser, as shown below.

<img src="https://i.imgur.com/T2cEf64.jpg" data-canonical-src="Powder Dispenser" width="300" height="200" />

The blender, to our surprise, was an extremely efficient and effective way to blend our drinks, and completely blended the powder into a liquid. It operates in the same way as the powder dispenser, using a DC motor, dowel rod, with the addition of a small whisk on the end. 

A downside of this was that the entire drink dispenser would shake once the blender was turned on, given the speed at which it operated. This caused an immense amount of powder to be unintentionally dumped out of the dispenser. Upon revisiting this project, we would likely add a twisting cap, like in the gifs above, that would open and close the hole containing the powder, operated by a servo motor. 



### Physical Structure
While not a part of the computer engineering, the chassis for our project did take a substantial effort to put together. The main frame is made of particleboard and shelf backing, held together with screws. This created a sturdy frame for us to enclose the project. I had designed the chassis to hold up to six 2-liter bottles side-by-side, so it ended up being much larger than needed. It could have been reduced in size greatly to accommodate a smaller space. The rest of the structure was made of cardboard, and a wire mesh surface was created to allow excess liquids to cleanly pass through into a waste bin. 

[The video showing off the project can be found here](https://youtu.be/gtb3rw8WiuU)

## Possible Improvements
* Add a servo motor to the powder dispenser to prevent excess powder from coming out.
* Implement an auger agitator to allow for a consistent amount of powder being dispensed.
* Decrease size of physical structure
* Implement an interactive touchscreen display.

 