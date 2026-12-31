### Action: summarize

When the whole set has only one item, a single-value variable can be generated and referenced directly afterwards; when compiling to SQL, WITH is no longer needed.

#### Mode Determination (Highest Priority, Must Execute First)
Summarize has two mutually exclusive aggregation modes: 1. single aggregation 2. double aggregation
Single aggregation means: a summary column (a set of summary parameters) executes only one value aggregation algorithm, i.e., an aggregation algorithm that reduces multiple records to a single value, specifically: first, last, sum, max, min, count, icount, avg, concat. Syntax: [align] [join <table_name>] [summarize {[value_aggregation_algorithm] [<aggregated_expression>] [with] [condition <filter_condition>] [as <new_column_name>]}] [group {[<group_expression>] [as <new_column_name>]}]
Double aggregation means: a summary column (a set of summary parameters) needs to perform two aggregations. The first is a record aggregation algorithm, which reduces multiple records to one record or multiple records with the same value, specifically: argmax, argmin. For example, the record with the maximum order amount; when the maximum value is not repeated, the result is one record; when the maximum value is repeated, the result is multiple records. After the first aggregation algorithm, the second value aggregation algorithm (the aggregation algorithm that reduces multiple records to a single value) must be immediately executed to get the final result. For instance, the first aggregation finds multiple records with the maximum order amount, and the second aggregation calculates the sum of amounts from these records; the complete algorithm is to find the sum of amounts of the records with the maximum order amount. SQLazy's double aggregation is similar to SQL's KEEP function. Syntax: [align] [join <table_name>] [summarize {[record_aggregation_algorithm] [<aggregated_expression>] [value_aggregation_algorithm] [<aggregated_expression>] [with] [condition <filter_condition>] [as <new_column_name>]}] [group {[<group_expression>] [as <new_column_name>]}]
Determination Rules (Must Execute Strictly):
If the aggregation calculation expressed by the natural language includes: argmax, argmin
→ must use double aggregation.
Conversely, if the aggregation calculation expressed by the natural language does not include: argmax, argmin, but only: first, last, sum, max, min, count, icount, avg, concat.
→ must use single aggregation
If both appear or semantics conflict:
→ output error, guessing is not allowed
If argmax or argmin is not explicitly expressed:
→ default to single aggregation.
#### Parameter Structure Description
> Structural note: Summary/group both correspond to table-type parameters; when field names are omitted, field order follows the same rule as parameter order, matching by type and agreed order (corresponding to spec L96 new sentence); [aggr] before [item].
The parameters of this action are composed of four parts: align, join, summary and group. align is a boolean switch: when this parameter is present, the join part uses a left join; when omitted, it uses a full join; this parameter has no effect when there is no join parameter. The join part's parameter name is "join", cannot be omitted, and the parameter value is a table identifier. The summary part's parameter name is "summary", must be omitted. It consists of one or more sets of identically structured parameters, each set representing a summary column. For single aggregation, one set of parameters is composed of 5 parameters: [value_aggregation_algorithm] [<aggregated_expression>] [with] [condition <filter_condition>] [as <new_column_name>]; for double aggregation, one set of parameters is composed of 7 parameters: [record_aggregation_algorithm] [<aggregated_expression>] [value_aggregation_algorithm] [<aggregated_expression>] [with] [condition <filter_condition>] [as <new_column_name>]. The group part's parameter name is "group", cannot be omitted, and also consists of one or more sets of identically structured parameters, each set representing a group column, composed of 2 parameters: [<group_expression>] [as <new_column_name>]. First, explain the align and join parameters, then the summary part parameters.
#### Parameter Descriptions
Parameter: **align**
Controls the join type of parameter **join**: when this parameter is present, use a left join; when omitted, use a full join. Optional parameter; type is boolean; parameter name cannot be omitted, parameter value must be omitted. This parameter has no effect when there is no parameter **join**.
> Example: Count the sales records of each department in Sales_example_table and attach the counts to Department_example_table; use parameter **align** to make a left join, keeping only the departments in Department_example_table.
SQLazy: summarize align join Sales_example_table; count 1 as SalesCount; group DeptID
Result:
DeptID	DeptName	Budget	SalesCount
10	Sales	500	2
20	IT	800	1
40	HR	300	null
Parameter: **join**
On the current summary table, attach a new summary table: summarize the table specified by the parameter using the same summary and group settings, then make a one-to-one full join with the grouping field and the primary key of the current table; if the join fields do not match, report an error. When parameter **align** is specified, use a left join instead. Optional parameter; type is identifier; parameter name cannot be omitted, parameter value cannot be omitted.
> Example: group Sales_example_table by SalesID and summarize the total Amount; summarize Sales_example_table again with the same grouping and summary settings, and full join it with the current summary table as the join table.
SQLazy: summarize join Sales_example_table; sum Amount as TotalAmount; group SalesID
Result:
SalesID	DeptID	Salesperson	Amount	TotalAmount
1	10	Zhang San	100	100
2	10	Li Si	150	150
3	20	Wang Wu	200	200
4	30	Zhao Liu	50	50
Parameter: **aggregated_expression**
The expression targeted when performing aggregation calculation on data within a group, usually an expression related to the original column, including a single column (a type of expression). For example: UnitPrice*Quantity, an expression containing multiple columns; Amount, a single column. Required parameter; type is expression; parameter name must be omitted, parameter value cannot be omitted. Note, this parameter must be used together with the **value_aggregation_algorithm** or **record_aggregation_algorithm**. A certain summary column has only one **aggregated_expression** parameter for single aggregation, and definitely two **aggregated_expression** parameters for double aggregation. Note, this parameter does not support cross-row calculation and aggregation calculation, i.e., the expression cannot contain relative position calculations like F[i], F[a:b], nor aggregate calculations like sum, average of a set.
Parameter: **value_aggregation_algorithm**
A fixed algorithm that aggregates data within a group to produce a single numeric value. Required parameter; enum type; parameter name must be omitted, parameter value, when omitted, means taking any member. This parameter must be used together with the **aggregated_expression** parameter.
The enum values are as follows:
first, last: i.e., the first item, the last item, usually only meaningful with prior sorting.
sum, avg, icount, max, min: understood by common sense.
count: understood by common sense. This enum value must also be paired with the **aggregated_expression**. If there is no explicit **aggregated_expression** in the user's instruction, use the row number field # instead (or any field name, any constant), e.g., SQLazy: summarize count #.
concat: use the [with] parameter as a delimiter to concatenate the <aggregated_expression> into a large string. This is a special value aggregation algorithm.

