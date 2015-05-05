### Primary Attributes
FireStep JSON commands have the following primary attributes:

 Attribute	| Description
 :---:	| :---
 sys	| System Information
 spo	| Step Position
 1	| Motor 1
 2	| Motor 2
 3	| Motor 3
 4	| Motor 4
 x	| X-axis
 y	| Y-axis
 z	| Z-axis
 a	| A-axis
 b	| B-axis
 c	| C-axis

### `sys`: System Attributes

 Attribute	| 	:pencil2:	| Description
 :---:	| :---:	| :---
	fr	| --	| free ram in bytes
	li	| :pencil2:	| invert limit (false:HIGH, true:LOW)
	tc	| --	| thread clock ticks (@64microseconds)
	v	| --	| version

### `dpy`: Display Attributes
FireStep has a customizable and [configurable display](Display).

 Attribute	| 	:pencil2:	| Description
 :---:	| :---:	| :---
	cb	| :pencil2:	| [camera blue level](Display) [0,255] 0 => display intensity
	cg	| :pencil2:	| [camera green level](Display) [0,255] 0 => display intensity
	cr	| :pencil2:	| [camera red level](Display) [0,255] 0 => display intensity
	ds	| :pencil2:	| [displayed status](Display)
	dl	| :pencil2:	| [display level](Display) level (0:off, 127:default, 255:brightest)

### Motor Attributes
FireStep can coordinate the movement of up to 4 motors simultaneously.
Each motor is mappable to one of six axes. The mapping can be changed
at any time, allowing you to control up to six axes. However,
do not map two motors to the same axis.

 Attribute	| :pencil2:	| Description
 :---:	| :---:	| :---
 ma	| :pencil2:	| motor axis (0:X, 1:Y, 2:Z, 3:a, 4:b, 5:c)

The initial motor mapping is:

 Motor	| :pencil2:	| Default	| Description
 :---:	| :---:	| :---:	| :---
 1am	| :pencil2:	| 0 | X-axis
 2am	| :pencil2:	| 1 | Y-axis
 3am	| :pencil2:	| 2 | Z-axis
 4am	| :pencil2:	| 3 | A-axis

### Axis Attributes
Axis defaults are given for each of the six axes (i.e., X,Y,Z,A,B,C):

 Attribute	| 	:pencil2:	| Default	| Description
 :---:	| :---:	| :---:	| :---
	am	| :pencil2:	| 1	| axis mode (0:disable, 1:standard); affected by pinEnable; 
	in	| :pencil2:	| false	| invert step direction
	lm	| :pencil2:	| false	| at maximum limit switch; affected by pinMax
	ln	| :pencil2:	| false	| at minimum limit switch; affected by pinMin
	mi	| :pencil2:	| 16	| microsteps 
	pd	| :pencil2:	| 22,3,12,15,15,15	| direction pin
	pe	| :pencil2:	| 14,14,14,1,0,19	| enable pin
	pm	| :pencil2:	| NOPIN	| maximum limit pin
	pn	| :pencil2:	| NOPIN	| minimum limit pin
	ps	| :pencil2:	| 23,4,13,20,20,20	| step pin
	pw	| :pencil2:	| TBD	| power management (1:on)
	sa	| :pencil2:	| 1.8	| step angle
	tm	| :pencil2:	| 10000	| step travel maximum (int16_t)
	tn	| :pencil2:	| 0	| step travel minimum (int16_t)

### `spo`: Step Position
Step position is the number of pulses required to get to 
the current axis position.

 Attribute	| 	:pencil2:	| Default	| Description
 :---:	| :---:	| :---:	| :---
	x	| :pencil2:	| 0	| x-axis step position
	y	| :pencil2:	| 0	| y-axis step position
	z	| :pencil2:	| 0	| z-axis step position
	a	| :pencil2:	| 0	| a-axis step position
	b	| :pencil2:	| 0	| b-axis step position
	c	| :pencil2:	| 0	| c-axis step position

### `dvs`: Delta-Velocity Stroke
The [[Delta V Stroke]] coordinates motion along a path
of 4 axes determined by the motor-axis mappings.

 Attribute	| 	:pencil2:	| Default	| Description
 :---:	| :---:	| :---:	| :---
	sc	| :pencil2:	| 1	| delta velocity scale
	us	| :pencil2:	| required	| planned traversal microseconds
	dp	| :pencil2:	| required	| total step displacement (JSON array of 1-4 elements)
	s1	| :pencil2:	| required	| JSON array of incremental velocity deltas (motor 1)
	s2	| :pencil2:	| (no motion)	| JSON array of incremental velocity deltas (motor 2)
	s3	| :pencil2:	| (no motion)	| JSON array of incremental velocity deltas (motor 3)
	s4	| :pencil2:	| (no motion)	| JSON array of incremental velocity deltas (motor 4)

NOTES:
* When specified, all s1-s4 JSON arrays must be exactly the same length.
* The total step displacement provides exact positioning when scale > 1
* The JSON response has the same structure except that the s1-s4 attributes are replaced by the total step displacement

### See Also
* [[JSON-Query-by-Example]]
* [[JSON-Reference]]
* [[Delta-V-Stroke]]
