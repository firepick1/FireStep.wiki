### `tstph` PH5Curve PHFeed Test
The `tstph` [FireStep command](JSON-Reference) continuously sends 
pulses to traverse a PH5Curve line. Since the PH5Curve it 
traverses is a trivial curve in that it is a straight line, 
the test actually exercises the PHFeed, which can be of great
value in tuning stepper drivers trimpots.

```Text
**CAUTION:** DISENGAGE DRIVE BELTS FROM STEPPERS BEFORE RUNNING THIS TEST
OR YOU MAY DAMAGE YOUR MACHINE. THE TEST REQUIRES UNOBSTRUCTED 
STEPPER TRAVEL.
```

### Pythagorean Hodographic Curves
FireStep is designed around 
[quintic Pythogorean Hodograph Curves (PH5Curve)](http://www.springer.com/us/book/9783540733973).
Briefly, PH5Curves are quintic polynomial curves computed from on-curve control points.
Given that they are quintic, PH5Curves have C2 continuity and therefore continuous
acceleration. This property of C2 continuity is critical for smooth and fluid
CNC path traversal.

Here are the position, velocity and acceleration profiles of the standard `tstph` curve:

![]()



