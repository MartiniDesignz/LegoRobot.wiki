## Setup
Import the library

`from ev3dev2.led import Leds`

Initialize the class

`led=Leds()`

## My functions
loff() | Leds off | Turns all of the leds off.

Llr() | left led red | Turns the left led red.

Llg() | left led green | Turns the left led green.

Rlr() | right led red | Turns the right led red.

Rlg() | right led green | Turns the right led green.

flash(t, s) | Flash LEDs for t (time in sec) at s(flashes per second)

fade(t) | Fade from red to green to red for t (time in sec)

## Raw Functions I used

use .set_color to change the an led.  The color can be a range from red to green. 

led.set_color( Which_Led, Color) 

Which_Led can be either 'RIGHT' or 'LEFT'.

Color is entered as a list (r, g) where r and g are values from 0 to 1.

### Example:
led.set_color('RIGHT', (0, 1)) is Bright Green
