The delta-velocity stroke coordinates motion along a 4-axis path
specified by a series of acceleration increments over equal time intervals.
Each acceleration increment describes how much to change the current step velocity.
As an example, suppose we wish to traverse the following path along the y-axis,
and be at a particular Y-position at a given time:


 Time	| Y	
 :---:	| :---:	
 0	| 0	
 1	| 1	
 2	| 4	
 3	| 8	
 4	| 12	
 5	| 16	
 6	| 20	
 7	| 23	
 8	| 25	
 9	| 26	

 <img src="DeltaVStroke.png">

 Time	| Y	| V=dY	| dV	| Description
 :---:	| :---:	| :---:	| :---: | :---:
 0	| 0	| 0	| 0	| start position
 1	| 1	| 1	| 1	| accelerating
 2	| 4	| 3	| 2	| accelerating
 3	| 8	| 4	| 1	| accelerating
 4	| 12	| 4	| 0	| cruising
 5	| 15	| 3	| -1	| decelerating
 6	| 16	| 1	| -2	| decelerating
 7	| 17	| 0	| -1	| decelerating

### See Also
* [[JSON-Query-by-Example]]
* [[JSON-Reference]]
