### FirePick Delta Calibration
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

### Error Sources
Actual machines always differ from their ideal design.
Most variances are introduced during manufacture as well as assembly.
For example, 3D printed parts tend to vary more than injection molded parts 
and certainly more than CNC machined parts. 
And assembly variances are introduced by the very looseness that facilitates
assembly. There are, however, other sources of error you need to be aware
of during calibration.

##### Digitization Error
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

### Calibration
FireStep calibration is based on automated Z-probing as well as
manual measurement. FireStep calibration is a prerequisite to
vision-based calibration.

##### Step 1. [Calibrate steppers](Stepper Calibration)

##### Step 2. Initialize machine dimensions
Configure FireStep to run with a FirePick Delta topology:

```JSON
{"systo":1}
```

Initialize all dimensions to FPD defaults:

```JSON
{"pgmx":"dim-fpd"}
```

If your machine has custom dimensions, configure them in FireStep now.
See [[MTO_FPD]] for information on setting the particular dimension
that differes. For example, if your pulley arms are longer, you
would use "dimrf".

Save your configuration to EEPROM:

```JSON
{"sysas":true}
{"sysas":false}
```

##### Step 3. [Calibrate latch backoff](Latch Backoff)

##### Step 4. [Calibrate home/bed angle](Z Bowl Error)
