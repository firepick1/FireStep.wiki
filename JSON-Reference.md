### Primary Attributes
FireStep JSON commands have the following primary attributes:

 Attribute	| Description
 :---:	| :---
 sys	| System Information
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

 Attribute	| 	Updateable?	| Description
 :---:	| :---:	| :---
	b	| --	| build git commit hash (short version)
	fr	| --	| free ram in bytes
	li	| :white_check_mark:	| invert limit (false:HIGH, true:LOW)
	tc	| --	| thread clock ticks (@64microseconds)
	v	| --	| version

### Motor Attributes
FireStep can coordinate the movement of up to 4 motors simultaneously.
Each motor is mappable to one of six axes. The mapping can be changed
at any time, allowing you to control up to six axes. However,
do not map two motors to the same axis.

 Attribute	| Updateable?	| Description
 :---:	| :---:	| :---
 am	| :white_check_mark:	| axis map (0:X, 1:Y, 2:Z, 3:a, 4:b, 5:c)

The initial motor mapping is:

 Motor	| Value	| Description
 :---:	| :---:	| :---
 1am	| 0 | X-axis
 2am	| 1 | Y-axis
 3am	| 2 | Z-axis
 4am	| 3 | A-axis
