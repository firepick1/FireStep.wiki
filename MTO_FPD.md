### Machine Topology: FirePick Delta (MTO_FPD)
This document is an extension of the [JSON-Reference]
that details the JSON commands for `systo:1`, which is a *rotational delta*
machine having default dimensions for FirePick Delta.

### Cartesian coordinates
The MTO_FPD machine topology uses the Cartesian coordinate system for positioning.
The MTO_FPD origin is in the X0Y0 center of the machine with Z0
being the effector position when the pulley
arms are horizontal. 

The MTO_FPD primary motion area lies below the origin as Z decreases
from Z0 to a minimum of about Z-111.6. 
The XY range varies with Z and will shrink to zero with at the
minimum Z. For this reason, we will often position the workbed
above the minimum Z to increase the XY range to accommodate
large workpieces.

### Delta Dimensions
The rotational delta kinematic model uses the `dim` command to
get/set machine dimensions. The default is for FirePick Delta:

```JSON
{"dim":""}
```

 Attribute	| 	:pencil2:	| Default	| Description
 :---:	| :---:	| :---:	| :---
 re | :pencil2: | 270 | length of effector arms (mm)
 rf | :pencil2: | 90 | length of base pulley arms (mm)
 e | :pencil2: | 131.636 | effector equilateral triangle side (mm)
 f | :pencil2: | 190.526 | base equilateral triangle side (mm)
 gr | :pencil2: | 150/16 | gear ratio of delta pulley to drive pulley 
 ha1 | :pencil2: | -52.33 | homing limit switch #1 angle (degrees)
 ha2 | :pencil2: | -52.33 | homing limit switch #2 angle (degrees)
 ha3 | :pencil2: | -52.33 | homing limit switch #3 angle (degrees)
 mi | :pencil2: | 16 | number of microsteps in one stepper step 
 pd	| --	| --	| JSON array z-probe data archive 
 st | :pencil2: | 200 | number of stepper full steps in one revolution 

### General:`mpo` Motor Position
The MPO_FPD machine topology extends the `mpo` motor position command
with attributes for cartesian coordinates:

```JSON
{"mpo":""}
```

 Attribute	| 	:pencil2:	| Default	| Description
 :---:	| :---:	| :---:	| :---
	1	| :pencil2:	| current	| motor 1 axis position (pulses)
	2	| :pencil2:	| current	| motor 2 axis position (pulses)
	3	| :pencil2:	| current	| motor 3 axis position (pulses)
	4	| :pencil2:	| current	| motor 4 axis position (pulses)
	x	| --	| current	| Cartesian x-coordinate (mm)
	y	| --	| current	| Cartesian y-coordinate (mm)
	z	| --	| current	| Cartesian z-coordinate (mm)

As with the standard `mpo` command, setting a value does not
actually move

### Motion:`mov` Move To Position
FireStep supports simple direct motion via the `mov`
request, which can be used for positioning to a specified
coordinate. The `mov` request is not designed for
continuous complex path traversal. However, it can
be used to specify single moves easily.

 Attribute	| 	:pencil2:	| Default	| Description
 :---:	| :---:	| :---:	| :---
	1	| :pencil2:	| current	| RESERVED
	2	| :pencil2:	| current	| RESERVED
	3	| :pencil2:	| current	| RESERVED
	4	| :pencil2:	| current	| motor 4 position (pulses)
	x	| :pencil2:	| current	| X-axis absolute cartesian position 
	y	| :pencil2:	| current	| Y-axis absolute cartesian position
	z	| :pencil2:	| current	| Z-axis absolute cartesian position 
	a	| :pencil2:	| current	| A-axis position (must be mapped to a motor)
	b	| :pencil2:	| current	| B-axis position (must be mapped to a motor)
	c	| :pencil2:	| current	| C-axis position (must be mapped to a motor)
	lp	| --	| :arrow_right:	| number of loop() calls (for calculating pulses/loop)
	mv	| :pencil2:	| sysmv	| maximum velocity (pulses/second)
	pp	| --	| :arrow_right:	| peak rate (pulses/second)
	rx	| :pencil2:	| --	| X-axis relative cartesian position 
	ry	| :pencil2:	| --	| Y-axis relative cartesian position 
	rz	| :pencil2:	| --	| Z-axis relative cartesian position 
	sg	| :pencil2:	| 0	| number of segments in path (0:auto)
	ts	| --	| :arrow_right:	| actual stroke traversal time (seconds)
	tp	| --	| :arrow_right:	| planned stroke traversal time (seconds)
	tv	| :pencil2:	| systv	| seconds to reach maximum velocity

