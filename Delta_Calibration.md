### Overview DRAFT DOCUMENT NOT READY YET
FirePick Delta (FPD) is a high precision machine. It is also an extensible,
affordable open source machine. To reduce end-user cost, FPD
can be built using a wide variety of manufacturing techniques 
that result in parts whose dimensions can vary significantly
from nominal design dimensions. It is therefore critical that
you calibrate your machine for highest accuracy to account for
these manufacturing variances.

NOTE: FPD has rotational symmetry about the central X0Y0 axis, with
arms positioned at even angles of 120-degrees from each other.
It is tempting to assume that similar parts for the three axes are 
identical. 
However, ignoring inter-axis differences will definitely decrease
the accuracy of your FPD. 3D-printed parts tend to vary in practice
even when printed on the same printer from a common design.

### Definitions
We define key terms and dimensions needed for calibration:

* **arm** refers to one of the two arms for a delta machine axis: pulley arm or effector arm.
* **arm angle** refers to the pulley arm angle in degrees from the base plane down to the ball stud axis
* **arms level** refers to the arms in the 0-degree position with arm "elbows" in the base plane
* **ball stud axis** the rotational axis common to a pair of ball studs
* **base plane** refers to the horizontal plane defined by the three pulley axes
* **bed plane** refers to horizontal Z-plane of the FPD work surface
* **bx** bed plane X scale
* **by** bed plane Y scale
* **bz** bed plane Z offset
* **delta dimension** refers to any of: f, e, rf, re, gear ratio, home angle, latch backoff
* **effector plane** refers to the horizontal plane defined by the effector ball stud axes
* **effector** refers to the triangular head attached to the bottom of the effector arms
* **effector arm** refers to the lower arm attached to the end effector
* **e** side length of base plane equilateral triangle whose vertices touch the pulley arm axes
* **f** side length of effector plane equilateral triangle whose vertices touch the effector ball stud axes
* **gear ratio** is the ratio of the pulley arm pitch length circumference to the stepper gear pitch length circumference.
* **home angle** the negative angle above the base plane at which arm motion stops at the limit switch
* **latch backoff** is the microstep distance to "back off" after tripping the optical limit switch. Latch backoff is used to comopensate for individual differences in arm home angle and is used to equalize the three arm home angles.
* **microsteps** pulses per stepper step (typically power of 2)
* **pulley** refers to the sliced drive pulley driven by the GT2 belt
* **pulley arm** refers to the upper arm attached to the drive pulley
* **pulley arm axis** refers to the pulley arm rotation axis, which is always in the base plane
* **re** effector arm length in mm between top and bottom ball stud axes
* **rf** pulley arm length in mm between ball stud axis and pulley arm axis
* **steps360** stepper steps per revolution
* **Z-plane** a horizontal plane parallel to the base plane or the bed plane (note that the base/bed planes are ideally parallel but almost never parallel in reality)

### Nominal Dimensions
The standard FPD dimensions are:

 Dimension	| FPD default | Notes
 :---:	| :---:	| :----
  e | 131.636 | effector equilateral triangle side (mm)
  f | 190.526 | base equilateral triangle side (mm)
  gear ratio | 9.522262155637 |
  home angle | 67.2 |
  microsteps | 16 |
  re | 270.000 | effector arm length (mm)
  rf | 90.000 | base arm length (mm)
  steps360 | 200 | stepper steps per revolution

### Digitization Error
Digitization error is caused by using a digital specification for an analog coordinate.
Stepper motors can only have discrete positions measured in microstep pulses.
Given any stepper position, we can compute a precise machine position;
however, we cannot make the machine move to arbitrary positions. FPD digitization error
is typically on the order of ~0.005 mm for a 16-microstep FPD using
200-steps/revolution steppers.

You cannot eliminate digitization error, but you should expect it
as you analyze calibration results. In particular, if a number seems
off by 0.005, perhaps it's just digitization error and therefore
ignorable.

### Z-Bowl Error (ZBE)
Z-Bowl Error (ZBE) happens when the delta model dimensions do not match actual machine dimensions.
When delta model/machine dimensions differ, a planned linear movement in a Z-plane will result in a
curved Z movement on the actual machine. ZBE vanishes at the X0Y0 origin and increases with distance away
from the X0Y0 origin, resulting in "bowl-shaped error". ZBE can be upwards or downwards facing
according to the type of error.

We can eliminate a great part of ZBE by adjusting the home angle. However,
since all delta dimensions contribute to ZBE, it is not possible to eliminate ZBE with a single
measurement. 
Here is a table that compares
the ZBE at 50 mm from the X0Y0 origin for different types of dimensional error.

