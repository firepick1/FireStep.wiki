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
Sliced Pulley Error (SPE) as the difference, norm(DQ)-norm(DP), between
the sliced pulley delta and circular pulley delta traversals
for the angle MP.

<a href=SPE.png><img src=SPE.png></a>

 Dimension | Type | Description
 :---: | :---: | :---
 MS | Vector | Distance between drive gear and arm pulley
 C | Point | Pulley arm critical point above which SPE is non-zero
 MC | Angle | Critical angle at which non-linearity starts
 D | Point | Drive belt tangent point at critical angle
 P | Point | Circular pulley point corresponding to Q
 Q | Point | Sliced pulley point corresponding to P
 SPE | Distance | norm(DQ) - norm(DP)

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

### See Also
The following information will be especially useful to those of you customizing FPD.

* [SPE calculation spreadsheet](https://docs.google.com/spreadsheets/d/1ywCKoTFZS-YHn5zQY-tF8E1h8OTNnAQ7H14ryTvfiF0/edit#gid=1688815350)

