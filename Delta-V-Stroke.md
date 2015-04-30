The delta-velocity stroke coordinates motion along a 4-axis path
specified by a series of acceleration increments over equal time intervals.
Each acceleration increment describes how much to change the current step velocity.
As an example, suppose we wish to traverse the following path along the y-axis,
and be at a particular Y-position at a given time:

 <img src="DeltaVStroke.png">

 Time	| Y	| V=dY	| dV	| Description
 :---:	| :---:	| :---:	| :---: | :---:
 0	| 0	| 0	| 0	| start position
 1	| 1	| 1	| 1	| accelerating
 2	| 4	| 3	| 2	| accelerating
 3	| 8	| 4	| 1	| accelerating
 4	| 12	| 4	| 0	| cruising
 5	| 16	| 4	| 0	| cruising
 6	| 20	| 4	| 0	| cruising
 7	| 23	| 3	| -1	| decelerating
 8	| 25	| 2	| -1	| decelerating
 9	| 26	| 1	| -1	| decelerating

Although we could represent the stroke as a vector of (Time,Y) pairs,
it is actually more compact if we compute the differences (V=dY) and
represent the stroke as a vector of (Time,V) pairs. Indeed, we can go further
and represent the stroke as a vector of (Time, dV) pairs.

The advantage of using (Tie,dV) pairs is storage. Memory on an Arduino
is at a premium. If we can store a stroke using *int8_t* as opposed to
*int16_t*, we can store a longer vector in the Arduino RAM memory.
Using more points, we can traverse a stroke of arbitrary complexity and
acceleration with high precision without needing to wait for communications
from the host computer.

### See Also
* [[JSON-Query-by-Example]]
* [[JSON-Reference]]
