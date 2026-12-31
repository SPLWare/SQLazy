#### function: trunc
Syntax: (<object_parameter> trunc [<count>] [<unit>])
Return: datetime. Aligns <object_parameter> downward to a multiple of <count> <unit>.
Parameter **<object_parameter>**: the datetime to align. Required parameter; datetime type; parameter name omitted.
Parameter **<count>**: how many <unit>s to align to; defaults to 1. Optional parameter; integer type; the parameter name must be omitted.
Parameter **<unit>**: the unit to align to; defaults to second. Optional parameter; enum type; enumeration values: hour, minute, second; the parameter name must be omitted.
> Example: Align 2026-01-01 12:34:56 to the hour.
SQLazy snippet: (datetime("2026-01-01 12:34:56") trunc hour)	// returns 2026-01-01 12:00:00
> Example: When the unit is omitted, alignment is by second: align to a multiple of 10 seconds.
SQLazy snippet: (datetime("2026-01-01 13:34:56") trunc 10)	// returns 2026-01-01 13:34:50
> Example: Align to a multiple of 3 hours.
SQLazy snippet: (datetime("2026-01-01 13:34:56") trunc 3 hour)	// returns 2026-01-01 12:00:00
> Example: With neither count nor unit given (count defaults to 1, unit defaults to second), the time is unchanged.
SQLazy snippet: (datetime("2026-01-01 12:34:56") trunc)	// returns 2026-01-01 12:34:56
