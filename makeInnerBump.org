Creates a bump in the inner ring  
** Prototype
makeInnerBump( int bumpSize, CRGB backgroundColor, CRGB bumpColor);
** Description
A bump starts with "bumpColor", and fades on either side into "backgroundColor".  Each side of the bump is of length "bumpSize", so bumpSize=3 will give a bump that is 7 LEDs long (3 on the left, then the bump, then 3 on the right).
