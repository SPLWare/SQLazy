### Action: calculate
Syntax: <expression>
Parameter: **expression**
An expression that evaluates to a simple data type (including constants). Required parameter; parameter name must be omitted.
> Example: calculate a formula 3+10-5
SQLazy: calculate 3+10-5
> Example: define the value of a date constant
SQLazy: calculate 2024-01-03
> Example: compute a value with a function, e.g. the length of a string
SQLazy: calculate (len("abc"))
> Example: compute the highest salary in the employee table (note the outer calculate is the action and the inner calc is the function; they are different things with different names)
SQLazy: calculate (employee_table calc salary, max)
