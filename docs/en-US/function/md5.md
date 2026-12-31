#### function: md5
Syntax: (<object_parameter> md5)
Return: string. The MD5 digest of <object_parameter>, as 32 uppercase hexadecimal characters.
Parameter **<object_parameter>**: the string whose MD5 digest is to be computed. Required parameter; string type; parameter name omitted.
> Example: Compute the MD5 digest of the string "abc".
SQLazy snippet: ("abc" md5)	// returns "900150983CD24FB0D6963F7D28E17F72"
