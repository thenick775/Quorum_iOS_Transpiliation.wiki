
 - Quorum's internal library code is looking for system fonts in the wrong location, causing freetype to generate an error when running on a physical device (fine on simulator)
 - Touch detection cuts out at the halfway point on the screen for objects in 3D, this is a known bug in the Quorum Source code