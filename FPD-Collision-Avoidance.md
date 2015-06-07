### Why Collision Avoidance?
Most Cartesian machines have a rectangular free travel zone. 
This is nice because you can use a straight line to move 
between any two points. FirePick Delta (FPD) is different.

FirePick Delta is designed to have a compact footprint.
For a desktop PnP robot, that's an awesome feature.
However, that compactness also comes with an unusual
set of movement constraints. The vertical extrusions
obstruct motion.

In general, for any FPD Z-plane, we see that the FPD
corner extrusions permit an unobstructed travel zone
that resembles a greek cross. With such a topology,
linear travel is not guaranteed. In particular, notice
that line **A** is permitted but line **B** is forbidden
by the movement constraints.

![](https://github.com/firepick1/FireStep/wiki/FDPCollisionAvoidance.png)

### FPD Collision Avoidance Model
For FPD collision avoidance, we adopt the following simple motion
model
