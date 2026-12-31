#### function: nullif
Syntax: (<object_parameter> nullif [<comparison_value>])
Return: Returns null when <object_parameter> equals <comparison_value>; otherwise returns <object_parameter>.
Parameter **<object_parameter>**: the original value to compare. Required parameter; type is expression; parameter name omitted.
Parameter **<comparison_value>**: the value to compare with <object_parameter>. Optional parameter; type is expression; the parameter name must be omitted; defaults to the empty string.
> Example: 1 and 2 are not equal; returns 1.
SQLazy snippet: (1 nullif 2)	// returns 1
> Example: 1 equals 1; returns null.
SQLazy snippet: (1 nullif 1)	// returns null
> Example: When the comparison value is omitted it defaults to the empty string; an empty string equals it and returns null.
SQLazy snippet: ("" nullif)	// returns null
> Example: When the comparison value is omitted, a non-empty string is returned as is.
SQLazy snippet: ("a" nullif)	// returns "a"
