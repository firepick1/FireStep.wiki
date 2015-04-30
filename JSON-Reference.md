FireStep JSON commands have the following primary attributes:

 Attribute	| Description
 :---	| :---
 `sys`	| System Information
 1	| Motor 1
 2	| Motor 2
 3	| Motor 3
 4	| Motor 4
 `x`	| X-axis
 `y`	| Y-axis
 `z`	| Z-axis
 `a`	| A-axis
 `b`	| B-axis
 `c`	| C-axis

### `sys`: System Information

Attribute	| 	Updateable?	| Value
:---	| :---:	| :---
	b	| --	| build git commit hash (short version)
	fr	| --	| free ram in bytes
	li	| Yes	| invert limit (false:HIGH, true:LOW)
	tc	| --	| thread clock ticks (@64microseconds)
	v	| --	| version
