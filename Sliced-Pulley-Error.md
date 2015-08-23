FirePick Delta has a sliced drive pulley that reduces arm/pulley
collisions. The slice interrupts the pulley circumference and
introduces non-linearity. Consider the following diagram
showing the critical point C at which the non-linearity begins.
The distance CP is the linear distance a full-circle delta pulley
would need to turn to position the arm at angle MP.
Notice that DP and DQ have different lengths. We define the
Sliced Pulley Error (SPE) as the difference, DQ-DP, between
the sliced pulley delta and circular pulley delta traversals
for the angle MP.


<a href=SPE.png><img src=SPE.png></a>

 Dimension | Type | Description
 :---: | :---: | :---:
 MC | Angle | Critical angle at which non-linearity starts
 CP | Vector | Full-circle delta travel distance
 MP-MC | Angle | The travel angle into the critical zone
 DC | Vector | Distance between drive tangent and critical point
 DQ | Vector | Free belt remaining (sliced pulley delta)
 DP | Vector | Free belt remaining (circular pulley delta)
 DC-DQ | Vector | Sliced pully travel distance
 MS | Vector | Distance between drive gear and arm pulley
 DQ-DP | Distance | Sliced Pulley Error (SPE)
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
