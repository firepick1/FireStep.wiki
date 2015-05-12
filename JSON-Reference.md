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
	lh	| :pencil2:	| limit HIGH (default:false)
	tc	| --	| thread clock ticks (@64microseconds)
	v	| --	| JJJNN.PP version (JJJ:major, NN:minor, PP:patch)

### `dpy`: Display Attributes
FireStep has a customizable and [configurable display](Display).

 Attribute	| 	:pencil2:	| Description
 :---:	| :---:	| :---
	cb	| :pencil2:	| [camera blue level](Display) [0,255] 0 => display intensity
	cg	| :pencil2:	| [camera green level](Display) [0,255] 0 => display intensity
	cr	| :pencil2:	| [camera red level](Display) [0,255] 0 => display intensity
	dl	| :pencil2:	| [display level](Display) level (0:off, 127:default, 255:brightest)
	ds	| :pencil2:	| [displayed status](Display)

### Motor Attributes
FireStep can coordinate the movement of up to 4 motors simultaneously.
Each motor is mappable to one of six axes. The mapping can be changed
at any time, allowing you to control up to six axes. However,
do not map two motors to the same axis.

 Attribute	| :pencil2:	| Description
 :---:	| :---:	| :---
 ma	| :pencil2:	| motor axis (0:X, 1:Y, 2:Z, 3:a, 4:b, 5:c)

The initial motor mapping is:

 Motor	| :pencil2:	| Default	
 :---:	| :---:	| :---:	
 1am	| :pencil2:	| 0:X-axis
 2am	| :pencil2:	| 1:Y-axis
 3am	| :pencil2:	| 2:Z-axis
 4am	| :pencil2:	| 3:A-axis

### Axis Attributes
Axis defaults are given for each of the six axes (i.e., X,Y,Z,A,B,C):

 Attribute	| 	:pencil2:	| Default	| Description
 :---:	| :---:	| :---:	| :---
	dh	| :pencil2:	| false	| step direction (true:HIGH, false:LOW)
	en	| :pencil2:	| true	| enable/disable stepper
	ho	| :pencil2:	| 0	| homing microstep pulse coordinate
	is	| :pencil2:	| 80	| idle snooze enable-off power-save delay (microseconds)
	lb	| :pencil2:	| 16	| latch backoff from limit switch (microstep pulse count)
	lm	| :pencil2:	| false	| at maximum limit switch; affected by pinMax
	ln	| :pencil2:	| false	| at minimum limit switch; affected by pinMin
	mi	| :pencil2:	| 16	| microsteps 
	pd	| :pencil2:	| (pins.h)	| direction pin
	pe	| :pencil2:	| (pins.h)	| enable pin
	pm	| :pencil2:	| NOPIN	| maximum limit pin
	pn	| :pencil2:	| NOPIN	| minimum limit pin
	po	| :pencil2:	| 0	| stepper position (microstep pulse count)
	ps	| :pencil2:	| (pins.h)	| step pin
	sa	| :pencil2:	| 1.8	| step angle
	sd	| :pencil2:	| 80	| search pulse delay (microseconds)
	tm	| :pencil2:	| 10000	| step travel maximum (int16_t)
	tn	| :pencil2:	| 0	| step travel minimum (int16_t)
	ud	| :pencil2:	| 0	| minimum pulse microsecond delay (suggest >80 if microsteps=1)

### `spo`: Step Position
Step position is the number of pulses required to get to 
the current axis position.

 Attribute	| 	:pencil2:	| Default	| Description
 :---:	| :---:	| :---:	| :---
	x	| :pencil2:	| 0	| x-axis microstep position
	y	| :pencil2:	| 0	| y-axis microstep position
	z	| :pencil2:	| 0	| z-axis microstep position
	a	| :pencil2:	| 0	| a-axis microstep position
	b	| :pencil2:	| 0	| b-axis microstep position
	c	| :pencil2:	| 0	| c-axis microstep position

### `dvs`: Delta-Velocity Stroke
The [[Delta V Stroke]] coordinates motion from rest along a path
of 4 axes determined by the motor-axis mappings.

 Attribute	| 	:pencil2:	| Default	| Description
 :---:	| :---:	| :---:	| :---
	sc	| :pencil2:	| 1	| delta velocity scale
	us	| :pencil2:	| required	| planned traversal microseconds
	dp	| :pencil2:	| optional	| final relative microstep displacement (JSON array of 1-4 elements). Useful for exact final positioning if scale > 1
	s1	| :pencil2:	| required	| motor 1 JSON array of incremental velocity deltas
	s2	| :pencil2:	| (optional)	| motor 2 JSON array of incremental velocity deltas (same length as s1)
	s3	| :pencil2:	| (optional	| motor 3 JSON array of incremental velocity deltas (same length as s1)
	s4	| :pencil2:	| (optional)	| motor 4 JSON array of incremental velocity deltas (same length as s1)

NOTES:
* The JSON response has the same structure except that the s1-s4 attributes are replaced by the total step displacement

### `tst`: Tests and diagnostics
FireStep provides a set of commands that can be used for hardware testing and diagnosis.

### `tstrv:`[r1,r2,r3,r4] Repeatedly move steppers by given number of revolutions
Move stepper(s) by one revolution using microstep pulses determined by axis parameters
("en", "ln", "lm", "dh", "mi", "sa", "ud"). 
Recorded motor position will not change, but the test will be interrupted
by limit swtiches. Test repeats indefinitely until cancelled or interrupted. 
Positive revolutions provide feedback about stepper physical movement for increasing step position.
Negative revolutions alternate direction on each revolution and provide feedback about
stepper re-positioning over time.

 Parameter	| :pencil2:	| Required	| Description
 :---:	| :---:	| :---:	| | :---
	r1	| :pencil2:	| Required	| motor 1 revolutions per cycle (negative flips back and forth)
	r2	| :pencil2:	| Optional	| motor 2 revolutions per cycle (negative flips back and forth)
	r3	| :pencil2:	| Optional	| motor 3 revolutions per cycle (negative flips back and forth)
	r4	| :pencil2:	| Optional	| motor 4 revolutions per cycle (negative flips back and forth)

### `tstst:`[s1,s2,s3,s4] Send microstep pulses

 Parameter	| :pencil2:	| Required	| Description
 :---:	| :---:	| :---:	| | :---
	s1	| :pencil2:	| Required	| number of microstep pulses to send to motor 1 (negative inverts direction)
	s2	| :pencil2:	| Optional	| number of microstep pulses to send to motor 2 (negative inverts direction)
	s3	| :pencil2:	| Optional	| number of microstep pulses to send to motor 3 (negative inverts direction)
	s4	| :pencil2:	| Optional	| number of microstep pulses to send to motor 4 (negative inverts direction)

### See Also
* [[JSON-Query-by-Example]]
* [[JSON-Reference]]
* [[Delta-V-Stroke]]
