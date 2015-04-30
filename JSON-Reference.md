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
	b	| --	| build git commit hash (short version)
	fr	| --	| free ram in bytes
	li	| :pencil2:	| invert limit (false:HIGH, true:LOW)
	tc	| --	| thread clock ticks (@64microseconds)
	v	| --	| version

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
	ln	| :pencil2:	| false	| at minimum limit switch; affected by pinMin
	mi	| :pencil2:	| 16	| microsteps 
	pd	| :pencil2:	| 22,3,12,15,15,15	| direction pin
	pe	| :pencil2:	| 14,14,14,1,0,19	| enable pin
	pm	| :pencil2:	| TBD	| power management (1:on)
	pn	| :pencil2:	| 21,2,11,NOPIN,NOPIN,NOPIN	| minimum limit pin
	ps	| :pencil2:	| 23,4,13,20,20,20	| step pin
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
The delta-velocity stroke coordinates motion along a 4-axis path
specified by a series of acceleration increments over equal time intervals.
Each acceleration increment describes how much to change the current step velocity.
As an example, suppose we wish to traverse the following path along the x-axis:

 Ticks	| X	| V=dX	| dV	| Description
 :---:	| :---:	| :---:	| :---: | :---:
 1	| 0	| 0	| 0	| start position
 2	| 1	| 1	| 1	| accelerating
 3	| 4	| 3	| 2	| accelerating
 4	| 8	| 4	| 1	| accelerating
 5	| 12	| 4	| 0	| cruising
 6	| 15	| 3	| -1	| decelerating
 7	| 16	| 1	| -2	| decelerating
 8	| 17	| 0	| -1	| decelerating

### See Also
* [[JSON-Query-by-Example]]
* [[JSON-Reference]]