##### ZBE at 50mm from X0Y0

 Dimension	| 	50mm ZBE for dimension@-1% | 50mm ZBE for dimension@+1% | Notes
 :---:	| :---:	| :---:	| :--- 
 home angle | 0.208 | -0.208 | 1% of 360 degrees
 gear ratio | 0.062 | -0.071 |
 f | 0.048 | -0.059 | base triangle side
 re | -0.049 | 0.038 | effector arm length
 e | -0.042 | 0.032 | effector triangle side
 rf | 0.021 | -0.033 | pulley arm length

##### Measuring ZBE
We use the Z-probe to measure ZBE by gathering data from a "hex-probe" data set of 8 data points:

 1. X0Y0 center z-probe 
 1. z-probe at 50 mm, 0-degrees from x-axis
 1. z-probe at 50 mm, 60-degrees from x-axis
 1. z-probe at 50 mm, 120-degrees from x-axis
 1. z-probe at 50 mm, 180-degrees from x-axis
 1. z-probe at 50 mm, 240-degrees from x-axis
 1. z-probe at 50 mm, 300-degrees from x-axis
 1. X0Y0 center z-probe 

Typical Z-probes can easily measure 0.050 mm of ZBE.

### Calibration: Home Angle Auto-Calibration (HAAC)
PREREQUISITES: an FPD with completed [[Stepper Calibration]]

The quickest (and sloppiest) way to calibrate your machine is to rely entirely 
on the Z-probe Home Angle Auto-Calibration (HAAC):

```JSON
{"pgmx":"cal-home"}
```

Z-probe home angle auto-calibration assumes a mostly perfect FPD and
will only measure and calibrate the following with a set of z-probes.

* home angle
* bx
* by
* bz

HAAC is useful if you're in a hurry and don't need XY accuracy.
A HAAC calibrated machine is typically accurate only in the Z
direction but will have low ZBE. It basically gives you a robot
micrometer.

For greater accuracy, we'll need to calibrate each of the three
individual delta axes.  

### Calibration: Delta Axis Calibration (DAC)
PREREQUISITE: HAAC or manually specified home angle (i.e., **dimha**)

Perform Delta Axis Calibration (DAC) on each of the three delta axes
to determine:

* delta axis latch backoff
* delta axis gear ratio

##### Step 1. Remove effector arms and home FPD
Remove the effector arms so that the pulley arms can move freely
for calibration. DAC does not use the effector or Z-probe.
With effector arms removed, home the pulley arms so that they are roughly level:

```JSON
{"hom":""}
```

Complete all the following steps for each delta axis before proceeding
to the next delta axis.

##### Step 2. Calibrate latch backoff
Jog the pulley arm up/down till the pulley arm is perfectly level.
For example, the following command jogs the current delta axis to 0.5
degrees below the base plane.

 Delta Axis 1	| Delta Axis 2 | Delta Axis 3
 :---:	| :---:	| :---:	
 `{"mova1":0.5}` | `{"mova2":0.5}` | `{"mova3":0.5}`

Measuring arm levelness can be as sophisticated as you want. You can
also just use a piece of 
[dental floss](https://github.com/firepick1/FireStep/wiki/dental-floss.jpg)

Now calibrate the current delta axis latch backoff:

 Delta Axis 1	| Delta Axis 2 | Delta Axis 3
 :---:	| :---:	| :---:	
 `{"cala1":0}` | `{"cala2":0}` | `{"cala3":0}`

##### Step 3. Calibrate axis gear ratio
Move the pulley arm to its lowest position at 90 degrees from 
the base plane:

 Delta Axis 1	| Delta Axis 2 | Delta Axis 3
 :---:	| :---:	| :---:	
 `{"mova1":90}` | `{"mova2":90}` | `{"mova3":90}`

Jog the pulley arm till the arm is perfectly vertical. For example,
the following command jogs the current delta axis to 0.5 degrees
shy of 90 degrees:

 Delta Axis 1	| Delta Axis 2 | Delta Axis 3
 :---:	| :---:	| :---:	
 `{"mova1":89.5}` | `{"mova2":89.5}` | `{"mova3":89.5}`

Measure the arm vertical alignment with your method of choice. 
Or you can use a dental floss plumb bob.

When you are satisfied with arm verticality,
calibrate the current delta axis gear ratio:

 Delta Axis 1	| Delta Axis 2 | Delta Axis 3
 :---:	| :---:	| :---:	
 `{"calgr1":90}` | `{"calgr2":90}` | `{"calgr3":90}`

Repeat with the other two delta pulley arms and you're done with DAC!

A DAC-calibrated FPD is generally useful but may require additional
calibration using the FPD effector camera, which is out-of-scope
for this FireStep document.
