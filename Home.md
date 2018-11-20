## Overview
Two LED circles.
Controlled by one wire.
Hardware

Built on top of the FastLED library.

## Programming Flow:
Create a DualRingLED object, passing in the control pin.
###
Set up initial state of the lights, using the utility functions.
###
Make a "run" function, that will alter the lights each time through the loop.
###
Call the "run" function in the main loop.