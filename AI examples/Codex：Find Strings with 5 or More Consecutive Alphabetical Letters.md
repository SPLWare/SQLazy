Problem description

The legacy SQL has to be interpreted for its computing requirements and rewritten into a form that is easier to maintain.

### Source data

Database table table_name

| VALUE |
| --- |
| Test |
| Test1 |
| Tesssst |
| TTTTest |
| ABCDTest |
| Testuvwxyz |

### Legacy SQL

```
WITH RECURSIVE
  nums(n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 1 FROM nums WHERE n < 50
  ),
  letters AS (
    SELECT
      t.VALUE COLLATE utf8mb4_bin AS VALUE,
      n.n AS pos,
      LOWER(SUBSTRING(t.VALUE, n.n, 1)) AS ch
    FROM table_name AS t
    JOIN nums AS n
      ON n.n <= CHAR_LENGTH(t.VALUE)
    WHERE LOWER(SUBSTRING(t.VALUE, n.n, 1)) REGEXP '^[a-z]$'
  )
SELECT q.VALUE
FROM (
  SELECT t.VALUE
  FROM (
    SELECT DISTINCT VALUE COLLATE utf8mb4_bin AS VALUE
    FROM table_name
  ) AS t
  WHERE EXISTS (
    SELECT 1
    FROM letters AS a
    WHERE a.VALUE = t.VALUE
      AND EXISTS (
        SELECT 1
        FROM letters AS b
        WHERE b.VALUE = a.VALUE
          AND b.pos > a.pos
          AND b.ch > a.ch
          AND EXISTS (
            SELECT 1
            FROM letters AS c
            WHERE c.VALUE = b.VALUE
              AND c.pos > b.pos
              AND c.ch > b.ch
              AND EXISTS (
                SELECT 1
                FROM letters AS d
                WHERE d.VALUE = c.VALUE
                  AND d.pos > c.pos
                  AND d.ch > c.ch
                  AND EXISTS (
                    SELECT 1
                    FROM letters AS e
                    WHERE e.VALUE = d.VALUE
                      AND e.pos > d.pos
                      AND e.ch > d.ch
                  )
              )
          )
      )
  )
) AS q
ORDER BY q.VALUE;
```

### Expected result

| VALUE |
| --- |
| ABCDTest |
| Testuvwxyz |

## Rewrite the SQL with Codex

### Agent prompt

