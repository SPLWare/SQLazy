## Problem description

### Computing objective

*Find the strings that contain at least 5 consecutive letters in alphabetical order (they do not have to be adjacent in the original string); in other words, the strings whose longest ascending alphabetical run is 5 characters or longer. Non-letter characters are excluded.*

### Source data

*Database table table_name：*

| VALUE |
| --- |
| Test |
| Test1 |
| Tesssst |
| TTTTest |
| ABCDTest |
| Testuvwxyz |

### Expected result

| VALUE |
| --- |
| ABCDTest |
| Testuvwxyz |

### Explanation

*Test becomes t, e, s, t once case is ignored; the longest ascending run is 3 characters long, so it does not qualify.*

*In Test1 the character 1 is not a letter and is removed first, which leaves Test; the longest ascending run is still 3, so it does not qualify.*

*Tesssst has the letters t, e, s, s, s, s, t; the longest ascending run is 3 characters long, so it does not qualify.*

*TTTTest has the letters t, t, t, t, e, s, t; the longest ascending run is 3 characters long, so it does not qualify.*

*ABCDTest ascends from a through b, c, d to t, 5 characters long, so it qualifies.*

*Testuvwxyz ascends from t through u, v, w, x, y to z, 7 characters long, so it qualifies.*

## Write SQL with Codex

### Agent prompt

*Install SQLazy’s SKILL（downland from https://www.sqlazy.com )in Codex, then enter command:*

```
 sqlazy-planning 
 Computing objective 
 Find the strings that contain at least 5 consecutive letters in alphabetical order (they do not have to be adjacent in the original string); in other words, the strings whose longest ascending alphabetical run is 5 characters or longer. Note: exclude non-letter characters. Note: create in-memory tables with the source data and write script on them. 
 
 Source data 
 Database table table_name (a single string column VALUE, maximum length 50): 
 VALUE 
 Test 
 Test1 
 Tesssst 
 TTTTest 
 ABCDTest 
 Testuvwxyz 
 
 Expected result 
 VALUE 
 ABCDTest 
 Testuvwxyz
```

### Generate SQLazy code

*Codex will return a SQLazy script located in the project's`nsql` subdirectory. You can load the test data and open the script in the SQLazy playground; first enter the command "View script in a web page" in Codex.*

![Picture9png](https://img.scudata.com.cn/file/2026/12/37ff06ee06cc43cb81dd8069de27f6c1_Picture9.png)

Then click [the hyperlink](https://www.sqlazy.com/?3yM) in the returned result：

![Picture11png](https://img.scudata.com.cn/file/2026/12/7e2264917f22484eb9818aad54de38b0_Picture11.png)
*You can execute it step by step and observe the intermediate results at each stage.*

| Name | Anchor | Statement |
| --- | --- | --- |
|  | table_name | table_name:compute # as row_id, len(VALUE) as value_len |
|  |  | recurse down start true take row_id, VALUE, value_len, 1 xitem pos@+1 as pos, mid(lower(VALUE), 1, 1) xitem mid(lower(VALUE), pos@+1, 1) as ch key row_id condition pos@  pos@ and asc(ch) = asc(ch@)+1 |
|  |  | filter path_length >= 4 |
|  |  | derive VALUE distinct |

### Compile to SQL

*After confirming the logic of the above steps, use the SQLazy compiler to automatically generate native SQL (MySQL syntax in this case).*

```
WITH RECURSIVE Value_1 AS (
  SELECT
    VALUE,
    ROW_NUMBER() OVER (
      ORDER BY
        NULL
    ) AS row_id,
    CHAR_LENGTH(VALUE) AS value_len
  FROM
    table_name
),
RECURSE_TAB_3 AS (
  SELECT
    row_id,
    VALUE,
    value_len,
    1 AS pos,
    SUBSTR(lower(VALUE), 1, 1) AS ch
  FROM
    Value_1
  UNION ALL
  SELECT
    TAB__2.row_id AS row_id,
    TAB__2.VALUE AS VALUE,
    TAB__2.value_len AS value_len,
    RECURSE_TAB_3.pos + 1 AS pos,
    SUBSTR(lower(TAB__2.VALUE), RECURSE_TAB_3.pos + 1, 1) AS ch
  FROM
    Value_1 TAB__2
    JOIN RECURSE_TAB_3 ON RECURSE_TAB_3.pos < TAB__2.value_len
    AND TAB__2.row_id = RECURSE_TAB_3.row_id
),
Value_2 AS (
  SELECT
    row_id,
    VALUE,
    value_len,
    pos,
    ch
  FROM
    RECURSE_TAB_3
),
Value_4 AS (
  SELECT
    row_id,
    VALUE,
    value_len,
    pos,
    ch,
    ROW_NUMBER() OVER (
      ORDER BY
        NULL
    ) AS char_id
  FROM
    Value_2
  WHERE
    ch REGEXP '^[a-zA-Z]+$'
),
RECURSE_TAB_5 AS (
  SELECT
    row_id,
    VALUE,
    char_id,
    pos,
    ch,
    1 AS path_length
  FROM
    Value_4
  UNION ALL
  SELECT
    TAB__4.row_id AS row_id,
    TAB__4.VALUE AS VALUE,
    TAB__4.char_id AS char_id,
    TAB__4.pos AS pos,
    TAB__4.ch AS ch,
    RECURSE_TAB_5.path_length + 1 AS path_length
  FROM
    Value_4 TAB__4
    JOIN RECURSE_TAB_5 ON TAB__4.row_id = RECURSE_TAB_5.row_id
    AND TAB__4.pos > pos@
    AND ASCII(TAB__4.ch) = ASCII(RECURSE_TAB_5.ch) + 1
),
Value_5 AS (
  SELECT
    row_id,
    VALUE,
    char_id,
    pos,
    ch,
    path_length
  FROM
    RECURSE_TAB_5
)
SELECT
  DISTINCT VALUE
FROM
  Value_5
WHERE
  path_length >= 4
```

**SQLazy lets you describe the logic in business language instead of writing nested queries in SQL syntax.** In this "find runs of ascending letters" example the whole idea is two recursive walks: the first turns each string into one row per character, the second walks forward from every letter while the next character is exactly one higher, so the longest path is the answer. Hand-written SQL needs a WITH RECURSIVE clause, a correlated join for every step of the walk, a guard against running off the end of the string, and a second recursive pass, and it has to be rewritten for every database. SQLazy splits it into eight steps that can each be run on its own, and leaves recursion, ordering and dialect differences to the compiler.

**SQLazy Online Experience:** [sqlazy.com](https://sqlazy.com/) (free, no registration required)

**SQLazy Repository:** [github.com/SPLWare/SQLazy](https://github.com/SPLWare/SQLazy)
