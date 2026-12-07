## Problem description

### Computing objective

*For each account, merge overlapping time intervals into new, non-overlapping intervals.*

### Source data

Database table tb：

| account_id | start_date | end_date |
| --- | --- | --- |
| A | 2019-06-20 | 2019-06-29 |
| A | 2019-06-25 | 2019-07-25 |
| A | 2019-07-20 | 2019-08-26 |
| A | 2019-12-25 | 2020-01-25 |
| A | 2021-04-27 | 2021-07-27 |
| A | 2021-06-25 | 2021-07-14 |
| A | 2021-07-10 | 2021-08-14 |
| A | 2021-09-10 | 2021-11-12 |
| B | 2019-07-13 | 2020-07-14 |
| B | 2019-06-25 | 2019-08-26 |

### Expected result

| account_id | start_date | end_date |
| --- | --- | --- |
| A | 2019-06-20 | 2019-08-26 |
| A | 2019-12-25 | 2020-01-25 |
| A | 2021-04-27 | 2021-08-14 |
| A | 2021-09-10 | 2021-11-12 |
| B | 2019-06-25 | 2020-07-14 |

### Explanation

The first block of account A covers 2019-06-20 through 2019-06-29, 2019-06-25 through 2019-07-25 and 2019-07-20 through 2019-08-26; the three intervals overlap, so they merge into 2019-06-20 through 2019-08-26.

The three 2021 intervals of account A (04-27 to 07-27, 06-25 to 07-14, 07-10 to 08-14) are connected, so they merge into 2021-04-27 through 2021-08-14; 2019-12-25 to 2020-01-25 and 2021-09-10 to 2021-11-12 are separate and stay as they are.

The two intervals of account B overlap, so they merge into 2019-06-25 through 2020-07-14.

## Write SQL with Trae

### Agent prompt

Install SQLazy’s SKILL（downland from https://www.sqlazy.com) in Trae, then enter command:

```
sqlazy-planning 
Computing objective
For each account, merge overlapping time intervals into new, non-overlapping intervals.

Source data
Database table tb: 
 account_id 	 start_date 	 end_date 
 A 	 2019-06-20 	 2019-06-29 
 A 	 2019-06-25 	 2019-07-25 
 A 	 2019-07-20 	 2019-08-26 
 A 	 2019-12-25 	 2020-01-25 
 A 	 2021-04-27 	 2021-07-27 
 A 	 2021-06-25 	 2021-07-14 
 A 	 2021-07-10 	 2021-08-14 
 A 	 2021-09-10 	 2021-11-12 
 B 	 2019-07-13 	 2020-07-14 
 B 	 2019-06-25 	 2019-08-26 
 
Expected result 
 account_id 	 start_date 	 end_date 
 A 	 2019-06-20 	 2019-08-26 
 A 	 2019-12-25 	 2020-01-25 
 A 	 2021-04-27 	 2021-08-14 
 A 	 2021-09-10 	 2021-11-12 
 B 	 2019-06-25 	 2020-07-14
```

![Picture1png](https://img.scudata.com.cn/file/2026/12/f9d6de560f974360b7a16171540fc24c_Picture1.png)

### Generate SQLazy code

Trae will return a SQLazy script located in the project's`nsql` subdirectory. You can load the test data and open the script in the SQLazy playground; first enter the command "View script in a web page" in Trae.

![Picture2png](https://img.scudata.com.cn/file/2026/12/0e8b47d0098b46bd9c3582a3dc3494d1_Picture2.png)
Then click [the hyperlink](https://www.sqlazy.com/?2Z2) in the returned result：

![Picture3png](https://img.scudata.com.cn/file/2026/12/2902fb1b1cf84eb6ab13b3ed923897cd_Picture3.png)

| Name | Anchor | Statement |
| --- | --- | --- |
|  | tb | sort account_id, start_date |
|  |  | compute max end_date[-9999:0] as running_end partition account_id |
|  |  | segment condition (account_id[-1] isnull) or (account_id <> account_id[-1]) or (start_date > running_end[-1]) as seg_no |
|  |  | summarize first start_date as start_date, max end_date as end_date group account_id, seg_no |
|  |  | derive account_id, start_date, end_date |

You can execute it step by step and observe the intermediate results at each stage.

### Compile to SQL

After confirming the logic of the above steps, use the SQLazy compiler to automatically generate native SQL (MySQL syntax in this case).

```
WITH Value_3 AS (
  SELECT
    account_id,
    start_date,
    end_date,
    running_end,
    1 + SUM(
      CASE
        WHEN col__13 IS NULL
        OR (account_id <> col__14)
        OR (start_date > col__15) THEN 1
        ELSE 0
      END
    ) OVER (
      ORDER BY
        account_id ASC,
        start_date ASC ROWS UNBOUNDED PRECEDING
    ) AS seg_no
  FROM
    (
      SELECT
        account_id,
        start_date,
        end_date,
        running_end,
        LAG(account_id) OVER (
          ORDER BY
            account_id ASC,
            start_date ASC
        ) AS col__13,
        LAG(account_id) OVER (
          ORDER BY
            account_id ASC,
            start_date ASC
        ) AS col__14,
        LAG(running_end) OVER (
          ORDER BY
            account_id ASC,
            start_date ASC
        ) AS col__15
      FROM
        (
          SELECT
            account_id,
            start_date,
            end_date,
            MAX(end_date) OVER (
              PARTITION BY account_id
              ORDER BY
                account_id ASC,
                start_date ASC ROWS BETWEEN 9999 PRECEDING
                AND CURRENT ROW
            ) AS running_end
          FROM
            tb Value_1
        ) Value_2
    ) t_2
),
t_5 AS (
  SELECT
    account_id,
    start_date,
    end_date,
    running_end,
    seg_no,
    FIRST_VALUE(start_date) OVER (
      PARTITION BY account_id,
      seg_no
      ORDER BY
        account_id ASC,
        start_date ASC
    ) AS col__4
  FROM
    Value_3
),
Value_4 AS (
  SELECT
    account_id,
    seg_no,
    MAX(col__4) AS start_date,
    MAX(end_date) AS end_date
  FROM
    t_5
  GROUP BY
    account_id,
    seg_no
)
SELECT
  account_id,
  start_date,
  end_date
FROM
  Value_4
ORDER BY
  CASE
    WHEN account_id IS NULL THEN 1
    ELSE 0
  END,
  account_id ASC,
  CASE
    WHEN start_date IS NULL THEN 1
    ELSE 0
  END,
  start_date ASC
```

 **SQLazy lets you describe the logic in business language instead of writing nested queries in SQL syntax.** In this "merge overlapping intervals" example, the core idea is: sort by account and start date, keep the running maximum of end dates, start a new segment whenever the next start date passes that running maximum, and aggregate each segment. If you hand-wrote the SQL, you would have to build MAX() OVER() running aggregates, handle window frames, compare against LAG(), and deal with NULLs and dialect differences. SQLazy breaks the whole logic into four independently verifiable steps, sorting (sort), running maximum (compute max), segmenting (segment) and aggregating (summarize), followed by a final projection (derive). Each step can be run on its own so you can inspect the intermediate result; window frames and dialect differences are handled by the compiler that generates the final executable SQL.

 **SQLazy Online Experience:** [sqlazy.com](https://sqlazy.com/) (free, no registration required)

 **SQLazy Repository:** [github.com/SPLWare/SQLazy](https://github.com/SPLWare/SQLazy)
