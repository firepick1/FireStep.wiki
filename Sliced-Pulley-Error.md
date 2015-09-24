FirePick Delta has a sliced drive pulley that reduces arm/pulley
collisions. The slice interrupts the pulley circumference and
introduces non-linearity. Consider the following diagram
depicting the delta drive pulley and gear. The dotted circular
outline represents a circular pulley arm. The sliced pulley
is shown shaded light orange.

The motion of a circular pulley arm and a sliced pulley arm
are identical until the arm rises up to the *Critical Angle*,
shown as the vector MC.
The point C is the *critical point* at which we start noticing
Sliced Pulley Error (SPE). Notice that the angle of the slice
itself is irrelevant and that C is at the intersection of the
slice chord and the pulley circle.

SPE increases as the pulley arm continues up past the critical angle.
If we travel a distance CP above the critical point, the belt
will be at position P for circular pulley delta machines; 
however, for sliced pulley arms, the belt will be at point Q.
We therefore define the
Sliced Pulley Error (SPE) as the difference, norm(DP)-norm(DQ), between
the circular pulley delta and sliced pulley delta traversals
for the angle MP. SPE will be positive, meaning that for an arm
angle in the SPE zone, we need to move
the stepper LESS for a sliced pulley than a circular pulley.

<a href=SPE.png><img src=SPE.png></a>

 Dimension | Type | Description
 :---: | :---: | :---
 MS | Vector | Distance between drive gear and arm pulley
 C | Point | Pulley arm critical point above which SPE is non-zero
 MC | Angle | Critical angle at which non-linearity starts
 D | Point | Drive belt tangent point at critical angle
 P | Point | Circular pulley point corresponding to Q
 Q | Point | Sliced pulley point corresponding to P
 SPE | Distance | norm(DP) - norm(DQ)

### Critical angle MC
The critical angle is related to the 
[pulley angle](https://en.wikipedia.org/wiki/Belt_problem).

```Text
CriticalAngleMC = 90 degrees - PulleyAngle/2
```

The *PulleyAngle* is computed as:

```Text
PulleyAngle = 2 * arccos( (norm(MC)-norm(SD))/norm(MS) )
```

### FirePick Delta SPE
For FirePick Delta, SPE becomes a factor when any arm rises above -51.6 degrees.
This is a fairly extreme angle and is unlikely to affect normal FPD motion other
than homing:

<a href=SPE-vs-Arm-Degree.png><img src=SPE-vs-Arm-Degree.png></a>

The chart also displays a 
[good linear model](https://docs.google.com/spreadsheets/d/1ywCKoTFZS-YHn5zQY-tF8E1h8OTNnAQ7H14ryTvfiF0/edit#gid=1688815350)
for SPE as having a fixed slope
of -0.165 mm/degree with a max SPE of 5.5 for FPD. Notice that the linear model
works well up to an arm angle of 75 degrees for the default FPD dimensions.

##### `dimspa`: Arm Critical Angle
The *Arm Critical Angle* is the arm angle at the critical point C.
For [3DLC0002S](https://github.com/firepick1/FPD-LooseCanon/wiki/3DLC0002S),
the Arm Critical Angle is:

```JSON
{"dimspa":-51.58135}
```

If you use a different pulley, you may need to use the 
[SPE calculation spreadsheet](https://docs.google.com/spreadsheets/d/1ywCKoTFZS-YHn5zQY-tF8E1h8OTNnAQ7H14ryTvfiF0/edit#gid=1688815350)
to recalculate this angle so that
FireStep can model your machine accurately.  As far as I know, the Tin Whiskers 
beta kit arms have the same critical angle.

##### `dimspr`: SPE Ratio
The *SPE Ratio* is dimensionless. FireStep uses SPE Ratio to calculate the change
in pulse count or arm angle caused by SPE:

```JSON
{"dimspr":-0.16478}
```

The SPE Ratio is a function of:

* **drive gear diameter** GT2 16-mm drive gear is default
* **pulley radius to bearing surface** 47.5mm is the default. [See 3DLC0002S](https://github.com/firepick1/FPD-LooseCanon/wiki/3DLC0002S),
* **arm position w/r to critical point (MC:Arm angle)** -24.17 degrees is the default. [See 3DLC0002S](https://github.com/firepick1/FPD-LooseCanon/wiki/3DLC0002S),
* **stepper/pulley distance** 92.114mm is the default 
* **drive plate thickness** affects stepper/pulley distance (6mm is assumed)
* **belt type** drive belt dimensions are for [GT2 6mm belt](http://www.adafruit.com/products/1184) 

If you customize any of the above components, you will need to recompute 
or measure your new SPE Ratio.
The 
[SPE calculation spreadsheet](https://docs.google.com/spreadsheets/d/1ywCKoTFZS-YHn5zQY-tF8E1h8OTNnAQ7H14ryTvfiF0/edit#gid=1688815350)
may help you recalculate the ratio. 

You can also measure the new SPE Ratio. FireStep [auto-calibration](Z-bowl-error) requires an SPE Ratio,
so you can use auto-calibration to measure the SPE Ratio. Simply adjust the SPE ratio
until FPD arms are exactly level after auto calibration. The [dental floss method](dental-floss.jpg)
can determine levelness with great accuracy. Once you have measured your own SPE Ratio,
you can use [auto-calibration](Z-bowl-error) any time you want.

You can also just set the SPE Ratio to zero and
calibrate FPD manually.

### See Also
The following information will be especially useful to those of you customizing FPD.

* [SPE calculation spreadsheet](https://docs.google.com/spreadsheets/d/1ywCKoTFZS-YHn5zQY-tF8E1h8OTNnAQ7H14ryTvfiF0/edit#gid=1688815350)

* stepper/pulley distance
* belt pitch

If you customize your FPD drive components 
[SPE calculation spreadsheet](https://docs.google.com/spreadsheets/d/1ywCKoTFZS-YHn5zQY-tF8E1h8OTNnAQ7H14ryTvfiF0/edit#gid=1688815350)

### See Also
The following information will be especially useful to those of you customizing FPD.

* [SPE calculation spreadsheet](https://docs.google.com/spreadsheets/d/1ywCKoTFZS-YHn5zQY-tF8E1h8OTNnAQ7H14ryTvfiF0/edit#gid=1688815350)

