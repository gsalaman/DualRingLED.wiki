Creates a streak in the inner ring, going in the counter-clockwise direction.  
** Prototype
makeInnerCounterClockwiseStreak( int streakSize, CRGB background, CRGB head );
** Description
The streak will be streakSize LEDs long, starting at the head color and fading into the background color.  Any remaining LEDs in the ring will also be set to background color.