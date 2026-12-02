## Problem description

### Computing objective

*Group adjacent records that have the same value. For each group, take its own start time as the start time and the start time of the next group as the end time, then build a new two-dimensional table from these. For the last group, the start time of the next group is fixed at "9999-12-31 00:00:00".*

### Source data

Database table events：

| id | value | timestamp |
| --- | --- | --- |
| 1 | 1 | 2023-11-10 13:00:00 |
| 2 | 2 | 2023-11-11 13:00:00 |
| 3 | 2 | 2023-11-12 13:00:00 |
| 4 | 1 | 2023-11-13 13:00:00 |
| 5 | 1 | 2023-11-14 13:00:00 |
| 6 | 1 | 2023-11-15 13:00:00 |
| 7 | 2 | 2023-11-16 13:00:00 |
| 8 | 2 | 2023-11-17 13:00:00 |
| 9 | 1 | 2023-11-18 13:00:00 |

### Expected result

| id | value | effective_from | effective_to |
| --- | --- | --- | --- |
| 1 | 1 | 2023-11-10 13:00:00 | 2023-11-11 13:00:00 |
| 2 | 2 | 2023-11-11 13:00:00 | 2023-11-13 13:00:00 |
| 4 | 1 | 2023-11-13 13:00:00 | 2023-11-16 13:00:00 |
| 7 | 2 | 2023-11-16 13:00:00 | 2023-11-18 13:00:00 |
| 9 | 1 | 2023-11-18 13:00:00 | 9999-12-31 00:00:00 |

### Explanation

The 1st group has value 1 and contains only the 1st record; it is merged into 2023-11-10 13:00:00 2023-11-11 13:00:00 (the time of the next change)

The 2nd group has value 2 and contains records 2-3; it is merged into 2023-11-11 13:00:00 2023-11-13 13:00:00 (the time of the next change)

The last group has value 1 and contains only the last record; it is merged into 2023-11-18 13:00:00 9999-12-31 00:00:00 (for the last group, the time of the next change is 9999-12-31)

## Write SQL with Trae

### Agent prompt

Install SQLazy’s SKILL（downland from https://www.sqlazy.com  )in Trae, then enter command:

```
sqlazy-planning 
Computing objective
Group adjacent records that have the same value. For each group, take its own start time as the start time and the start time of the next group as the end time, then build a new two-dimensional table from these. For the last group, the start time of the next group is fixed at "9999-12-31 00:00:00".

Source data
Database table events: 
 id 	 value 	 timestamp 
 1 	 1 	 2023-11-10 13:00:00 
 2 	 2 	 2023-11-11 13:00:00 
 3 	 2 	 2023-11-12 13:00:00 
 4 	 1 	 2023-11-13 13:00:00 
 5 	 1 	 2023-11-14 13:00:00 
 6 	 1 	 2023-11-15 13:00:00 
 7 	 2 	 2023-11-16 13:00:00 
 8 	 2 	 2023-11-17 13:00:00 
 9 	 1 	 2023-11-18 13:00:00 
 
Expected result 
 id 	 value 	 effective_from 	 effective_to 
 1 	 1 	 2023-11-10 13:00:00 	 2023-11-11 13:00:00 
 2 	 2 	 2023-11-11 13:00:00 	 2023-11-13 13:00:00 
 4 	 1 	 2023-11-13 13:00:00 	 2023-11-16 13:00:00 
 7 	 2 	 2023-11-16 13:00:00 	 2023-11-18 13:00:00 
 9 	 1 	 2023-11-18 13:00:00 	 9999-12-31 00:00:00
```

