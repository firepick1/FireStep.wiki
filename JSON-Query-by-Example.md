FireStep/Arduino accepts serial command lines. Each command line must be a syntactically
complete JSON string with no embedded line breaks. FireStep JSON commands are
__query by example__, and each JSON response will match the
structure of the corresponding JSON request.

### Example: Show system information
A FireStep request consists of a single line of JSON. Attributes with empty string values
are query placeholders:

```JSON
{"sys":""}
```

A FireStep response is also a single line of JSON:
```JSON
{"s":0,"r":{"sys":{"b":"7cc07fa08132","fr":1000,"li":false,"tc":12345,"v":1.0}}}
```

Attribute	| 	:pencil2:	| Value
:---	| :---:	| :---
	s	| --	| command [status code](https://github.com/firepick1/FireStep/blob/master/src/Status.h)
	r	| --	| response matching request structure
	b	| --	| build git commit hash (short version)
	fr	| --	| free ram in bytes
	li	| :pencil2:	| invert limit (false:HIGH, true:LOW)
	tc	| --	| thread clock ticks (@64microseconds)
	v	| --	| version

### Example: Show system version and free ram
We can be selective about the information we want:

```JSON
{"sys":{"v":"","fr":""}}
```

FireStep will only update query placeholders, so our response will look like:

```JSON
{"sys":{"v":1.0,"fr":1000}}
```

### Example: Show system version 
For even greater brevity, FireStep accepts compound attributes.
We can combine a primary attribute (e.g., "sys") with a
secondary attribute (e.g., "v") to request a single value
using a compound attribute (e.g., "sysv"):

```JSON
{"sysv":""}
```

The FireStep response will use the compound attribute:

```JSON
{"s":0,"r":{"sysv":1.0}}
```

### Example: Set limit switch mode
You can update one or more values in a request, 
and even include query placeholders:

```JSON
{"sysli":true, "sysv":""}
```
The response will have the same structure as the request:

```JSON
{"s":0,"r":{"sysli":true, "sysv":1.0}}
```
Many FireStep values are updateable. Some, such as the
system version, cannot be changed.

### See Also
* [[JSON-Query-by-Example]]
* [[JSON-Reference]]
* [[Delta-V-Stroke]]
