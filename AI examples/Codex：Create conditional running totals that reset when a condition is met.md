## Problem description

### Computing objective

Add a computed column output in ascending id order: when logic equals t, output is set to 1; otherwise output is accumulated, taking the previous row's output plus val.

### Source data

Database table table_t1：

| id | logic | val |
| --- | --- | --- |
| 1 | t | 1 |
| 2 | f | 2 |
| 3 | f | 3 |
| 4 | f | 4 |
| 5 | t | 0 |
| 6 | f | 1 |
| 7 | f | 2 |

### Expected result

| id | logic | val | output |
| --- | --- | --- | --- |
| 1 | t | 1 | 1 |
| 2 | f | 2 | 3 |
| 3 | f | 3 | 6 |
| 4 | f | 4 | 10 |
| 5 | t | 0 | 1 |
| 6 | f | 1 | 2 |
| 7 | f | 2 | 4 |

### Explanation

Row 1 has logic=t, so output is 1.

Rows 2-4 have logic=f and keep accumulating inside the same run: 1+2=3, 3+3=6, 6+4=10.

Row 5 hits t again, so output resets to 1; rows 6-7 accumulate to 2 and 4.

## Write SQL with Codex

### Agent prompt

Install SQLazy’s SKILL (download from https://www.sqlazy.com) in Codex, then enter command:

```
sqlazy-planning 
Computing objective
Add a computed column output in ascending id order: when logic equals t, output is set to 1; otherwise output is accumulated, taking the previous row's output plus val. Note: create in-memory tables and compute directly on them.

Source data
Database table table_t1: 
 id 	 logic 	 val 
 1 	 t 	 1 
 2 	 f 	 2 
 3 	 f 	 3 
 4 	 f 	 4 
 5 	 t 	 0 
 6 	 f 	 1 
 7 	 f 	 2 
 
Expected result 
 id 	 logic 	 val 	 output 
 1 	 t 	 1 	 1 
 2 	 f 	 2 	 3 
 3 	 f 	 3 	 6 
 4 	 f 	 4 	 10 
 5 	 t 	 0 	 1 
 6 	 f 	 1 	 2 
 7 	 f 	 2 	 4
```

![Picture3png](https://img.scudata.com.cn/file/2026/12/fa5b19c1e1e94991a1ec55bc67164335_Picture3.png)

### Generate SQLazy code

Codex will return a SQLazy script located in the project's `nsql` subdirectory. You can load the test data and open the script in the SQLazy playground; first enter the command "View script in a new web page" in Codex.

![Picture4png](https://img.scudata.com.cn/file/2026/12/d144308530b94c9798f6c82dfc9744c2_Picture4.png)
Then click [the hyperlink](https://www.sqlazy.com/?31W) in the returned result：

![Picture5png](https://img.scudata.com.cn/file/2026/12/69c97d93c9aa483da7b92b24a1c1b4e8_Picture5.png)

| Name | Anchor | Statement |
| --- | --- | --- |
|  | table_t1 | sort id |
|  |  | segment logic change as grp |
|  |  | compute val cum as cum_val partition grp |
|  |  | compute if(logic = "t" then 1 else cum_val + 1) as calc_output |
|  |  | derive id, logic, val, calc_output as 'output' |

You can execute it step by step and observe the intermediate results at each stage.

### Compile to SQL

After confirming the logic of the above steps, use the SQLazy compiler to automatically generate native SQL (MySQL syntax in this case).

```
WITH Value_3 AS (
  SELECT
    id,
    logic,
    val,
    grp,
    SUM(val) OVER (
      PARTITION BY grp
      ORDER BY
        id ASC ROWS UNBOUNDED PRECEDING
    ) AS cum_val
  FROM
    (
      SELECT
        id,
        logic,
        val,
        SUM(
          CASE
            WHEN logic <> col__1 THEN 1
            ELSE 0
          END
        ) OVER (
          ORDER BY
            id ASC ROWS UNBOUNDED PRECEDING
        ) + 1 AS grp
      FROM
        (
          SELECT
            id,
            logic,
            val,
            LAG(logic, 1) OVER (
              ORDER BY
                id ASC
            ) AS col__1
          FROM
            table_t1 Value_1
        ) t_2
    ) Value_2
)
SELECT
  id,
  logic,
  val,
  CASE
    WHEN logic = 't' THEN 1
    ELSE cum_val + 1
  END AS output
FROM
  Value_3
ORDER BY
  CASE
    WHEN id IS NULL THEN 1
    ELSE 0
  END,
  id ASC
```

**SQLazy lets you describe the logic in business language instead of writing nested queries in SQL syntax**. In this "conditional running total" example, the core idea is to segment the rows at every t and accumulate val inside each segment, which maps directly to the business rule "reset when logic is t, keep adding otherwise". If you hand-wrote the SQL, you would have to build the segment number from a LAG comparison, reset the running sum at every segment boundary, and keep the window frames straight in every dialect. SQLazy, by contrast, breaks the logic into independently verifiable steps: ordering the rows (`sort` ), marking a new segment on every change of logic (`segment` ), accumulating val inside the segment (`compute ... cum ... partition` ), turning the first row of a segment into 1 (`compute ... if` ), and projecting the final column list (`derive` ). Each step can be run on its own so you can inspect the intermediate result, and the compiler takes care of the LAG and the window frames for you.

**SQLazy Online Experience:** [sqlazy.com](https://sqlazy.com/) (free, no registration required)

**SQLazy Repository:** [github.com/SPLWare/SQLazy](https://github.com/SPLWare/SQLazy)
