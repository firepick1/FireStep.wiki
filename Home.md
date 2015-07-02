### FireStep Stepper Library for Pythogorean Hodograph Curves

FireStep is an Arduino stepper library for FirePick Delta.
It requires an Atmega2560 or better.

* [[JSON Query by Example]]
* [[Stepper Calibration]]
* [[JSON Reference]]
* [[Delta-V-Stroke]]
* [[Display]]

Here are some videos of FireStep that demonstrate how smoothly,
gently and quickly it moves:

* [FireStep pong](https://www.youtube.com/watch?v=8J1oGlf6AdE)
* [FireStep flags](https://www.youtube.com/watch?v=iFprR51CGqE)

### Why not GCODE?
FireStep devotes precious memory for smooth path traversal
of complicated paths. Unfortunately, no memory is left for
GCODE interpretation. Instead of GCODE, FireStep relies entirely
on a versatile two-level JSON command structure inspired
by [TinyG](https://github.com/synthetos/TinyG/wiki/JSON-Details).

FireStep is primarily designed to support continuously accelerating
rapid pick and place (PnP) operations and should not be used 
for 3D printing, which requires a highly chatty GCODE protocol 
and constant feedrates. 

However, future versions of FireStep 
may support GCODE and/or 3D printing.

### Installation

1. Download the latest [FireStep release](https://github.com/firepick1/FireStep/releases)
1. Unzip release into your Arduino workspace folder. The zip file contains the Arduino sketch as well as required libraries.
1. Connect to your Arduino Mega2560 board via USB
1. Launch Arduino IDE and open `FireStep/FireStep.ino`
1. Compile and run your sketch
1. Use the Serial Monitor at `19200` baud. Faster baud rates are not supported at this time, although you will get faster rates with shorter USB cables.
1. [Calibrate your steppers](Stepper Calibration)