> Find the maximum and minimum Amount of Order_example_table.
SQLazy: summarize max Amount, min Amount
Result:
maxAmount	minAmount
20000	231
Explanation: "maxAmount" and "minAmount" are the column names of the summary result, automatically generated by the system. If you want to specify column names, use the **as <new_column_name>** parameter.


Parameter: **[with]**
When the **value_aggregation_algorithm** is "concat", this parameter specifies the delimiter (string) used for concatenation. Optional parameter, default is empty string ""; string type; parameter name cannot be omitted, parameter value cannot be omitted. Note, this parameter is only needed when [value_aggregation_algorithm] is concat; not needed for other enum values.
 > Example: Group Order_example_table by SellerId, concatenate the Client field of each group with a comma into a large string, name the new column "ClientList"
SQLazy: summarize concat Client; with ","; as ClientList; group SellerId
Partial results:
SellerId	ClientList
1	TAS,DSGC,GC,HU
3	JFS,NR,KT,JFE,RA
4	NR,EGH,WTC,RHD,ERN,GC
5	WVF,WZ,XY,PAER,SPLI,YZ,ERN,CHO,QU
Parameter: **condition <filter_condition>**
Before aggregation, records within a group can be filtered first. Optional parameter; type is conditional expression; parameter name cannot be omitted.
> Filter records that meet the conditional expression "OrderDate_year=2019 or OrderDate_year=2020", then find the maximum Amount.
SQLazy: summarize max Amount; condition (OrderDate_year=2019 or OrderDate_year=2020)
Result:
OrderID	ClientID	SellerId	maxAmount	OrderDate
87	WF	15	19000	2019-03-04
42	VET	12	19000	2020-04-08

Parameter: **record_aggregation_algorithm**
A fixed algorithm that aggregates data within a group to produce a single record or multiple records with the same value. Required parameter; enum type; parameter name must be omitted, parameter value can be omitted. This parameter is definitely for double aggregation, must be used together with the **aggregated_expression** parameter and the **value_aggregation_algorithm** parameter.
The enum values are as follows:
argmax, argmin: the record corresponding to the maximum or minimum of the **aggregated_expression**; if multiple same maximums exist, multiple records are returned.
> Based on Order_example_table, find 2 summary values: the maximum Amount of the record with the latest order date; the total Amount.
SQLazy: summarize argmax OrderDate max Amount, sum Amount
Result:
argmaxOrderDatemaxAmount	sumAmount
20000	4500000
Explanation: "argmaxOrderDatemaxAmount" and "sumAmount" are the column names of the summary result, automatically generated by the system. If you want to specify column names, use the **as <new_column_name>** parameter.

Parameter: **group_expression**
The expression used for grouping, can be a single field (a type of expression). For example, calculate the first 6 digits of the ID_card field as the grouping field "Region". When grouping by multiple columns, multiple sets of parameters are needed, each with one group column parameter. Required parameter (when the group part's parameters exist); type is expression; parameter name must be omitted. Note, this parameter does not support cross-row calculation and aggregation calculation, i.e., the expression cannot contain relative position calculations like F[i], F[a:b], nor aggregate calculations like sum, average of a set. After grouping, the result set is considered ordered by the grouping items and can be used for subsequent cross-row calculations; a warning is issued when a grouping field is neither a date field nor a dimension-type field.
>> Group the Order_Analysis_table by Year and ClientID, find the maximum and minimum Amount for each group.
SQLazy: summarize max Amount, min Amount; group Year, ClientID
Result:
Year	ClientID	maxAmount	minAmount
2019	WF		19000	2100
2020	WF		12800	2200
2021	WF		14100	1300
2019	TEF		13000	2200
2020	ETF		23000	3100
Parameter: **as <new_column_name>**
Summary results and group columns can have new column names automatically generated by the system, or specified using this parameter. Optional parameter; type is (column) identifier; parameter name cannot be omitted. Note that the group part also has a parameter with the same name, with similar meaning and usage.
> Find the maximum and minimum Amount of Order_example_table, named Large_Order_Amount and Small_Order_Amount respectively.
SQLazy: summarize max Amount as Large_Order_Amount, min Amount as Small_Order_Amount
Result:
Large_Order_Amount	Small_Order_Amount
20000	231
Note: if the **as <new_column_name>** parameter is omitted, it means automatic naming by the system.
