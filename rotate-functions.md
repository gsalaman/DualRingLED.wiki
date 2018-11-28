DualRingLED provides for rotate functions in both the inner and outer ring.  You can rotate either ring in the clockwise direction or the counter-clockwise direction.

Under the hood, this function is doing a shift with roll-over for either the innerLEDs array or the outerLEDs array.  As the user, you don't need to worry about whether increasing array indexes mean going clockwise or counter-clockwise (especially since it's different for the inner and outer rings).  In addition, you don't have to do the roll-over math with the arrays...the function does it for you.  

Note that each of these functions rotates the ring by one "click"...if you want a bigger rotation, you can call the function multiple times.

## Prototypes:
### void rotateInnerClockwise( void );
### void rotateInnerCounterClockwise( void );
### void rotateOuterClockwise( void );
### void rotateOuterCounterClockwise( void );
