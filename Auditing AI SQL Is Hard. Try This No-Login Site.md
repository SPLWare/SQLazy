# Auditing AI-Written SQL Is Hard. Try This No-Registration Website

AI writes code fast, and generation speed is no longer the main bottleneck. Right now, the whole internet is talking about auditing and signing off on code. With SQL, the problem is even more obvious: SQL is declarative, so the order in which you write it and the order in which it is computed do not match. Once nesting gets deep, intermediate results sit inside subqueries and cannot be inspected separately; when something goes wrong, you can only work backward from the result, and a change in one place ripples everywhere. For the person who signs off at the end, AI does not save much work.

**AI has finished the work, but what it hands over is not something you dare ship.**

www.sqlazy.com: no registration, no installation.

Let AI break the task down into a SQLazy script: a series of steps that read almost like plain English, one step per line, each step doing one action. Each step can be run on its own, and its intermediate result is a table you can see. If a step is wrong, fix that step. Once you confirm the steps, the compiler generates SQL for your target database. **Clear steps, deterministic output, easy to audit**.

### Walk Through It with Codex: From a Request to a MySQL Statement

Step 1: Download SKILL from [www.sqlazy.com](http://www.sqlazy.com/) and copy it into your Codex project.

![Picture3png](https://img.scudata.com.cn/file/2026/12/ead8463a72314e499b4ddd7c9078592e_Picture3.png)  
The skills folder is already in place in the project, with SKILL.md at its root.

![Picture4png](https://img.scudata.com.cn/file/2026/12/abba2bd8ec2a40a6ae4a5d70d72a0fad_Picture4.png)  
Step 2: Add SQLazy MCP to Codex. In the Connect to a custom MCP form, set Name to WEB-SQLazy-MCP, Type to Streamable HTTP, and URL to [https://www.sqlazy.com/mcp](https://www.sqlazy.com/mcp).

![Picture5png](https://img.scudata.com.cn/file/2026/12/516067f673e0488a9d05ba9ca3931a74_Picture5.png)  
Take a typical request: table_t1 has three columns, id, logic, and val. Add an output column, calculated in ascending id order; when logic is t, set output to 1; otherwise set it to the previous row’s output plus the current val. Send this prompt to Codex:

![Picture6png](https://img.scudata.com.cn/file/2026/12/230094894f7d47ada9bce660be3bbcb2_Picture6.png)

```
sqlazy-planning
Computing objective
Add a computed column output, calculated in ascending id order: when logic equals t, output is set to 1; otherwise output is accumulated, taking the previous row's output plus val. Note: create in-memory tables and compute directly on them.
Source data
Database table table_t1:
id   logic   val
1    t       1
2    f       2
3    f       3
4    f       4
5    t       0
6    f       1
7    f       2
Expected result
id   logic   val   output
1    t       1     1
2    f       2     3
3    f       3     6
4    f       4     10
5    t       0     1
6    f       1     2
7    f       2     4
```

Codex will automatically generate a SQLazy script and prepare the sample data as well. The script is saved in the project’s nsql directory; enter “view script in a new web page” in Codex, and it will open the SQLazy web page with the script and test data and return the link.  
After checking, the final five-step script that passed sign-off is:

```
table_t1:sort id
segment logic change as grp
compute val cum as cum_val partition grp
compute if(logic = "t" then 1 else cum_val + 1) as calc_output
result=derive id, logic, val, calc_output as 'output'
```

![Picture7png](https://img.scudata.com.cn/file/2026/12/57f084597e574fc6b65b7e0396af974d_Picture7.png)

![Picture8png](https://img.scudata.com.cn/file/2026/12/efa627e9095448049030e40665a722cb_Picture8.png)  
The final five steps from the left pane, enlarged:

![Picture9png](https://img.scudata.com.cn/file/2026/12/3d69f85f6501481b88403f6b23612514_Picture9.png)  
The expanded row_4 at the lower right is the intermediate table after step 4. It shows the grp assigned at each change in logic, the cum_val accumulated within each segment, and each row’s calc_output:

![Picture10png](https://img.scudata.com.cn/file/2026/12/00ef040a72c04042b53e7a12da60c9b3_Picture10.png)  
Click To SQL to compile it into a SQL statement:

```
WITH Value_2 AS (
  SELECT id, logic, val,
    SUM(CASE WHEN logic <> col__1 THEN 1 ELSE 0 END) OVER (
      ORDER BY id ASC ROWS UNBOUNDED PRECEDING
    ) + 1 AS grp
  FROM (
    SELECT Value_1.*,
      LAG(logic, 1) OVER (ORDER BY id ASC) AS col__1
    FROM Value_1
  ) sub__2
),
Value_3 AS (
  SELECT id, logic, val, grp,
    SUM(val) OVER (
      PARTITION BY grp
      ORDER BY id ASC ROWS UNBOUNDED PRECEDING
    ) AS cum_val
  FROM Value_2
)
SELECT id, logic, val,
  CASE WHEN logic = 't' THEN 1 ELSE cum_val + 1 END AS calc_output
FROM Value_3
ORDER BY id ASC
```

A note from the actual run: model capability varies, problems vary in difficulty, and the odds of getting it right on the first try differ as well. If a mistake happens, send the error message back to Codex and let it revise the script.  
For example, on one occasion, a script produced the right result when run in sqlazy.com, but clicking To SQL returned a compile error: it referenced the output column that was still being computed, making the generated SQL invalid. I sent the error message back to Codex, which changed the calculation to a single running total; it then compiled.

### Why This Approach Makes Sign-Off Easier

This example makes the division of work clear: Codex turns the requirement into SQLazy steps and revises them based on feedback; sqlazy.com runs the steps and generates SQL; the person signing off confirms whether each step is right and whether the result meets the requirements.

Step by step, the process becomes visible. Sort the rows, split them into segments wherever logic changes, accumulate val within each segment, handle the reset value on t rows, and shape the output. Each step does one action, can be run on its own, and lets you see its intermediate result. If a step is off, look at that step.

Determinism: the compiler guarantees that the steps you reviewed and the final generated SQL are logically consistent, and that the same version of the steps with the same input always yields the same SQL. The person signing off only needs to judge from the steps whether the business rules are written correctly.

SQLazy is procedural: the order in which you write the steps is the order in which they are computed, one step per line, with no layers of nesting; understanding it becomes easier right away. Every step's intermediate result can be inspected, so errors are located quickly. The challenge of auditing and signing off on complex AI-written SQL is solved.

### Now Run Your Own SQL Problem Through It

AI will keep getting better at writing, but you cannot count on the model getting “smarter” to solve the question of whether what it hands over is ready to ship.

**Only when you can verify it do you dare to use it.**

Open www.sqlazy.com. No registration, no installation. Start with the examples on the page, or run a script right away. To walk through your own requirement, download SQLazy skills, connect to MCP as described above, and let Codex write it in SQLazy. If it checks out, compile it to SQL and use it; if not, fix that step.

**Don't let AI just hand over a convoluted SQL statement. Make it hand over the steps, and a link you can click to debug.**

 