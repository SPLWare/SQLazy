#### function: calc
Syntax: (<table> calc <expression> [<aggregation>] [<condition_expression>])
Return: Computes <expression> over <table>; when <aggregation> is given, the records satisfying the condition are aggregated and a single value is returned; otherwise no aggregation is done and the <expression> values of all satisfying records are returned, i.e. a set of values (array), not a single value. When compiled to SQL it becomes a select ... from table where ... subquery.
Parameter **<table>**: the table to compute on. Required parameter; type is table; parameter name omitted.
Parameter **<expression>**: the value to compute. Required parameter; type is expression; the parameter name must be omitted.
Parameter **<aggregation>**: when omitted, no aggregation is done and the <expression> values of all satisfying records are returned (a set of values); when given, the records satisfying the condition are aggregated and a single value is returned. Optional parameter; enumerated type; the parameter name must be omitted, the enum value cannot be omitted. Enum values: sum, max, min, count, icount, avg.
Parameter **<condition_expression>**: condition expression used to keep the records that satisfy it. Optional parameter; type is condition expression; the parameter name must be omitted. Inside the condition, an identifier with the suffix @ refers to a field of the outer table; omitting it means no condition.
> Example: Compute the highest salary in the employee table.
SQLazy snippet: (employee_table calc salary, max) // returns the highest salary
> Example: Compute the average salary of the Tech Dept.
SQLazy snippet: (employee_table calc salary, avg; (dept = "Tech Dept")) // returns the average salary of the Tech Dept

