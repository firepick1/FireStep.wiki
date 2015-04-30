### Overview

FireStep/Arduino accepts serial command lines. Each command line must be a syntactically
complete JSON string with no embedded line breaks. FireStep JSON commands are structured
to support __query by example__. In other words, the JSON response will match the
structure of the JSON request.

#### Example: show system information
JSON queries

FireStep	| JSON	
:---	| :---
 &larr;request | {"sys":""}
 &rarr;response | {"sys":""}
