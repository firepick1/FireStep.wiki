### Display State
FireStep supports a simple semantic display for a limited number of 
system states. These states are tracked by the "ds" field of
the "sys" group:

 define	| sysds	| Description
 :---	| :---:	| :---
 DISPLAY_WAIT_IDLE	| 10	| Awaiting EOL-terminated command
 DISPLAY_WAIT_EOL	| 11	| Awaiting remainder of EOL-terminated command
 DISPLAY_WAIT_CAMERA	| 12	| Display for camera while awaiting further instructions
 DISPLAY_WAIT_BUSY	| 13	| Display as if busy while awaiting further instructions
 DISPLAY_WAIT_OPERATOR	| 20	| Awaiting EOL-terminated command initiated by operator
 DISPLAY_WAIT_ERROR	| 21	| Could not proceed. Awaiting instructions
 DISPLAY_BUSY	| 30	| FireStep is busy but not moving
 DISPLAY_BUSY_MOVING	| 31	| FireStep is busy and moving

FireStep display state normally just indicates FireStep internal system state.
However, it is also possible to have FireStep change its display
to reflect external system status. The external system can send the
following commands to replace the normal DISPLAY_WAIT_IDLE indication
with one of the following:

 JSON | Description
 :---	| :---
 {"sysds":12}	| Display for camera 
 {"sysds":13}	| Display as if busy 
 {"sysds":20}	| Awaiting operator intervention
 {"sysds":21}	| Error. Awaiting instructions
 {"sysds":31}	| FireStep is busy and moving

External display state changes remain in effect until the next FireStep command.

### Display level
Display intensity is specified as one of 128 levels (0:off, 255:brightest). The default
display level is 127.

Example: change the display level to 93.

`{"sysdl":93}`

### Custom Displays
FireStep is pre-configured with a 
[NeoPixel display driver](https://github.com/firepick1/FireStep/blob/master/FireStep/NeoPixel.cpp).
You can replace the NeoPixel display driver with your own custom driver that implements the
[Display class interface](https://github.com/firepick1/FireStep/blob/master/FireStep/Display.h).
Most custom display drivers will only need to override `setup()` and `show()`.

