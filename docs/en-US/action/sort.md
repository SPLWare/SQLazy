### Action: sort
**Focus Table**
Syntax: {<expression> [direction]}  [null] [offset] [limit]
Parameter: **expression**
The expression to sort by, the simplest expression is a single field. Required parameter; type is expression; parameter name must be omitted. Generally used in pairs with the "direction" parameter, meaning sorting a field in a certain direction, supporting multiple such pairs, which means sorting by multiple fields in sequence. This parameter does not support cross-row calculation and aggregation calculation, i.e., the expression cannot contain relative position calculations like F[i], F[a:b], nor aggregate calculations like sum, average of a set.
Parameter: **direction**
The direction of sorting. Optional parameter; enum type, enum values are (asc|small_to_large)|(desc|large_to_small); parameter name must be omitted, the default parameter value is asc|small_to_large. Note, must be used together with the "expression" parameter.
> Example: sort Order_example_table by ClientID ascending, Amount descending.
sort ClientID, Amount desc
Result:
OrderID	ClientID	SellerId	Amount	OrderDate
136	ARO	25	899.0	2024-09-23
16	BDR	27	2464.8	2022-04-30
81	BDR	29	1168.0	2023-08-25
108	BDR	12	480.0	2024-04-03
139	BDR	30	166.0	2024-10-11
Parameter: **null**
When sorting, you can choose to place null values at the front or back. Optional parameter, default determined by system configuration; enum type; parameter name cannot be omitted, parameter value cannot be omitted. Two enum values:
- first	 means placing null values first
- last means placing null values last
> Example: sort Order_example_table by ClientID, place null ClientID last
SQLazy: sort ClientID; null last
Parameter: **offset**
Skip the specified number of records before returning. Optional parameter; type is expression/integer; parameter name cannot be omitted, parameter value cannot be omitted; default 0.
> Example: sort Sales_example_table by Amount ascending, skipping the first record when returning.
SQLazy: sort Amount; offset 1
Result:
SalesID	DeptID	Salesperson	Amount
1	10	Zhang San	100
2	10	Li Si	150
3	20	Wang Wu	200
Parameter: **limit**
After skipping, take the first N records. Optional parameter; type is expression/integer; parameter name cannot be omitted, parameter value cannot be omitted.
> Example: sort Sales_example_table by Amount ascending, and take the first 2 records.
SQLazy: sort Amount; limit 2
Result:
SalesID	DeptID	Salesperson	Amount
4	30	Zhao Liu	50
1	10	Zhang San	100
