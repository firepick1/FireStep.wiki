### Overview
FirePick Delta (FPD) is a high precision machine. It is also an extensible,
affordable open source machine. To reduce end-user cost, FPD
can be built using a wide variety of manufacturing techniques 
that result in parts whose dimensions can vary significantly
from nominal design dimensions. It is therefore critical that
you calibrate your machine for highest accuracy to account for
these manufacturing variances.

### Definitions
We define key terms and dimensions needed for calibration:

* **arm** refers to one of the two arms for a delta machine axis: pulley arm or effector arm.
* **arm angle** refers to the pulley arm angle in degrees from the base plane down to the ball stud axis
* **arms level** refers to the arms in the 0-degree position with arm "elbows" in the base plane
* **ball stud axis** the rotational axis common to a pair of ball studs
* **base plane** refers to the horizontal plane defined by the three pulley axes
* **delta dimension** refers to any of: f, e, rf, re, gear ratio, home angle, latch backoff
* **effector plane** refers to the horizontal plane defined by the effector ball stud axes
* **effector** refers to the triangular head attached to the bottom of the effector arms
* **effector arm** refers to the lower arm attached to the end effector
* **e** side length of base plane equilateral triangle whose vertices touch the pulley arm axes
* **f** side length of effector plane equilateral triangle whose vertices touch the effector ball stud axes
* **gear ratio** is the ratio of the pulley arm pitch length circumference to the stepper gear pitch length circumference.
* **home angle** the negative angle above the base plane at which arm motion stops at the limit switch
* **latch backoff** is the microstep distance to "back off" after tripping the optical limit switch. Latch backoff is used to comopensate for individual differences in arm home angle and is used to equalize the three arm home angles.
* **pulley** refers to the sliced drive pulley driven by the GT2 belt
* **pulley arm** refers to the upper arm attached to the drive pulley
* **pulley arm axis** refers to the pulley arm rotation axis, which is always in the base plane
* **re** effector arm length in mm between top and bottom ball stud axes
* **rf** pulley arm length in mm between ball stud axis and pulley arm axis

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
is typically on the order of ~0.005mm for a 16-microstep FPD using
200-steps/revolution steppers.

### Z-Bowl Error (ZBE)
Z-Bowl Error (ZBE) happens when the delta model dimensions do not reflect actual machine dimensions.
When delta model/machine dimensions differ, a planned linear movement in a Z-plane will result in a
curved Z movement on the actual machine. ZBE vanishes at the X0Y0 origin and increases with distance away
from the X0Y0 origin, resulting in "bowl-shaped error". ZBE can be upwards or downwards facing
according to the type of error.

Since all delta dimensions contribute to ZBE, it is not possible to eliminate ZBE with a single
measurement. However, ZBE is most sensitive home angle errors. Here is a table that compares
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
 1. z-probe at 50 mm, 0degrees from x-axis
 1. z-probe at 50 mm, 60degrees from x-axis
 1. z-probe at 50 mm, 120degrees from x-axis
 1. z-probe at 50 mm, 180degrees from x-axis
 1. z-probe at 50 mm, 240degrees from x-axis
 1. z-probe at 50 mm, 300degrees from x-axis
 1. X0Y0 center z-probe 

Typical Z-probes can easily measure 0.050mm of ZBE.
