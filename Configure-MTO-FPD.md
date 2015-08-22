### Overview
This document describes how to configure FireStep for the
FirePick Delta topology with default or custom dimensions.

### Step 1. Configure MTO_FPD
Configure FireStep to run with a FirePick Delta topology:

```JSON
{"systo":1}
```

Just to be safe, re-initialize all dimensions to FPD defaults:

```JSON
{"pgmx":"dim-fpd"}
```

### Step 2. Custom dimensions
If your machine has custom dimensions, configure them in FireStep now.
See [[MTO_FPD]] for information on setting the particular dimension
that differes. For example, if your pulley arms are longer, you
would use "dimrf".

If your machine has default dimensions, proceed to the next step.

*NOTE: LooseCanon machines do have different dimensions, but the calibration
process will address those automatically.*

### Step 3. Save configuration
Save your configuration to EEPROM:

```JSON
{"sysas":true}
{"sysas":false}
```

### See Also

* [[Delta Calibration]]
