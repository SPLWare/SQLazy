## Problem description

The legacy SQL has to be interpreted for its computing requirements and rewritten into a form that is easier to maintain.

### Source data

Database table table1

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

### Legacy SQL

```
SELECT *
FROM (
  SELECT t.id, t.Cardboard_Number, t.date_Time, t.ProductionLine_Number
  FROM table1 t
  JOIN (
    SELECT DISTINCT d.id
    FROM (
      SELECT id
      FROM (
        SELECT id, ProductionLine_Number, date_Time,
               MAX(flag) OVER (
                 PARTITION BY ProductionLine_Number
                 ORDER BY date_Time, id
                 ROWS BETWEEN 2 PRECEDING AND 2 FOLLOWING
               ) AS in_range
        FROM (
          SELECT id, Cardboard_Number, date_Time, ProductionLine_Number,
                 CASE WHEN Cardboard_Number = 'spL1ml82N4o' THEN 1 END AS flag
          FROM table1
        ) f
      ) w
      WHERE in_range = 1
    ) d
  ) q ON q.id = t.id
) x
ORDER BY id;
```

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

## Rewrite the SQL with Codex

### Agent prompt

Install SQLazy’s SKILL (download from https://www.sqlazy.com) in Codex, then enter command:

```
sql-to-nsql 
SELECT *
FROM (
  SELECT t.id, t.Cardboard_Number, t.date_Time, t.ProductionLine_Number
  FROM table1 t
  JOIN (
    SELECT DISTINCT d.id
    FROM (
      SELECT id
      FROM (
        SELECT id, ProductionLine_Number, date_Time,
               MAX(flag) OVER (
                 PARTITION BY ProductionLine_Number
                 ORDER BY date_Time, id
                 ROWS BETWEEN 2 PRECEDING AND 2 FOLLOWING
               ) AS in_range
        FROM (
          SELECT id, Cardboard_Number, date_Time, ProductionLine_Number,
                 CASE WHEN Cardboard_Number = 'spL1ml82N4o' THEN 1 END AS flag
          FROM table1
        ) f
      ) w
      WHERE in_range = 1
    ) d
  ) q ON q.id = t.id
) x
ORDER BY id;

Source data
Database table table1
id	Cardboard_Number	date_Time	ProductionLine_Number
2	WDL-005943998-1	2024-02-29 17:13:50	1
4	spL1ml82N4o	2024-02-29 17:13:54	1
5	WDL-005943998-1	2024-03-01 09:44:42	1
6	WDL-005943998-1	2024-03-01 10:34:57	1
7	950024027237	2024-03-01 10:44:57	1
8	950024027237	2024-03-01 10:52:57	1
9	WDL-005943998-1	2024-03-01 13:58:43	2
10	WDL-005943998-1	2024-03-01 13:58:46	2
11	spL1ml82N4o	2024-03-01 14:09:43	2
12	WDL-005943998-1	2024-03-12 15:48:36	2
```

![Picture1png](https://img.scudata.com.cn/file/2026/12/456ea6ea1f3f4e6d86dfbd1e74027fc7_Picture1.png)

### Generated SQLazy script

Codex returns the task description for the SQL.

```
[Goal]
Select original table1 rows containing the marker value spL1ml82N4o within the adjacent five-row window on the same production line.
[Source data]
table1(id, Cardboard_Number, date_Time, ProductionLine_Number) with the ten supplied records.
[Calculation requirements]
Partition by production line, order by date_Time and id, mark spL1ml82N4o as 1, evaluate the maximum marker value across two preceding and two following rows, retain distinct qualifying ids, match the original rows, and order by id.
[Expected result]
id	Cardboard_Number	date_Time	ProductionLine_Number
2	WDL-005943998-1	2024-02-29 17:13:50	1
4	spL1ml82N4o	2024-02-29 17:13:54	1
5	WDL-005943998-1	2024-03-01 09:44:42	1
6	WDL-005943998-1	2024-03-01 10:34:57	1
9	WDL-005943998-1	2024-03-01 13:58:43	2
10	WDL-005943998-1	2024-03-01 13:58:46	2
11	spL1ml82N4o	2024-03-01 14:09:43	2
12	WDL-005943998-1	2024-03-12 15:48:36	2
The final result contains 8 rows, and its ascending id order matches ORDER BY id.
```

Along with it, you also get the location of the SQLazy script, which sits in the project's nsql subdirectory. To run the script in the SQLazy playground, you can enter "View script in a web page link" in Codex.

Then click [the hyperlink](https://www.sqlazy.com/?4m2) in the returned result：

| Name | Anchor | Statement |
| --- | --- | --- |
|  | table1 | sort ProductionLine_Number,date_Time,id |
|  |  | compute if((Cardboard_Number = "spL1ml82N4o") then 1) as flag |
|  |  | compute max flag[-2:2] as in_range partition ProductionLine_Number |
|  |  | filter in_range = 1 |
| selected_ids |  | derive id distinct |
|  |  | match id with selected_ids id |
|  |  | sort id |

You can run it step by step and inspect the intermediate result of each step.

### Compile to SQL

After confirming the logic of the steps above, use the SQLazy compiler to generate the native SQL automatically (MySQL syntax in this case).

```
WITH Value_2 AS (
  SELECT
    id,
    Cardboard_Number,
    date_Time,
    ProductionLine_Number,
    CASE
      WHEN (Cardboard_Number = 'spL1ml82N4o') THEN 1
      ELSE NULL
    END AS flag
  FROM
    table1
),
Value_3 AS (
  SELECT
    id,
    Cardboard_Number,
    date_Time,
    ProductionLine_Number,
    flag,
    MAX(flag) OVER (
      PARTITION BY ProductionLine_Number
      ORDER BY
        ProductionLine_Number ASC,
        date_Time ASC,
        id ASC ROWS BETWEEN 2 PRECEDING
        AND 2 FOLLOWING
    ) AS in_range
  FROM
    Value_2
),
selected_ids AS (
  SELECT
    DISTINCT id
  FROM
    Value_3
  WHERE
    in_range = 1
)
SELECT
  table1.id,
  table1.Cardboard_Number,
  table1.date_Time,
  table1.ProductionLine_Number
FROM
  table1
  INNER JOIN selected_ids ON table1.id = selected_ids.id
ORDER BY
  id ASC
```

**SQLazy lets you describe the logic in business language instead of writing nested queries in SQL syntax.** This six-level nested legacy SQL comes down to seven short statements: sort by production line, date_Time and id; mark the target cardboard number as 1; take the max of that mark over two rows either side of each row; keep the rows where the max is 1; reduce them to distinct ids; match those ids back to table1; and order by id. Written by hand, the same logic needs a CASE to build the mark, a MAX() OVER (… ROWS BETWEEN 2 PRECEDING AND 2 FOLLOWING) to sweep the neighbourhood, a separate dedupe step followed by a join back to the original table, and four levels of parentheses before you even reach the table being scanned; change the offset and you have to locate the right window frame in the innermost layer. SQLazy keeps each of those steps as one business sentence that can be run on its own to inspect the intermediate result, with the offset written once, as flag[-2:2], so what you edit is the statement, not the nesting.
