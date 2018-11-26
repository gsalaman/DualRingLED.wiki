Creates a streak in the outer ring, going in the counter-clockwise direction.  
** Prototype
makeOuterCounterClockwiseStreak( int streakSize, CRGB background, CRGB head );
** Description
The streak will be streakSize LEDs long, starting at the head color and fading into the background color.  Any remaining LEDs in the ring will also be set to background color.