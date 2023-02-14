# Version history
* v1.0.1 - Fixed a bug where movement speed in the negative direction was too fast.
* v1.0.0 - initial commit

# Planned features
* Temperature cycling mode
* Screensaver to minimize Pixel burn of the OLED screen (turn screen off after some time, re-activate at button press)
* save all variables to text file on SD card, not just motorposition

# Issues
## Code
* currently none recognized

## Stage head design and part selection
* The border below the cooling plate which fits the microscope stage opening could be removed. This would move the sample closer to the normal focal plane and might remove the need to work with parafocal extenders on the microscope objective.
* a linear actuator with encoder would solve many problems. The motor would always report its position and the safety checks to not drive to the end of the range could be omitted