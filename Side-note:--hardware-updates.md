So by now, you've probably noticed we've got two steps to getting the LEDs to show:
1. setting LEDs, either via various pre-defined functions, or directly in the array.  
2. calling "run" from the main loop.


Note that step 1 doesn't *actually* cause the led to light...it's just getting our program memory ready.  Step 2 is what actually does the heavy lifting...it uses the FastLED library to send signals down that yellow wire to the actual hardware, which causes the lights to turn on.


Step 2 is a tight hardware programming loop...for 40 LEDs, it takes about 1.5 milliseconds...and, for the advanced users out there, it locks interrupts durring this time.  This can affect serial drivers...for more info, you can read about it [here](https://github.com/FastLED/FastLED/wiki/Interrupt-problems)

