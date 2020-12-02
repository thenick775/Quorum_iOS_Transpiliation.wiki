
 - Quorum's internal library code is looking for system fonts in the wrong location on iOS, causing freetype to generate an error when running on a physical device (fine on simulator)
 - Touch detection cuts out at the halfway point on the screen for objects in 3D as they move further away, this is a known bug in the Quorum source code
 - Initial background color of Physics2D game is not grey, but rather black, this may be slightly confusing if making a blank project with no objects