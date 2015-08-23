FirePick Delta has a sliced drive pulley that reduces arm/pulley
collisions. The slice interrupts the pulley circumference and
introduces non-linearity. Consider the following diagram
depicting the delta drive pulley and gear. The dotted circular
outline represents a circular pulley arm. The sliced pulley
is shown shaded red.

The motion of a circular pulley arm and a sliced pulley arm
are identical until the arm rises up to the *Critical Angle*,
shown as the vector MC.
The point C is the *critical point* at which we start noticing
Sliced Pulley Error (SPE).

SPE increases as the pulley arm continues up past the critical angle.
If we travel a distance CP above the critical point, the belt
will be at position P for circular pulley delta machines; 
however, for sliced pulley arms, the belt will be at point Q.
We therefore define the
Sliced Pulley Error (SPE) as the difference, DQ-DP, between
the sliced pulley delta and circular pulley delta traversals
for the angle MP.

<a href=SPE.png><img src=SPE.png></a>

 Dimension | Type | Description
 :---: | :---: | :---:
 P | Point | Circular pulley point corresponding to Q
 C | Point | Sliced pulley point correspondig to P
 D | Point | Drive belt tangent point at critical angle
 MC | Angle | Critical angle at which non-linearity starts
 CP | Vector | Full-circle delta travel distance into critical zone
 CQ | Arc | arc(CQ) = norm(CP)
 MP-MC | Angle | The travel angle into the critical zone
 DQ-DP | Distance | Sliced Pulley Error (SPE)
 DC | Vector | Distance between drive tangent and critical point
 DQ | Vector | Free belt remaining (sliced pulley delta)
 DP | Vector | Free belt remaining (circular pulley delta)
 DC-DQ | Vector | Sliced pully travel distance
 MS | Vector | Distance between drive gear and arm pulley
 SD | Vector | Drive pulley belt contact point (at critical angle)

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