![Picture8png](https://img.scudata.com.cn/file/2026/11/b0cd6250cb9c4e93bcf86710005543b0_Picture8.png)

### Generate SQLazy code

Trae will return a SQLazy script located in the project's`nsql` subdirectory. You can load the test data and open the script in the SQLazy playground; first enter the command "View script in a web page" in Trae.

![Picture6png](https://img.scudata.com.cn/file/2026/11/a9a5b88c55924a639598de7aa16f899a_Picture6.png)
Then click "[SQLazy web view](https://www.sqlazy.com/?4Vh)" in the returned result：

![Picture7png](https://img.scudata.com.cn/file/2026/11/4bbda0394aec4793b71e463ea5029ae7_Picture7.png)

| Name | Anchor | Statement |
| --- | --- | --- |
|  | events | events:sort timestamp, id |
|  |  | segment value change as segment_id |
|  |  | summarize first id as id, first value as value, first timestamp as effective_from group segment_id |
|  |  | compute if(effective_from[1] isnull then datetime("9999-12-31 00:00:00") else effective_from[1]) as effective_to |
|  |  | derive id, value, effective_from, effective_to |

You can execute it step by step and observe the intermediate results at each stage.

### Compile to SQL

After confirming the logic of the above steps, use the SQLazy compiler to automatically generate native SQL (MySQL syntax in this case).

```
WITH Value_2 AS (
		SELECT id, value, timestamp
			, SUM(CASE
				WHEN value <> col__1 THEN 1
				ELSE 0
			END) OVER (ORDER BY timestamp ASC, id ASC ROWS UNBOUNDED PRECEDING) + 1 AS segment_id
		FROM (
			SELECT Value_1.*, LAG(value, 1) OVER (ORDER BY timestamp ASC, id ASC) AS col__1
			FROM Value_1
		) sub__2
	),
	Value_3 AS (
		SELECT segment_id, MAX(col_3) AS id, MAX(col_5) AS value
			, MAX(col_6) AS effective_from
		FROM (
			SELECT id, value, timestamp, segment_id
				, FIRST_VALUE(id) OVER (PARTITION BY segment_id ORDER BY timestamp ASC, id ASC) AS col_3
				, FIRST_VALUE(value) OVER (PARTITION BY segment_id ORDER BY timestamp ASC, id ASC) AS col_5
				, FIRST_VALUE(timestamp) OVER (PARTITION BY segment_id ORDER BY timestamp ASC, id ASC) AS col_6
			FROM Value_2
		) t_7
		GROUP BY segment_id
	)
SELECT id, value, effective_from
	, CASE
		WHEN LEAD(effective_from, 1) OVER (ORDER BY segment_id) IS NULL THEN STR_TO_DATE('9999-12-31 00:00:00', '%Y-%m-%d %H:%i:%s')
		ELSE LEAD(effective_from, 1) OVER (ORDER BY segment_id)
	END AS effective_to
FROM Value_3
ORDER BY segment_id
```

SQLazy lets you **describe the logic in business language instead of writing nested queries in SQL syntax** . In this "merge adjacent identical values into time periods" example, the core idea compresses into a single clause —`segment value change` — which maps directly to the business rule "when the value changes, start a new group." If you hand-wrote the SQL, you would have to build LAG/LEAD or a self-join yourself, determine group boundaries, handle the NULL cases where the first row has no previous row and the last group has no next row, and write a separate version for the window-function dialect of every database. SQLazy, by contrast, breaks the whole logic into five independently verifiable steps: ordering the rows (`sort` ), segmenting on value changes (`segment` ), taking the first record of each group (`summarize … group` ), using the next segment's start time as the end time while falling back to`9999-12-31` for the last segment (`compute … isnull` ), and finally projecting the target columns (`derive` ). Each step can be run on its own so you can inspect the intermediate result; you only need to confirm the business meaning of each step — "is the ordering right, are the group numbers right, is the first record of each group right, is the fallback for the last segment right?" — while window boundaries and dialect differences are handled by the compiler that generates the final executable SQL.

 **SQLazy Online Experience:** [sqlazy.com](https://sqlazy.com/) (free, no registration required)

 **SQLazy Repository:** [github.com/SPLWare/SQLazy](https://github.com/SPLWare/SQLazy)
