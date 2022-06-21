The present setup is tailored to the kind of experiment I needed it for and the microscopy stage we have available. Any other user will probably need a different geometry, so I'll only summarise the design ideas behind rather than being specific about the design. The design files are however available at TODO.

# Controller box

## Parts used
A short description of the parts used with some notes why they were chosen
* Arduino Mega
* [Adafruit 1.44" Color TFT LCD Display with MicroSD](https://www.adafruit.com/product/2088) (15 $)
* [Adafruit OLED 128x64](https://www.adafruit.com/product/938)
* 1 Power switch, 2 buttons, 1 5-way joystick
* Cable connectors ()
* Motor driver Plolu [DRV8834](https://www.pololu.com/product/2134)
* [LM4040](https://www.adafruit.com/product/2200) (7.5 $)- For a constant and known voltage supply for the voltage divider.
* Analog-to-digital converter [ADS1115](https://www.adafruit.com/product/1085)
* 4x 1uF Capacitor, ...
* 3x Thermistors Amphenol ()
* [Dual Motor Pololu Driver VNH5019] (https://www.pololu.com/product/2507)
* 2x Peltier devices (2x 50 EUR) ( CUI Devices, [CP604060395](https://eu.mouser.com/ProductDetail/CUI-Devices/CP604060395?qs=Cb2nCFKsA8rD9rJyfrs6oA%3D%3D) )
* Linear actuator (Nanotec [LGA201S06-A-TDBA-038](https://de.nanotec.com/produkte/2607-lga201s06-a-tdba-038) ) - desired small stepsize, small size and large travel
* Custom made stage head (see below)
* Custom made water cooling loop (see e.g. Heating cooling circulator or commercial GPU water coolers)
* Custom made enclosure

Estimated total cost of parts: 10 $.

## Wiring diagram


# Stage head

## Design reasoning

## Assembly
Thermal paste should be applied with a Razor blade.
Screws need to be tightened very slowly and carfully to not break the Peltier device. 

After assembly the setup must be tested for stability and tightness for several hours under realistic conditions. 

## Humidity protection
When working 

# Calibration

## Temperature measurement calibration
Temperatue is determined by measuring the resistance of the Thermistors and converting this into a temperature. In order to check the measurement the resistance of resistors should be checked. Measurement noise can be reduced by either adding appropriate capacitors, averaging measurements and shielding the wires.

## PID loop tuning

## Motor movement calibration