Install SQLazy’s SKILL (download from https://www.sqlazy.com) in Codex, then enter command:

```
SQL-reverse
WITH RECURSIVE
  nums(n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 1 FROM nums WHERE n < 50
  ),
  letters AS (
    SELECT
      t.VALUE COLLATE utf8mb4_bin AS VALUE,
      n.n AS pos,
      LOWER(SUBSTRING(t.VALUE, n.n, 1)) AS ch
    FROM table_name AS t
    JOIN nums AS n
      ON n.n <= CHAR_LENGTH(t.VALUE)
    WHERE LOWER(SUBSTRING(t.VALUE, n.n, 1)) REGEXP '^[a-z]$'
  )
SELECT q.VALUE
FROM (
  SELECT t.VALUE
  FROM (
    SELECT DISTINCT VALUE COLLATE utf8mb4_bin AS VALUE
    FROM table_name
  ) AS t
  WHERE EXISTS (
    SELECT 1
    FROM letters AS a
    WHERE a.VALUE = t.VALUE
      AND EXISTS (
        SELECT 1
        FROM letters AS b
        WHERE b.VALUE = a.VALUE
          AND b.pos > a.pos
          AND b.ch > a.ch
          AND EXISTS (
            SELECT 1
            FROM letters AS c
            WHERE c.VALUE = b.VALUE
              AND c.pos > b.pos
              AND c.ch > b.ch
              AND EXISTS (
                SELECT 1
                FROM letters AS d
                WHERE d.VALUE = c.VALUE
                  AND d.pos > c.pos
                  AND d.ch > c.ch
                  AND EXISTS (
                    SELECT 1
                    FROM letters AS e
                    WHERE e.VALUE = d.VALUE
                      AND e.pos > d.pos
                      AND e.ch > d.ch
                  )
              )
          )
      )
  )
) AS q
ORDER BY q.VALUE;

Source data
Database table table_name
VALUE
Test
Test1
Tesssst
TTTTest
ABCDTest
Testuvwxyz
```

![Picture15png](https://img.scudata.com.cn/file/2026/12/d884225cdf9345c8be373592b2d57ba5_Picture15.png)

### Generated SQLazy script

Codex returns the task description for the SQL.

```
[Goal]
Return each distinct source value whose first 50 characters contain at least five lowercase letters that occur at increasing positions and have strictly increasing letter values.
[Source data]
Table table_name, column VALUE:
Test
Test1
Tesssst
TTTTest
ABCDTest
Testuvwxyz
[Computing requirements]
1. Consider only the first 50 characters of each value.
2. Convert characters to lowercase and ignore non-letter characters.
3. Find five retained letters whose positions increase and whose letter values also strictly increase. The letters do not need to be consecutive. For example, a,b,c,d,t qualifies because each value is greater than its predecessor.
4. Return distinct original values using case-sensitive equality.
5. Sort the output by VALUE.
[Expected result]
VALUE
ABCDTest
Testuvwxyz
```

Along with it, you also get the location of the SQLazy script, which sits in the project's nsql subdirectory. To run the script in the SQLazy playground, you can enter "View script in a web page link" in Codex.

Then click [the hyperlink](https://www.sqlazy.com/?2Zx) in the returned result:

![Picture16png](https://img.scudata.com.cn/file/2026/12/714b618cd3834ded8bfa82b18685a164_Picture16.png)

```
table_name:compute # as row_id, if((VALUE isnull) then 0 else len(VALUE)) as char_count
filter char_count >= 5
compute if(char_count > 50 then 50 else char_count) as scan_len
recurse down start true take VALUE, row_id, scan_len, 1 xitem pos@+1 as pos key row_id condition pos@ < scan_len and row_id = row_id@
sort row_id, pos
compute mid(VALUE, pos, 1) as ch, asc(lower(ch)) as letter_code
filter (ch isalpha)
segment letter_code not_up partition row_id as segment_id
summarize count letter_code as run_len, first VALUE as VALUE group row_id, segment_id
filter run_len >= 5
derive VALUE distinct
sort VALUE
```

You can run it step by step and inspect the intermediate result of each step.

### Compile to SQL

After confirming the logic of the steps above, use the SQLazy compiler to generate the native SQL automatically (MySQL syntax in this case).

```
WITH RECURSIVE Value_3 AS (
  SELECT
    VALUE,
    row_id,
    char_count,
    CASE
      WHEN char_count > 50 THEN 50
      ELSE char_count
    END AS scan_len
  FROM
    (
      SELECT
        VALUE,
        ROW_NUMBER() OVER (
          ORDER BY
            NULL
        ) AS row_id,
        CASE
          WHEN VALUE IS NULL THEN 0
          ELSE CHAR_LENGTH(VALUE)
        END AS char_count
      FROM
        table_name
      WHERE
        CASE
          WHEN VALUE IS NULL THEN 0
          ELSE CHAR_LENGTH(VALUE)
        END >= 5
    ) Value_2
),
RECURSE_TAB_3 AS (
  SELECT
    VALUE,
    row_id,
    scan_len,
    1 AS pos
  FROM
    Value_3
  UNION ALL
  SELECT
    Value_3.VALUE AS VALUE,
    Value_3.row_id AS row_id,
    Value_3.scan_len AS scan_len,
    RECURSE_TAB_3.pos + 1 AS pos
  FROM
    Value_3
    JOIN RECURSE_TAB_3 ON RECURSE_TAB_3.pos < Value_3.scan_len
    AND Value_3.row_id = RECURSE_TAB_3.row_id
),
t_5 AS (
  SELECT
    VALUE,
    row_id,
    scan_len,
    pos,
    SUBSTR(VALUE, pos, 1) AS ch
  FROM
    RECURSE_TAB_3
),
Value_7 AS (
  SELECT
    VALUE,
    row_id,
    scan_len,
    pos,
    ch,
    ASCII(lower(ch)) AS letter_code
  FROM
    t_5
  WHERE
    ch REGEXP '^[a-zA-Z]+$'
),
t_9 AS (
  SELECT
    VALUE,
    row_id,
    scan_len,
    pos,
    ch,
    letter_code,
    LAG(letter_code, 1) OVER (
      PARTITION BY row_id
      ORDER BY
        row_id ASC,
        pos ASC
    ) AS col__8
  FROM
    Value_7
),
Value_8 AS (
  SELECT
    VALUE,
    row_id,
    scan_len,
    pos,
    ch,
    letter_code,
    SUM(
      CASE
        WHEN letter_code <= col__8 THEN 1
        ELSE 0
      END
    ) OVER (
      PARTITION BY row_id
      ORDER BY
        row_id ASC,
        pos ASC ROWS UNBOUNDED PRECEDING
    ) + 1 AS segment_id
  FROM
    t_9
),
t_12 AS (
  SELECT
    VALUE,
    row_id,
    scan_len,
    pos,
    ch,
    letter_code,
    segment_id,
    FIRST_VALUE(VALUE) OVER (
      PARTITION BY row_id,
      segment_id
      ORDER BY
        row_id ASC,
        pos ASC
    ) AS col__11
  FROM
    Value_8
),
Value_10 AS (
  SELECT
    row_id,
    segment_id,
    COUNT(letter_code) AS run_len,
    MAX(col__11) AS VALUE
  FROM
    t_12
  GROUP BY
    row_id,
    segment_id
  HAVING
    COUNT(letter_code) >= 5
)
SELECT
  DISTINCT VALUE
FROM
  Value_10
ORDER BY
  VALUE ASC
```

**SQLazy lets you describe the logic in business language instead of writing nested queries in SQL syntax.** This seven-level nested legacy SQL comes down to twelve short steps: number the rows and measure each VALUE (capped at 50 characters), expand every string into one row per position with a recursive step, take the lowercase letter and its ASCII code at each position, drop non-letter characters, start a new segment whenever that code fails to rise, count each segment, keep runs of at least five, then deduplicate and sort VALUE. Written by hand, the query makes the reader track q, t and five nested EXISTS levels, matching a through e on pos and ch and remembering which level merely picks the starting letter and which one finally reaches length 5; changing the threshold to 6 means adding another EXISTS layer and adjusting the conditions, and none of the seven nested levels states the rule “five letters”. SQLazy breaks the same task into twelve single-purpose statements, each runnable on its own to inspect the intermediate result, with the threshold written in two filters, char_count >= 5 and run_len >= 5; case handling, non-letter removal, the 50-character cap, deduplication and sorting each have their own step, so what you edit is business logic, not aliases buried in nested queries.
