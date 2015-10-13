### FireStep fireduino
At this time there is no fireduino implementation for Raspberry Pi--it is simply
so easy to connect up an ArduinoMega2560 via USB serial to the Raspberry Pi
that there is little call for a special Raspberry Pi CNC shield. However, if
somebody does introduce a motion control shield for Raspberry Pi, it would
make sense to support such a shield with a Raspberry Pi fireduino implementation.

### `firestep` command line client
The firestep command line client has been tested with [Raspbian Jessie](https://www.raspberrypi.org/downloads/raspbian/):

1. `git clone https://github.com/firepick1/FireStep`
1. `cd FireStep`
1. `./build`
1. `sudo make install`
