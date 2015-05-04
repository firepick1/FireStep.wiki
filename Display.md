### Display State
FireStep supports a simple semantic display for a limited number of 
system states. These states are tracked by the "ds" field of
the "sys" group:

 define	| sysds	| Description
 :---	| :---:	| :---
 DISPLAY_WAIT_IDLE	| 10	| Awaiting EOL-terminated command
 DISPLAY_WAIT_EOL	| 11	| Awaiting remainder of EOL-terminated command
 DISPLAY_WAIT_CAMERA	| 12	| Display camera lighting while awaiting further instructions
 DISPLAY_WAIT_OPERATOR	| 20	| Awaiting EOL-terminated command initiated by operator
 DISPLAY_WAIT_ERROR	| 21	| Could not proceed. Awaiting instructions
 DISPLAY_BUSY	| 30	| FireStep is busy but not moving
 DISPLAY_BUSY_MOVING	| 31	| FireStep is busy and moving

The FireStep display updates automatically to reflect internal system state.
As a result of this automatic display update, a JSON `{"sysds":""}` query 
may never return certain display states (e.g., DISPLAY_WAIT_EOL)
during normal operation.

##### External Display State
You can temporarily override the FireStep idle display
to reflect external system status by sending one of the following commands:

 JSON | Description
 :---	| :---
 {"sysds":10}	| Revert to internal display tracking
 {"sysds":12}	| Display camera lighting
 {"sysds":20}	| Request operator intervention
 {"sysds":21}	| Error. Awaiting instructions
 {"sysds":30}	| Busy non-moving
 {"sysds":31}	| Busy moving

External idle display overrides remain in effect until the next FireStep command.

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
If you do create a custom display driver, you can preview your display states by
using the external idle display overrides described above.

