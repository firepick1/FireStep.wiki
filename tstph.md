### `tstph` PH5Curve PHFeed Test
The `tstph` [FireStep command](JSON-Reference) continuously sends 
pulses to traverse a PH5Curve line. The traversed curve
is trivially, a straight line,
and the test actually exercises the PHFeed, which can be of great
value in tuning stepper drivers trimpots.

```Text
**CAUTION:** DISENGAGE DRIVE BELTS FROM STEPPERS BEFORE RUNNING 
THIS TEST OR YOU MAY DAMAGE YOUR MACHINE. THE TEST REQUIRES 
UNOBSTRUCTED STEPPER TRAVEL.
```

### Pythagorean Hodographic Curves
FireStep is designed around 
[quintic Pythogorean Hodograph Curves (PH5Curve)](http://www.springer.com/us/book/9783540733973).
Briefly, PH5Curves are quintic polynomial curves computed from on-curve control points.
Given that they are quintic, PH5Curves have C2 continuity and therefore continuous
acceleration. This property of C2 continuity is critical for smooth and fluid
CNC path traversal.

Here are the position, velocity and acceleration 
profiles of the standard `tstph` curve, 
which in this example has 42 piecewise-linear segments:

![](https://github.com/firepick1/FireStep/wiki/tstph-profile.png)

### The Sound of a PH5Curve
The [sound of a PH5Curve](https://www.youtube.com/watch?v=iFprR51CGqE)
depends on:

* the acceleration time (in this example 0.7 seconds)
* the maximum velocity (in this example 12800p/s scaled down to 4800p/s)
* the length of the PH curve (in this example 6400 pulses for 16-microstep 0.9-degree stepper)

Given that all of the above parameters will likely vary 
for any given path, all PH5Curve traversals will sound 
different, but all will share
the continuous rise/fall of audible velocity.

### Digitization
Since the velocity is measured in pulses/second, it is actually audible,
and the profile is given in Hz. 

FireStep is digital, and digitization aliasing is unavoidable.
Digitization manifests itself in various ways. For example,
FireStep represents acceleration for each of the 42 path segments
using a single 8-bit signed byte. 
Since the digitization affect acceleration, it is minimally disruptive
on positioning, but we can see thi digitization 
in the following acceleration curve:

![](https://github.com/firepick1/FireStep/wiki/tstph-accel.png)

### See also

* Data for this example [tstph.csv](tstph.csv)
