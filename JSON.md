### JSON Query By Example

FireStep/Arduino accepts serial command lines. Each command line must be a syntactically
complete JSON string with no embedded line breaks. FireStep JSON commands are
__query by example__, and each JSON response will match the
structure of the corresponding JSON request.

### Example: show system information
A FireStep request consists of a single line of JSON:

```JSON
{"sys":""}
```

A FireStep response is also a single line of JSON. When formatted, you might see something like this:
```JSON
{
	"s":0,
	"r": {
		"sys":{
			"b":"7cc07fa08132",
			"fr":1000,
			"li":false,
			"tc":12345,
			"v":1.0
		}
	}
}
```

This JSON response has the following attributes:

Attribute	| 	Value
:---	| :---
	s	| command [status code](https://github.com/firepick1/FireStep/blob/master/src/Status.h)
	r	| response matching request structure
	b	| build git commit hash (short version)
	fr	| free ram in bytes
	li	| invert limit (false:HIGH, true:LOW)
	tc	| thread clock ticks (@64microseconds)
	v	| version

### Example: show system version
To illustrate "query by example", we can combine a top-level attribute (e.g., "sys") with a
secondary attribute (e.g., "v") as a compound attribute for brevity:

```JSON
{"sysv":""}
```

FireStep responds with the "v" attribute of the "sys" object:
```JSON
{"s":0,"r":{"sysv":1.0}}
```