* :arrow_right: *output value only*

The short form of `mov` executes an immediate move on the specified axis
and omits statistics (e.g., `ts`). The following command therefore moves
to Z-10 (i.e., 10mm below origin) at the current XY.

```JSON
{"movz":-10}
```

### Motion:`prb` Probe To Position
FireStep can probe from the current position to a designated
position, stopping when the limit switch on the specified
probe pin triggers. The result returned specifies the stepper
coordinates at which the limit switch triggered. 
If the probe never contacts a surface, the command result status
**s** will be
[STATUS_PROBE_FAILED](https://github.com/firepick1/FireStep/blob/master/FireStep/Status.h).

Probes are directional and you can use any motor/axis combination
to specify the exact probing movement.
For best results, choose a probe destination that is orthogonal
to the probed surface. 

 Attribute	| 	:pencil2:	| Default	| Description
 :---:	| :---:	| :---:	| :---
	1	| :pencil2:	| no probe	| motor 1 probe destination (pulses)
	2	| :pencil2:	| no probe	| motor 2 probe destination (pulses)
	3	| :pencil2:	| no probe	| motor 3 probe destination (pulses)
	4	| :pencil2:	| no probe	| motor 4 probe destination (pulses)
	x	| :pencil2:	| no probe	| Cartesian X-axis probe destination (must be mapped to a motor)
	y	| :pencil2:	| no probe	| Cartesian Y-axis probe destination (must be mapped to a motor)
	z	| :pencil2:	| no probe	| Cartesian Z-axis probe destination (must be mapped to a motor)
	a	| :pencil2:	| no probe	| A-axis probe destination (must be mapped to a motor)
	b	| :pencil2:	| no probe	| B-axis probe destination (must be mapped to a motor)
	c	| :pencil2:	| no probe	| C-axis probe destination (must be mapped to a motor)
	ip	| :pencil2:	| false	| invert probe limit logic
	pn	| :pencil2:	| required	| probe limit switch pin
	sd	| :pencil2:	| syssd	| probe search pulse period (microseconds)

Typical probes will first move quickly to the probe starting position,
then immediately follow with the actual probe, which is slow and careful. 
Here is an example of a Z probe at the XY origin for FirePick Delta for a RAMPS1.4
FireStep using pin 2 as the limit switch:

```JSON
{"mov":{"x":0,"y":0,"z":0}}
{"prb":{"z":"", "pn":2}}
```

Sometimes you want to probe the same place multiple times to get an average.
Here we move to X55Y22 and probe three times using the short form of the command:

```JSON
{"mov":{"x":55,"y":22,"z":-55}}
{"prb":""}
{"movz":-55}
{"prb":""}
{"movz":-55}
{"prb":""}
```

##### Probe Data Archive
It's often useful to refer to prior probe data. For example, if we
z-probe a 9-point rectangular grid, we typically want random access to
the probe data. The `prbpd` attribute returns a JSON array of archived
z-probes, listed from most recent to oldest. Z-probe data archival
is automatic. In fact, FireStep calibration commands rely
on the archived probe data, so you can decouple probe data acquisition 
from probe data analysis.

### See Also
* [[JSON-Query-by-Example]]
* [[JSON-Reference]]
* [[MTO_RAW]]
