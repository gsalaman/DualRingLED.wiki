DualRingLED is built on top of the FastLED library; it uses the CRGB object to define colors.  You can pick a color by it's constant...here's a list of some of the more common colors:
* CRGB::Blue
* CRGB::Red
* CRGB::Yellow
* CRGB::Green
* CRGB::Purple
* CRGB::Orange


In addition, you can turn off an LED by setting it to CRGB::Black.  
A white LED can either be CRGB::White (VERY BRIGHT!!!) or CRGB::Grey (a little dimmer)

The full list can be found [here](http://fastled.io/docs/3.1/group___pixeltypes.html)


## Advanced notes

The CRGB type is actually a 24-bit value, where the most signifcant 2 bytes are the value for red, the middle two for yellow, and the last two for Blue.
