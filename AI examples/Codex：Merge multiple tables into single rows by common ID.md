## Problem description

### Computing objective

*Group the records by ProductionLine_Number, sort them by date_Time within each group, find all records whose Cardboard_Number equals the specified board number, take the N records before and after each of them (N is the specified offset), remove duplicates, and build a new two-dimensional table.*

### Source data

Database table table1:

| id | Cardboard_Number | date_Time | ProductionLine_Number |
| --- | --- | --- | --- |
| 2 | WDL-005943998-1 | 2024-02-29 17:13:50 | 1 |
| 4 | spL1ml82N4o | 2024-02-29 17:13:54 | 1 |
| 5 | WDL-005943998-1 | 2024-03-01 09:44:42 | 1 |
| 6 | WDL-005943998-1 | 2024-03-01 10:34:57 | 1 |
| 7 | 950024027237 | 2024-03-01 10:44:57 | 1 |
| 8 | 950024027237 | 2024-03-01 10:52:57 | 1 |
| 9 | WDL-005943998-1 | 2024-03-01 13:58:43 | 2 |
| 10 | WDL-005943998-1 | 2024-03-01 13:58:46 | 2 |
| 11 | spL1ml82N4o | 2024-03-01 14:09:43 | 2 |
| 12 | WDL-005943998-1 | 2024-03-12 15:48:36 | 2 |

### Expected result

| id | Cardboard_Number | date_Time | ProductionLine_Number |
| --- | --- | --- | --- |
| 2 | WDL-005943998-1 | 2024-02-29 17:13:50 | 1 |
| 4 | spL1ml82N4o | 2024-02-29 17:13:54 | 1 |
| 5 | WDL-005943998-1 | 2024-03-01 09:44:42 | 1 |
| 6 | WDL-005943998-1 | 2024-03-01 10:34:57 | 1 |
| 7 | 950024027237 | 2024-03-01 10:44:57 | 1 |
| 9 | WDL-005943998-1 | 2024-03-01 13:58:43 | 2 |
| 10 | WDL-005943998-1 | 2024-03-01 13:58:46 | 2 |
| 11 | spL1ml82N4o | 2024-03-01 14:09:43 | 2 |
| 12 | WDL-005943998-1 | 2024-03-12 15:48:36 | 2 |

### Explanation

The 1st record of production line 1 is id=2 and its board number is WDL-005943998-1, which is a matching record. The offset is 1, there is no record before it, so 1 record after it is taken and id=4 comes in.

The 3rd record id=5 and the 4th record id=6 of production line 1 are also matching records. Taking 1 record before and after each of them brings in id=4, 5, 6 and 7; id=7 is not a matching record itself, it is only brought in by id=6 and does not extend any further.

id=8 is left out: it is the 6th record of production line 1, and the nearest matching record id=6 is 2 positions away with id=7 in between, which is beyond the offset 1. All 4 records of production line 2 are within 1 record before or after a matching record, so they are all kept.

## Write SQL with Trae

### Agent prompt

