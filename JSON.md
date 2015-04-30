### Overview

FireStep/Arduino accepts serial command lines. Each command line must be a syntactically
complete JSON string with no embedded line breaks. FireStep JSON commands are structured
to support __query by example__. In other words, the JSON response will match the
structure of the JSON request.

#### Example: show system information
JSON queries

 request | {"sys":""}
 response | {"s":0,"r":{"sys":{"b":"7cc07fa08132","fr":1000,"li":false,"tc":12345,"v":1.0}}}",

Attribute	| 	Value
:---	| :---
	s	| command [status code](https://github.com/firepick1/FireStep/blob/master/src/Status.h)
	r	| response
	e	| 

