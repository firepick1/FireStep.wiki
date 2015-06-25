FireStep supports stepper calibration with commands that
continuously exercise the stepper(s) using pulse trains that
follow a smoothly accelerating PH5Curve. 
Since FireStep is pulsing smoothly, any roughness
you hear or feel will be due to the stepper and/or stepper driver hardware.

### Step 0. Decouple your steppers
```Text
IMPORTANT: Decouple your steppers from the machine when calibrating.
Stepper calibration ignores motion limits.
```

### Step 1. Do the steppers turn?
Verify that your steppers turn in the correct direction 
(clockwise advance) with the correct number of microsteps. 
The following command will continuously advance three steppers
by a single revolution at a time. 

```JSON
{"tstrv":[1,1,1]}
```

The **tstrv** command consults the current axis configuration 
for each mapped motor to determine the number of pulses to send. 
By default, it will send 3200 pulses 
(16 microsteps * 200 steps/revolution) for each revolution.
If your steppers don't move in the correct direction for the
expected number of degrees, adjust your stepper wiring or stepper driver 
jumper configuration. In particular, make sure to take advantage
of your stepper driver microstep capability. Increase microsteps
for smoothness at the cost of decreasing overall velocity.
When in doubt, choose 16 microsteps.

### Step 2. Set the stepper driver trimpots
Most StepStick style stepper driver boards have trimpots that
control drive current. Turning the trimpot clockwise generally increases
the stepper current (CHECK YOUR STEPPER DRIVER DOCUMENTATION TO CONFIRM).

First DECREASE the trimpot current till each stepper stops moving:

```JSON
{"tstph":""}
```

Then INCREASE the trimpot current till the each stepper moves continuously
back and forth [without jittering or losing steps](https://www.youtube.com/watch?v=OfLHve2uGvc). This is a
low-velocity coarse adjustment.

OPTIONAL: Make the test tougher by increasing stepper stroke duration/speed
and repeat the above trimpot calibration. 
This is an extreme test, and you may even find that certain stepper/driver 
combinations work better than others. For ultimate performance, 
you may wish to replace steppers and or stepper drivers.
Here is an example of such a test:

```JSON
{"tstph":{"pu":32000,"mv":20000,"tv":0.35}}
```

### Other Considerations
You can test each stepper in isolation by disabling the others.
Here we disable Y and Z to test X in isolation:

```JSON
{"yen":false,"zen":false}
```

If a stepper behaves differently in isolation than in combination
with the other steppers, then you've actually exceeded FireStep's
own capacity for your particular microcontroller. This can happen
with extremely high pulse rates (e.g., `"mv":40000`). FireStep 
on Arduino Mega2560 can reliably send 20-25kHz pulse trains 
to 3 steppers simultaneously to drive a 400step/revolution stepper
using 16 microsteps. That's actually faster than most steppers
can move reliably under load.

