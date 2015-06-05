### FireStep Stepper Library for Pythogorean Hodograph Curves

FireStep is an Arduino stepper library for FirePick Delta.
It requires an Atmega2560 or better.

* [[JSON Query by Example]]
* [[Stepper Calibration]]
* [[JSON Reference]]
* [[Delta-V-Stroke]]
* [[Display]]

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

1. Download the latest [firepick1/ph5 library](https://github.com/firepick1/ph5/releases)
1. Unzip **ph5** and copy it to your Arduino workspace *Libraries* folder
1. Download the latest [ArduinoJson/FireStep library](https://github.com/firepick1/ArduinoJson/releases/tag/v4.4-FireStep)
1. Unzip **ArduinoJson** and copy it to your Arduino workspace *Libraries* folder
