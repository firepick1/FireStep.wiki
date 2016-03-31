### Overview
This document describes how to configure FireStep for the
FirePick Delta topology with default or custom dimensions.

### Step 1. Configure MTO_FPD
Configure FireStep to run with a FirePick Delta topology
(1:MTO_FPD):

```JSON
{"systo":1}
```

Just to be safe, re-initialize all dimensions to FPD defaults. Select
the following initialization according to your stepper motor resolution:

 Stepper | JSON
 :---: | :----
 200 | `{"pgmx":"dim-fpd"}`
 400 | `{"pgmx":"dim-fpd-400"}`

The output of this command will reset most of the changed parameters:

```JSON
{ 
  "s":0, 
  "r":{
    "dimst":200,
	"dimmi":16,
	"syshp":3,
	"syssd":800,
	"dimgr":9.474,
	"dimha":-67.200,
	"dime":131.636,
	"dimf":190.526,
	"dimre":270.000,
	"dimrf":90.000,
	"dimspa":-51.581,
	"dimspr":9.47387},
  "t":0.000
}
```

It will also change the home pulse coordinate of the first three
motor axes to match the *dimha* home angle.

### Step 2. Custom dimensions
If your machine has custom dimensions, configure them in FireStep now.
See [[MTO_FPD]] for information on setting particular dimensions. 
For example, if you are using 400 steps/revolution 
stepper motors, you would do this:

```JSON
{"dimst":400}
```

If your machine has default dimensions, proceed to the next step.

*NOTE: LooseCanon machines do have different dimensions, but the calibration
process will address those automatically.*

### Step 3. Test your configuration
Homing is a good, quick test:

```JSON
{"hom":""}
```

After [homing](https://youtu.be/ZK6qvrMnR88), your FPD arms should be horizontal.

### Step 4. Save configuration
If you have EEPROM (Arduino Due has no EEPROM), save the tested configuration to EEPROM:

```JSON
{"sysas":true}
{"sysas":false}
```
If you don't have EEPROM, your external application (e.g. **firenodejs**) will need
to send all the configuration parameters to initialize FireStep.

### Step 5. Continue
Proceed to the [next step in calibration.](Latch-Backoff)

### See Also

* [[Delta Calibration]]
* [[Latch-Backoff]]
* [[Sliced-Pulley-Error]]
* [[Stepper-Calibration]]
* [[Z-Bowl-Error]]
