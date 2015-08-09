### JSON Commands
FireStep relies on [JSON](http://json.org) requests to control stepper motion. 
JSON provides tremendous flexibility of expression using an
industry standard syntax. The JSON requests can be used to control
up to six axes (i.e., x,y,z,a,b,c) that can be individually mapped to one of four
virtual motors (i.e., 1,2,3,4) for synchronized motion.

Individual FireStep commands are JSON objects. In this example, we disable the *x* axis:

```JSON
{"xen":false}
```

FireStep also supports arrays of JSON commands, which are executed in sequence. 
In the following, FireStep executes two separate commands, which are combined
into a single JSON array for host computer convenience. 
First, FireStep will home three motors and set the homed stepper coordinates to
(-9000,-9000,-9000). Second, FireStep will move to stepper coordinate (0,0,0):

```JSON
[ {"hom":{"1":-9000,"2":-9000,"3":-9000}}, {"mov":{"1":0,"2":0,"3":0}} ]
```

### Raw Stepper Coordinates
Unlike other stepper drivers that automatically convert real-world
Cartesian coordinates to stepper pulse coordinates, 
FireStep works primarily with raw stepper coordinates. 
For example, position '1' is one microstep pulse away from position '2'.

Delta coordinate conversion has traditionally been treated
as an afterthought tacked onto existing Cartesian
drivers (e.g., Marlin). For Cartesian drivers,
there is close correspondence between stepper motion
and real-world effect. A Cartesian X-stepper 
moves the effector in the real-world X-direction.
This one-to-one approach does not work with the three-to-one
geometry of delta machines.

FireStep is designed for use with FirePick Delta,
which has a delta real-world coordinate system. For delta
machines, THREE steppers are normally required for movement
along a Cartesian real-world axis. We have noticed
that existing Cartesian stepper drivers don't really handle
delta coordinate conversion/movement quickly or smoothly. 
Cartesian drivers typically perform delta coordinate conversion
point by point in their motion planners. This piecemeal
approach functions, but not optimally, 
since it burdens the embedded MCU and
requires many commands to handle complex paths smoothly.
This verbose complexity suggests that a different approach
should be considered for delta machines.

FireStep abandons the point-by-point approach and 
focuses on paths for specifying movement. 
FireStep is stroke-based, not point-based, and
relies on a host computer for path
planning and delta conversion. Path calculation is
CPU intensive and not really suited for 
current embedded MCUs.
FireStep movement requests therefore specify strokes 
in raw stepper coordinates, not real-world coordinates.

### Flow Control
FireStep uses a simple line protocol for flow conrol. 
A JSON request occupies a single line.
The corresponding JSON response is also a single line by default
(except when pretty-printed) and is sent when FireStep
is ready for the next request.

Each FireStep JSON request is terminated by a line feed (i.e., "\n" or "\r\n").
JSON request are executed immediately upon receipt of the line feed
and will execute till done or cancelled by serial input.
Note that JSON request are not buffered--they are actually
terminated by new serial input. 
Upon request completion or cancellation, FireStep
will send a JSON response patterned after the JSON request.
For normal operation, host computers should therefore 
wait for the JSON response from FireStep
before sending the following request. 
Since empty request are ignored, this means that a
request can be cancelled at any time by sending a line feed.

FireStep is much less "chatty" than other stepper drivers, which
require a multitude of tiny requests (e.g., G0X1)
to laboriously specify movement in vast detail.
In contrast, FireStep supports
complex motion with single requests (e.g., `dvs`)
that rely on the flexibility of JSON to specify extensible parameters.
This design frees the MCU from the need for complex path planning
and serial input buffering, allowing it to focus on its
primary job of sending stepper pulses quickly and steadily.

### GCODE
For the reasons given above, FireStep does not implement GCODE. 
The memory required for GCODE motion planning and buffering conflicts
with FireStep's primary goal of supporting smooth, complex paths
using a single stroke.
FireStep uses memory for path storage and relies on a
host computer for path calculation and optimization.
Future embedded processors with enhanced CPUs may well allow
GCODE support in FireStep, but not at this time.

### Primary Attributes
Each FireStep JSON request has a two-level hierarchy of primary and
secondary attribute groups. The top-level primary attributes are:

 Category	| Attribute	| Description
 :---	| :---:	| :---
 Axis	| 1	| Motor 1
 Axis	| 2	| Motor 2
 Axis	| 3	| Motor 3
 Axis	| 4	| Motor 4
 Axis	| x	| X-axis
 Axis	| y	| Y-axis
 Axis	| z	| Z-axis
 Axis	| a	| A-axis
 Axis	| b	| B-axis
 Axis	| c	| C-axis
 General | cmt	| Comment
 General | dim	| Machine Dimensions ([[MTO_FPD]] only)
 General | dpy	| Display Configuration
 General | eep	| read/write EEPROM
 General | io	| read/write pin
 General | idl	| delay milliseconds
 General | mpo	| Motor Position
 General | msg	| Serial.println(text) 
 General | sys	| System Configuration
 General | tst	| Test and Calibrate
 Motion	| cal	| Calibrate ([[MTO_FPD]] only)
 Motion	| dvs	| Delta-V Stroke
 Motion	| hom	| Home
 Motion	| mov	| Move To Position
 Motion	| mrk	| Mark Position ([[MTO_FPD]] only)
 Motion	| prb	| Probe To Position
 Motion	| prbd	| Return Probe Data ([[MTO_FPD]] only)

For example, the `sys` primary attribute can be used to show system configuration:

```JSON
{"sys":""}
```

You can use secondary attributes for more precise 
[JSON queries](JSON-Query-by-Example)

```JSON
{"sys":{"v":""}}
```

### Axis:`1,2,3,4` Motor Mapping
FireStep can coordinate the movement of up to 4 virtual motors simultaneously.
Each motor is mappable to one of six axes. The mapping can be changed
at any time, allowing you to control all six axes. However,
do not map two motors to the same axis.

 Attribute	| :pencil2:	| Description
 :---:	| :---:	| :---
 ma	| :pencil2:	| motor axis (0:X, 1:Y, 2:Z, 3:a, 4:b, 5:c)

The initial motor mapping is:

 Motor	| :pencil2:	| Default	
 :---:	| :---:	| :---:	
 1ma	| :pencil2:	| 0:X-axis
 2ma	| :pencil2:	| 1:Y-axis
 3ma	| :pencil2:	| 2:Z-axis
 4ma	| :pencil2:	| 3:A-axis

 For example, we can map the fourth motor to the C axis:

 ```JSON
 {"4ma":5}
 ```

### Axis:`x,y,z,a,b,c` Axis Configuration
F1ireStep can drive up to six stepper axes (i.e., X,Y,Z,A,B,C).
Each axis supports the following configuration parameters:

 Attribute	| 	:pencil2:	| Default	| Description
 :---:	| :---:	| :---:	| :---
	dh	| :pencil2:	| true	| direction pin value for clockwise rotation (invert this to change direction) 
	en	| :pencil2:	| true	| enable/disable stepper. Disabled steppers are unpowered and free to rotate 
	ho	| :pencil2:	| 0	| homing position
	is	| :pencil2:	| 0	| idle snooze "cat nap" power-off delay (microseconds)
	lb	| :pencil2:	| **DEPRECATED**	| (see "syslb")
	lm	| :pencil2:	| false	| *pinMax* limit switch tripped
	ln	| :pencil2:	| false	| *pinMin* limit switch tripped
	mi	| :pencil2:	| 16&#x00b9;	| microsteps 
	pd	| :pencil2:	| [pins.h](https://github.com/firepick1/FireStep/blob/master/FireStep/pins.h)	| direction pin
	pe	| :pencil2:	| [pins.h](https://github.com/firepick1/FireStep/blob/master/FireStep/pins.h)	| enable pin (see *syslh*)
	pm	| :pencil2:	| NOPIN	| maximum limit pin
	pn	| :pencil2:	| NOPIN	| minimum limit pin
	po	| :pencil2:	| 0	| stepper position 
	ps	| :pencil2:	| [pins.h](https://github.com/firepick1/FireStep/blob/master/FireStep/pins.h)	| step pin
	sa	| :pencil2:	| 1.8&#x00b9;	| step angle
	tm	| :pencil2:	| 32000	| step travel maximum limit (int16_t)
	tn	| :pencil2:	| -32000	| step travel minimum limit (int16_t)
	to	| :pencil2:	| 0 | machine topology (0:[[MTO_RAW]], 1:[[MTO_FPD]])
	ud	| :pencil2:	| 0	| pulse-to-pulse microsecond delay (suggest >80 if microsteps=1)

* &#x00B9; *attributes are only used for* `tstrv`

### General:`dpy` Display Configuration
FireStep has a customizable and [configurable display](Display). The default
driver is for a [16-LED NeoPixel ring](https://www.adafruit.com/products/1463).
All display drivers must support the following display configuration attributes:

 Attribute	| 	:pencil2:	| Description
 :---:	| :---:	| :---
	cb	| :pencil2:	| [camera blue level](Display) [0,255] 0 => display intensity
	cg	| :pencil2:	| [camera green level](Display) [0,255] 0 => display intensity
	cr	| :pencil2:	| [camera red level](Display) [0,255] 0 => display intensity
	dl	| :pencil2:	| [display level](Display) level (0:off, 127:default, 255:brightest)
	ds	| :pencil2:	| [displayed status](Display)

### General:`eep` Read/Write EEPROM
FireStep values reset on startup. If you made configuration changes, they
will be lost.

The Arduino Mega2560 has 4096 bytes of EEPROM that will persist
through power-off cycles.  To save configuration values more permanently,
you will need to write them to the EEPROM. The `eep` command lets you
read/write EEPROM. 

Here we write "hello" to EEPROM address 1000:

```JSON
{"eep1000":"hello"}
```

Using the standard FireStep JSON query syntax, we read two EEPROM addresses:

```JSON
{"eep":{"1000":"","2000":""}}
```

##### EEPROM boot addresses
Some EEPROM addresses are reserved for JSON commands to be executed
on startup. 

**EEPROM address 0 is special.** 
If you write a JSON string to EEPROM address 0, it will be executed when
FireStep starts up. This is the system boot area reserved for FireStep
calibration commands and persistent system configurations.

**EEPROM address 2000 is special by default.**
If you write a JSON string to EEPROM address 2000, it will be executed when
FireStep starts up AFTER the EEPROM address 0 commands. This is the **user EEPROM**
area. The user EEPROM area is ideal for homing on startup, etc. 
The default value for the user EEPROM address is 2000, but you can reconfigure
it by setting `syseu` if you need more than 2048 end user EEPROM bytes.

Let's create an EEPROM boot startup command to set the pin
configuration for RAMPS and return
the FireStep version--notice that JSON strings have quotes,
which need to be escaped with backslash:

```JSON
{"eep":{"0":"{\"syspc\":2,\"sysv\":\"\"}}"}
```

More conveniently, you can avoid those backslashes and just type in the JSON object or
array of your startup command. FireStep will convert your JSON
to an EEPROM string automatically:

```JSON
{"eep0":{"syspc":2,"sysv":""}}
```

FireStep startup commands are quite useful for putting your machine into 
a known configuration. Often, you will want multiple setup commands.
Use a JSON array to combine multiple setup commands into a single command.
Here we set the pin configuration for EMC02, home the effector and move it
to the origin. These commands will be executed on every system restart,
even after FireStep itself is updated:

```JSON
{"eep0":[{"syspc":1},{"hom":{"1":-1000,"2":-1000,"3":-1000}},{"mov":{"1":0,"2":0,"3":0}}]}
```

 Attribute	| 	:pencil2:	| Description
 :---:	| :---:	| :---
	AAA	| :pencil2:	| read/write EEPROM address AAA
	!AAA	| :pencil2:	| execute value as JSON command and read/write EEPROM address AAA

Although the EEPROM is large, the FireStep JSON RAM buffer is not. Limit your
EEPROM strings to less than 512 bytes each and you'll be fine.

##### !Evaluate and store
To save configurations to EEPROM, we can use the `eep!` command, which
executes the JSON value as a command and saves the result. For example,
suppose that we want to query and save 
the current value of maximum velocity to eeprom
so that it will be the only configuration value restored on startup:

```JSON
{"eep!0":{"sysmv":""}}
```

If "sysmv" is currently 16000, then the above command is equivalent to:

```JSON
{"eep!0":{"sysmv":16000}}
```

The *evaluate and store* form of the `eep` command should only be used
for configuration commands. It should NOT be used for movement commands
such as `mov` and `prb`.
For example, the following example is fine because it 
consists entirely of configurations commands: 

```JSON
{"eep!0":[{"sys":""},{"x":""},{"y":""},{"z":""}]}
```

### General:`io` Read/Write Pin
You can read or write the value of a digital pin.
Here we set the value of digital pin 22 using
the `io` short form:

```JSON
{"iod22":true}
```

With the long form of `io`, you can read/write multiple pins.
Here we clear digital pin 22 and read digital pin 23:

```JSON
{"io":{"d22":0, "d23":""}}
```

You cannot read/write any of the core pins (e.g., axis
step pin).

 Attribute	| 	:pencil2:	| Description
 :---:	| :---:	| :---
	dNNN	| :pencil2:	| read/write digital pin NNN
	aNNN	| :pencil2:	| read/write analog pin NNN (UNTESTED)

### General:`mpo` Motor Position
The `mpo` command provides machine position. Example:

```JSON
{"mpo":""}
```

Although rarely used, you can set the motor position as well. 
Setting the motor position does
not move any stepper, it just changes the coordinates.
See `mov` for comparison.

The `mpo` command is implemented differently for each machine topology:

* [MTO_RAW](https://github.com/firepick1/FireStep/wiki/MTO_RAW#generalmpo-motor-position)
* [MTO_FPD](https://github.com/firepick1/FireStep/wiki/MTO_FPD#generalmpo-motor-position)

### General:`sys` System Configuration
The `sys` group provides general system information and some
configuration capabilities:

 Attribute	| 	:pencil2:	| Default | Description
 :---:	| :---:	| :---:	| :---
	as	| :pencil2:	| false | auto-sync configuration to EEPROM
	eu	| --	| 2000 | end user EEPROM commands 
	fr	| --	| -- | free ram in bytes
	hp	| :pencil2:	| 3 | homing pulse group size (i.e., homing speed)
	jp	| :pencil2:	| false | JSON pretty print (see below)
	lb	| :pencil2:	| 200 | latch backoff from limit switch (pulses)
	lh	| :pencil2:	| false | limit tripped when HIGH 
	mo	| :pencil2:	| 0 | JSON output mode (see below)
	mv	| :pencil2:	| 12800 | maximum velocity (pulses/second)
	pc	| :pencil2:	| 1 | [dynamic pin configuration](https://github.com/firepick1/FireStep/blob/master/FireStep/pins.h) (0:NOPIN; 1:EMC02, 2:RAMPS-1.4)
	pi	| :pencil2: | (see pc) | display information/status pin (e.g., NeoPixel)
	sd	| :pencil2:	| 800 | minimum search pulse period for homing/probing (microseconds)
	tc	| --	| -- | thread clock ticks (@64microseconds)
	tv	| --	| 0.35 | time to maximum velocity (seconds)
	v	| --	| JJJNN.PP | version (JJJ:major, NN:minor, PP:patch)

##### Configuration Auto-sync 
FireStep configuration is normally reset on startup. This provides
consistent startup behavior and assumes that the FireStep client 
(e.g., OpenPnP) wishes to have complete control over the configuration.

You can also create and save your own custom configuration 
by turning on *configuration auto-sync to EEPROM*: 

```JSON
{"sysas":true}
```

Auto-sync will save almost 1KB of JSON configuration information
to EEPROM address 0. When FireStep restarts it will automatically restore 
your custom configuration. In addition, with auto-sync enabled, FireStep
will track machine configuration changes an update EEPROM 
when the machine is idle. You can review your custom configuration:

```JSON
{"eep0":""}
```

To temporarily disable auto-sync, you can set `sysas:false`. This will
turn off the auto-sync to EEPROM while FireStep is running, 
but auto-sync will be restored on system startup because
the EEPROM still has your custom configuration with `sysas:true`. 
To permanently disable auto-sync,
you will therefore need to clear EEPROM 0 by writing a space to that address.

```JSON
{"sysas":false, "eep0":" "}
```

Given all the individual machine differences, we do recommend turning on auto-sync.
In fact, auto-sync is automatically enabled for auto-calibration.

##### JSON Output
You can customize JSON output:

* `"sysjp":true` will pretty print and indent the JSON response. This is useful when you type FireStep commands directly.
* `"sysmo":1` will emit the JSON responses for each command in a JSON command array. Normally, only the last array response is emitted. This mode can be therefore be useful for debugging JSON command arrays. It might also be useful for certain clients, who can detect the final response by checking the "t" attribute.

### General:`tst` Testing and Diagnosis
When setting up a new CNC system, it is helpful to have a way to
exercise steppers precisely for tasks such as verifying pin assignments,
tuning stepper driver trimpots, etc.
FireStep provides a set of requests that can be used for such hardware testing and diagnosis.

#### `tstrv:`[r1,r2,r3,r4] Move steppers by one revolution
Use the `tstrv` request to repeatedly move stepper(s) by one or more revolutions.
This lets you inspect the effect of configuring various axis parameters
(e.g., "en", "dh", "mi", "sa", "ud"). 
Internal axis motor positions will not change during the test, and travel 
min/max limits will therefore not interrupt motion.
However, the test will be interrupted by limit switches. 
Specifying a positive number of revolutions provides feedback about stepper 
physical movement for increasing step position.
Specifiying negative revolutions causes FireStep to
alternate direction on each revolution, which can provide
information about direction reversal.

```Text
WARNING: This test repeats indefinitely until cancelled or interrupted. 
Disconnect all motor belts before sending this command. Failure to do 
so may damage your machine.
```

 Parameter	| :pencil2:	| Required	| Description
 :---:	| :---:	| :---:	| :---
	r1	| :pencil2:	| Required	| motor 1 revolutions per cycle 
	r2	| :pencil2:	| Optional	| motor 2 revolutions per cycle
	r3	| :pencil2:	| Optional	| motor 3 revolutions per cycle
	r4	| :pencil2:	| Optional	| motor 4 revolutions per cycle

Use the following test to check that all motors are turning clockwise, and
that the *step* pins work. Each motor will spin a different amount so that
you can distinguish one motor from another:

```JSON
{"tstrv":[1,2,3]}
```

Use the following test to check that the *direction* pin for each motor
functions properly. Each motor will spin a different amount so that
you can distinguish one motor from another. The motors will alternate
directions:

```JSON
{"tstrv":[-1,-2,-3]}
```

#### `tstph:` Test PHFeed
The [tstph](tstph) command continuously sends out pulses 
for traversing a PH5Curve using a PHFeed to all enabled motor axes.

```Text
WARNING: This test repeats indefinitely until cancelled or interrupted. 
Disconnect all motor belts before sending this command. Failure to do 
so may damage your machine.
```

 Parameter	| :pencil2:	| Default	| Description
 :---:	| :---:	| :---:	| :---
	lp	| --	| :arrow_right:	| number of loop() calls (for calculating pulses/loop)
	mv	| :pencil2:	| sysmv	| maximum velocity (pulses/second).
	pp	| --	| :arrow_right:	| peak rate (pulses/second)
	pu	| :pencil2:	| 6400	| number of pulses in path
	sg	| :pencil2:	| 0	| number of segments in path (0:auto)
	ts	| --	| :arrow_right:	| actual stroke traversal time (seconds)
	tp	| --	| :arrow_right:	| planned stroke traversal time (seconds)
	tv	| :pencil2:	| systv	| seconds to reach maximum velocity 

* :arrow_right: *output value only*

You can accelerate faster by decreasing **tv** and/or increasing **mv**. 
Practically speaking, conventional steppers become erratic at 
20-22kHz without any load (performance degrades with increased load).
Likewise, decreasing **tv** leads to greater forces, roughness and 
loss of precision. FireStep will automatically adjust actual stroke
velocity and acceleration time according to stroke length. Specifically,
shorter strokes will maintain the maximum acceleration force implied
by **mv/tv**, even though they may never attain the 
specified maximum velocity.

Use the following test for tuning your stepper driver trimpots.
The varying velocity of the PH curve used by this test will
exercise the stepper thoroughly. You can also use this test
to maximum no-load velocity for each stepper.

```JSON
{"tstph":{"tv":0.35,"mv":16000}}
```

#### `tstsp:`[p1,p2,p3,p4] Send microstep pulses
Send specified number of pulses to given motors. This can help diagnose
pulse delay issues.

 Parameter	| :pencil2:	| Required	| Description
 :---:	| :---:	| :---:	| :---
	p1	| :pencil2:	| Required	| number of pulses to send to motor 1
	p2	| :pencil2:	| Optional	| number of pulses to send to motor 2
	p3	| :pencil2:	| Optional	| number of pulses to send to motor 3
	p4	| :pencil2:	| Optional	| number of pulses to send to motor 4

For example, you can send a single pulse to the second motor:

```JSON
{"tstsp":[0,1]}
```

### Motion:`dvs` Delta-Velocity Stroke
The [[Delta V Stroke]] moves along a path
of up to 4 axes determined by the motor-axis mappings.
The `dvs` request is difficult to construct manually. 
It is normally generated by host software 
that computes the velocity increments for the stroke.
See `mov` for a human-readable alternative.

 Attribute	| 	:pencil2:	| Default	| Description
 :---:	| :---:	| :---:	| :---
	sc	| :pencil2:	| 1	| delta velocity scale
	us	| :pencil2:	| required	| planned traversal microseconds
	dp	| :pencil2:	| (optional)	| final relative microstep displacement (JSON array of 1-4 elements). Useful for exact final positioning if scale > 1
	1	| :pencil2:	| required	| motor 1 JSON array of velocity deltas
	2	| :pencil2:	| (optional)	| motor 2 array of velocity deltas
	3	| :pencil2:	| (optional)	| motor 3 array of velocity deltas
	4	| :pencil2:	| (optional)	| motor 4 array of velocity deltas
	x	| :pencil2:	| (optional)	| array of velocity deltas
	y	| :pencil2:	| (optional)	| array of velocity deltas
	z	| :pencil2:	| (optional)	| array of velocity deltas
	a	| :pencil2:	| (optional)	| array of velocity deltas
	b	| :pencil2:	| (optional)	| array of velocity deltas
	c	| :pencil2:	| (optional)	| array of velocity deltas

Notes:

* When multiple axes are specified, they must have equal-length velocity vectors
* Specific axes (e.g., "x") can be used in place of motor specifications provided that they are mapped to motors
* The JSON response has the same structure except that the motor/axis attributes are replaced by the total step displacement

For example, if the x-axis is mapped, you can move along the x-axis
in 0.1 seconds using a specific acceleration profile:

```JSON
{"dvs":{"us":0.1,"x":[10,50,0,-10,-50]}}
```

##### Array of Velocity Deltas
The array of velocity deltas can be specified as:

1. A JSON array (e.g., `[10,20]`)
1. A JSON hex string (e.g., `"0a14"`)

The first form is human readable but so verbose that 
long strokes having many segments may not fit in the serial buffer.
Always use the second form for machine-generated commands.

### Motion:`hom` Home Motor(s)
The `hom` request moves of 1,2,3 or 4 motors simultaneously to their
individual axis homing limit switches with configurable latch backoff. 
Homing pulses are sent in pulse groups (i.e., `syshp`) that should mesh evenly with
stepper driver microsteps for maximum smoothness (powers of two work well).
Homed axes will have their positions set to the axis home coordinate (e.g., `xho`).
Un-homed axes will be unchanged.

 Attribute	| 	:pencil2:	| Default	| Description
 :---:	| :---:	| :---:	| :---
	1	| :pencil2:	| 1ho	| motor 1 home position
	2	| :pencil2:	| 2ho	| motor 2 home position
	3	| :pencil2:	| 3ho	| motor 3 home position
	4	| :pencil2:	| 4ho	| motor 4 home position
	x	| :pencil2:	| xho	| X-axis home position
	y	| :pencil2:	| yho	| Y-axis home position
	z	| :pencil2:	| zho	| Z-axis home position
	a	| :pencil2:	| aho	| A-axis home position
	b	| :pencil2:	| bho	| B-axis home position
	c	| :pencil2:	| cho	| C-axis home position

NOTES:

* Homing ignores axis minimum travel limits
* Increase axis `sd` attribute to slow down search speed
* Increase system `hp` attribute to increase search speed

Example: home all enabled motors simultaneously and
return their home coordinates:

```JSON
{"hom":""}
```

Example: home x-axis and set x-home coordinate to 10:

```JSON
{"homx":10}
```

### Motion:`mov` Move To Position
FireStep supports simple direct motion via the `mov`
request, which can be used for positioning to a specified
coordinate. The `mov` request is not designed for
continuous complex path traversal. However, it can
be used to specify single moves easily.

The `mov` command is implemented differently for each	
machine topology (see `systo`):

* [MTO_RAW](https://github.com/firepick1/FireStep/wiki/MTO_RAW#motionmov-move-to-position)
* [MTO_FPD](https://github.com/firepick1/FireStep/wiki/MTO_FPD#motionmov-move-to-position)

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

The `prb` command is implemented differently for each 
machine topology (see `systo`):

* [MTO_RAW](https://github.com/firepick1/FireStep/wiki/MTO_RAW#motionprb-probe-to-position)
* [MTO_FPD](https://github.com/firepick1/FireStep/wiki/MTO_FPD#motionprb-probe-to-position)

### See Also
* [[JSON-Query-by-Example]]
* [[JSON-Reference]]
* [[Delta-V-Stroke]]
* [[MTO_FPD]]
* [[MTO_RAW]]