Install SQLazy’s SKILL (download from https://www.sqlazy.com) in Trae, then enter command:

```
sqlazy-planning 
Computing objective 
Group by ProductionLine_Number, sort by date_Time in ascending order within each group, find all records whose Cardboard_Number equals the specified string, take the N records before and after each of them (N is the specified offset), remove duplicate records, and build a new two-dimensional table. 
Two parameter sets to verify: 
1) Cardboard_Number = 'WDL-005943998-1', offset N = 1. Use this parameter set directly in the code. 
2) Cardboard_Number = 'spL1ml82N4o', offset N = 2. 

Source data 
Database table table1: 
 id 	 Cardboard_Number 	 date_Time 	 ProductionLine_Number 
 2 	 WDL-005943998-1 	 2024-02-29 17:13:50 	 1 
 4 	 spL1ml82N4o 	 2024-02-29 17:13:54 	 1 
 5 	 WDL-005943998-1 	 2024-03-01 09:44:42 	 1 
 6 	 WDL-005943998-1 	 2024-03-01 10:34:57 	 1 
 7 	 950024027237 	 2024-03-01 10:44:57 	 1 
 8 	 950024027237 	 2024-03-01 10:52:57 	 1 
 9 	 WDL-005943998-1 	 2024-03-01 13:58:43 	 2 
 10 	 WDL-005943998-1 	 2024-03-01 13:58:46 	 2 
 11 	 spL1ml82N4o 	 2024-03-01 14:09:43 	 2 
 12 	 WDL-005943998-1 	 2024-03-12 15:48:36 	 2 

Expected result 
Parameter 1 (Cardboard_Number = 'WDL-005943998-1', offset N = 1): 
 id 	 Cardboard_Number 	 date_Time 	 ProductionLine_Number 
 2 	 WDL-005943998-1 	 2024-02-29 17:13:50 	 1 
 4 	 spL1ml82N4o 	 2024-02-29 17:13:54 	 1 
 5 	 WDL-005943998-1 	 2024-03-01 09:44:42 	 1 
 6 	 WDL-005943998-1 	 2024-03-01 10:34:57 	 1 
 7 	 950024027237 	 2024-03-01 10:44:57 	 1 
 9 	 WDL-005943998-1 	 2024-03-01 13:58:43 	 2 
 10 	 WDL-005943998-1 	 2024-03-01 13:58:46 	 2 
 11 	 spL1ml82N4o 	 2024-03-01 14:09:43 	 2 
 12 	 WDL-005943998-1 	 2024-03-12 15:48:36 	 2 
For parameter 2 (Cardboard_Number = 'spL1ml82N4o', offset N = 2), the result ids are: 2 4 5 6 9 10 11 12 
```

![Picture6png](https://img.scudata.com.cn/file/2026/12/a85ca4e0c8244eb4b6ed92af13550b14_Picture6.png)

### Generate SQLazy code

Trae will return a SQLazy script located in the project's`nsql` subdirectory. You can load the test data and open the script in the SQLazy playground; first enter the command "View script in a web page" in Trae.

![Picture7png](https://img.scudata.com.cn/file/2026/12/ce20f549103845869e789ee2c73d55a1_Picture7.png)
Then click [the hyperlink](https://www.sqlazy.com/?3vS) in the returned result：

![Picture8png](https://img.scudata.com.cn/file/2026/12/647efe67929743a4a25783157219d6be_Picture8.png)

| Name | Anchor | Statement |
| --- | --- | --- |
|  |  | parameter "WDL-005943998-1" as targetBoard |
|  | table1 | table1:sort ProductionLine_Number, date_Time |
|  |  | compute if(Cardboard_Number = targetBoard then 1 else 0) as hitFlag |
|  |  | compute max hitFlag[-1:1] as windowHit partition ProductionLine_Number |
|  |  | filter windowHit = 1 |
|  |  | derive id, Cardboard_Number, date_Time, ProductionLine_Number |

You can execute it step by step and observe the intermediate results at each stage.

### Compile to SQL

After confirming the logic of the above steps, substitute the parameter declared in the first step with the example value (targetBoard = WDL-005943998-1), then use the SQLazy compiler to automatically generate native SQL (MySQL syntax in this case).

```
WITH Value_4 AS (
  SELECT
    id,
    Cardboard_Number,
    date_Time,
    ProductionLine_Number,
    hitFlag,
    windowHit
  FROM
    (
      SELECT
        id,
        Cardboard_Number,
        date_Time,
        ProductionLine_Number,
        CASE
          WHEN Cardboard_Number = 'WDL-005943998-1' THEN 1
          ELSE 0
        END AS hitFlag,
        MAX(
          (
            CASE
              WHEN Cardboard_Number = 'WDL-005943998-1' THEN 1
              ELSE 0
            END
          )
        ) OVER (
          PARTITION BY ProductionLine_Number
          ORDER BY
            ProductionLine_Number ASC,
            date_Time ASC ROWS BETWEEN 1 PRECEDING
            AND 1 FOLLOWING
        ) AS windowHit
      FROM
    table1 Value_1
    ) Value_3
  WHERE
    windowHit = 1
)
SELECT
  id,
  Cardboard_Number,
  date_Time,
  ProductionLine_Number
FROM
  Value_4
ORDER BY
  CASE
    WHEN ProductionLine_Number IS NULL THEN 1
    ELSE 0
  END,
  ProductionLine_Number ASC,
  CASE
    WHEN date_Time IS NULL THEN 1
    ELSE 0
  END,
  date_Time ASC
```

SQLazy lets you **describe the logic in business language instead of writing nested queries in SQL syntax**. In this "search for adjacent records around a matching board number" example, the core is three steps: flag the matching records, look one record before and after every row, and keep the rows that see a flag. That maps directly to the business rule "give me the neighbours of every matching board number". If you hand-wrote the SQL, you would have to build the CASE flags yourself, get the ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING frame right, deal with the first and last row of every production line, and rewrite it for each database dialect. SQLazy, by contrast, breaks the whole logic into six independently verifiable steps: declaring the parameter (`parameter`), ordering the rows (`sort`), flagging the matches (`compute ... if`), scanning one row before and after (`compute ... max ... [-1:1] partition`), keeping the rows that see a flag (`filter`), and projecting the target columns (`derive`). Each step can be run on its own so you can inspect the intermediate result; you only need to confirm the business meaning of each step, while window boundaries and dialect differences are handled by the compiler that generates the final executable SQL.

**SQLazy Online Experience:** [sqlazy.com](https://sqlazy.com/) (free, no registration required)

**SQLazy Repository:** [github.com/SPLWare/SQLazy](https://github.com/SPLWare/SQLazy)
