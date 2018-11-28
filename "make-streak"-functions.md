A streak is similar to a comet...it has a head color, has a specified length, and fades into a tail color.  
A streak can be oriented in either the clockwise or counter-clockwise direction.  
These "make" functions will create the appropriate clockwise or counter-clockwise streak in either the inner ring or the outer ring, depending on which function you choose.  All remaining LEDs in that ring will be set to the background color.

## Prototypes:
### makeInnerClockwiseStreak( int streakSize, CRGB background, CRGB head );
### makeInnerCounterClockwiseStreak( int streakSize, CRGB background, CRGB head );
### makeOuterClockwiseStreak( int streakSize, CRGB background, CRGB head );
### makeOuterCounterClockwiseStreak( int streakSize, CRGB background, CRGB head );