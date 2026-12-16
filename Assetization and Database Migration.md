# Legacy SQL & Stored Procedures: Assetization and Database Migration

*Data Assetization | Database Migration | Technical Approach*

Turn legacy logic that is hard to read, change and move into organizational assets that are understandable, transferable and maintainable

**SQLazy** · **SPL host** · **AI agent** · **Deterministic compilation**

## Contents

*Click an item to jump*

[✓ One-page conclusion: assetization = understandable + transferable + maintainable](#one-page-conclusion)

[01 Legacy SQL: debt that is hard to read, change and move](#01-the-problem)

[02 What assetization means: understandable + transferable + maintainable](#02-content-and-meaning)

[03 Where the effort is: SQL and stored procedure migration - complex SQL is the hard part](#03-where-the-effort-is)

[04 Two conventional approaches: direct AI translation and document intermediary, neither escapes comprehension debt](#04-two-conventional-approaches)

[05 The core idea: confine AI nondeterminism to the narrow gate of reverse translation](#05-the-core-idea)

[06 Plain language + steps: one spec, readable for people and friendly to AI](#06-the-sqlazy-style)

[07 Debuggability: run any step on its own and inspect intermediate results](#07-sqlazy-capabilities)

[08 SQL dialect adaptation: audit the logic once](#08-sql-migration)

[09 Legacy SQL example and closed loop: compare and sign off first, then compile](#09-legacy-sql-example-and-closed-loop)

[10 Both conventional approaches only relocate comprehension debt: verify on every change](#10-approach-comparison)

[11 Stored procedure migration (part 1): give up two capabilities, rewrite only the computation](#11-stored-procedure-migration-part-1)

[12 Stored procedure migration (part 2): the SPL host recovers both capabilities and enables hot swap](#12-stored-procedure-migration-part-2)

[END Conclusion: toolchain, rollout path and next steps](#conclusion)


## One-page conclusion

**Assetization is not about moving code, it is about keeping the understanding**

A company's most valuable data logic is usually locked inside SQL and stored procedures maintained for a decade or more: deep nesting, missing comments, original authors long gone. A legacy-to-modern database migration pushes this problem past its breaking point - because the real work was never moving data, but understanding, rewriting and verifying that logic.

> **Assetization = Understandable + Transferable + Maintainable**
> First turn legacy SQL into a spec people can read, machines can execute deterministically and results can verify item by item - then talk about migration

| Understandable | Transferable | Maintainable |
| --- | --- | --- |
| Reverse-translate the black box into white-box steps: one line per step, intermediate results visible | Plain-text specs in Git are diffable and handover-ready; definitions no longer depend on one person | Change a definition by changing just its step; migrating and recompiling for a new database are maintenance too |

*Three guarantees: auditable | deterministic | verifiable. Migration is just one kind of maintenance; only what people understand can be handed over.*

## 01 | The problem

**Legacy SQL and stored procedures are maintenance debt: hard to read, hard to change, hard to move**

| Problem | Detail |
| --- | --- |
| 📖 **Hard to read** | Old code, deep nesting, missing comments; once the author leaves, understanding is guesswork. The business logic is in there, and so is the risk. |
| 🔧 **Hard to change** | No intermediate state is visible, so one edit means rethinking several layers and risks breaking everything. |
| 🚚 **Hard to move** | Tied to the source database's syntax and procedural features, so switching databases often means a rewrite from scratch. |

> These three are really three faces of one problem:Logic exists only in code and in people's heads, and has never been captured as a manageable asset.

## 02 | Content and meaning

**What assetization means: understandable + transferable + maintainable**

### Definition | understandable, transferable, maintainable - turn business definitions into lasting assets

![Tacit knowledge to organizational capability flow](https://img.scudata.com.cn/file/2026/12/c06aa6a7531f4777b2af7dfe2bb0e046_image.png)

Definitions are scattered across email, documents and developers' heads, so knowledge leaves with the person. Turned into a stepwise spec, one line per business action, the logic is readable by people and executable by the compiler. Plain text in Git means diffable, unit-testable and every change traceable. Finally the same logic can be audited, handed over and migrated without depending on any individual. Migration is just one kind of maintenance - only what people understand can be passed on.

### Why it matters | knowledge survives staff changes, definitions stay consistent, changes are traceable

| Before assetization | After assetization |
| --- | --- |
| - Knowledge walks out with the author; handover is word of mouth- The same metric is computed differently everywhere; mismatches surface only after errors- Audits can only reverse-engineer a black box, leaving no review evidence | - Step scripts are documentation, so business staff can join reviews- Definitions are consolidated; changes map to a specific step- Every change has a diff and a result comparison, so audits have evidence |

## 03 | Where the effort is

**Where the effort is: SQL and stored procedure migration - complex SQL, capability gaps and performance are the real hurdles**

Where the Migration Effort Goes

![Where the Migration Effort Goes](https://img.scudata.com.cn/file/2026/12/9e99a9f487d0416892dc1c7e8800c7be_image.png)

Data movement is only about 20% of the effort; 80% is SQL and stored procedure migration. Complex SQL is the hard part: routine CRUD is mostly handled by compatibility plugins, while less common databases often have none and every statement needs manual rework. (Ratio per public migration practice.)

### Six real hurdles

| # | Hurdle | Detail |
| --- | --- | --- |
| 01 | Complex SQL is the hard part | Logical equivalence of deeply nested, long SQL is hard to prove; routine CRUD is usually handled by compatibility plugins. |
| 02 | Niche databases have no plugin fallback | Mainstream databases have compatibility plugins for simple tasks; niche databases often have none, so every statement needs manual rework. |
| 03 | SQL dialects | Pagination, string/date functions, hierarchical queries and vendor-specific syntax all differ. |
| 04 | Procedural logic | Cursors, exceptions, transactions, dynamic SQL, branches and loops rarely map cleanly across heterogeneous databases. |
| 05 | Capability gaps | Features present in the source but missing from the target are common; a simple port will not do - the algorithm must be redesigned. |
| 06 | Performance cliffs | Optimizers behave differently; a migrated query can slow sharply and needs rewriting, not just syntax translation. |

Data movement is only about 20% of the effort; 80% is SQL and stored procedure migration. The hard part is complex SQL, capability gaps and performance - not syntax details like charsets and types. Dual-run validation is a method, not a difficulty.

## 04 | Two conventional approaches

**Two conventional approaches: direct AI translation and document intermediary, neither escapes comprehension debt**

### Approach 1 | Simple cases: direct AI translation, then dual-run against the source database

**Legacy SQL / procedures -> direct AI translation -> run on target DB -> dual-run vs. source -> retranslate on a mismatch**

Repeat for dozens of rounds until it 'runs'

Hidden assumption: with source results as the oracle, AI will always converge on correct code

**Gap 1 | comprehension debt merely moves**

The migrated target code still has to change. With no understandable intermediate state, the debt has only been carried from the source to the target, not eliminated. AI cannot yet be trusted with all subsequent maintenance.

**Gap 2 | passing a comparison is not logical equivalence**

Source results only prove agreement on that sample. Dozens of rounds can still be wrong, and a person has to look in the end; the boundaries samples do not cover are exactly where incidents cluster.

**Gap 3 | large capability gaps need a new algorithm from a person**

Many modern databases, especially MPP platforms, do not support stored procedures at all, or their procedural capabilities are too far from the source. Syntax transcription cannot solve this; a person has to redesign the algorithm - a step direct AI translation usually cannot handle.

> So the point is not 'make it run', but first capturing understanding as a readable, auditable, verifiable asset, then migrating

### Approach 2 | Document as intermediary: AI explains into a document, then generates target code after review

**Legacy SQL / procedures -> AI explains into a doc -> document reviewed and refined -> AI generates target code**

The extra document layer can be edited by hand; definitions are readable and changeable - effectively a rewrite.

A more elaborate variant is also common: let the AI explain the business logic into a document, have a person confirm and revise it, then ask the AI to generate target code from the document. It is steadier than pure translation, but the gaps merely move elsewhere.

**01 | Comprehension debt is still merely relocated**

The document is readable, but the business logic has not actually been recovered; the debt simply moved from code to document.

**02 | Document and code drift apart**

They are two separate artifacts, so every change must be reconciled on both sides; neither alone is authoritative.

**03 | Every change needs a two-sided review**

Edit the document -> regenerate code -> compare both sides; verification cost accumulates with every change and maintenance stays heavy.

> The document is readable, but the debt is unpaid: every definition change needs a two-sided review

## 05 | The core idea

**Confine AI nondeterminism to one narrow gate: reverse translation**

![Core idea: confine AI nondeterminism to one gate](https://img.scudata.com.cn/file/2026/12/1c52489450cb4b55b4a0c01a158269b8_image.png)


> Key design:**AI nondeterminism is confined to one narrow gate - reverse translation. The generation layer leaves the model no room; everything after it is deterministic compilation**.People review readable steps, not black-box code.

## 06 | The SQLazy style

**Plain language + steps: one spec, readable for people and friendly to AI**

Take the classic longest run of rising prices. Traditional nested SQL has four levels and must be read inside out:

```sql
-- Nested SQL | 4 levels | read inside out
SELECT MAX(ContinuousDays) FROM (
  SELECT COUNT(*) ContinuousDays FROM (
    SELECT SUM(UpDownTag) OVER (ORDER BY DT) NoRisingDays FROM (
      SELECT DT, CASE WHEN CL > LAG(CL) OVER (ORDER BY DT)
        THEN 0 ELSE 1 END UpDownTag
      FROM Stock WHERE CODE = 100046
    )
  )
)
```

The same logic is five steps in SQLazy, read top to bottom:

```sql
Stock: filter CODE = 100046
sort DT asc
segment CL down as RSeg
summarize count DT as CRDays; group RSeg
summarize max CRDays as MaxCRDays
```

### Steps | evaluation order is reading order

One line per step, each output feeding the next. People follow the business order, AI generates step by step, and a definition change touches only its own step.

### Plain language | verb plus parameters

The verbs are a small fixed set - filter / sort / segment / summarize / join / rank. People never parse a syntax tree; AI output is constrained, with no invented fields and no hallucinations.

*Workflows suit human readers and are a comfortable target for AI generation; SQL is for the database to execute.*

## 07 | SQLazy capabilities

**Debuggability: run any step on its own and inspect intermediate results**

It is like giving SQL a step debugger - errors are pinned to a specific step instead of guessed inside a monolithic query. Here is a real debugger view:

![SQLazy debugger: plain-language steps with intermediate results](https://img.scudata.com.cn/file/2026/12/6388a00235b14176ad4182e13f8afe99_99d71cc9e244bc8e24fc11354bb36555_weWc5x06Fb8rQAAAABJRU5ErkJggg.png)

*SQLazy debugger: plain-language step script on the left, per-step intermediate results on the right; set breakpoints and click a step to inspect it*

| Step-by-step visibility | Errors surface earlier | Native SQL cannot do this |
| --- | --- | --- |
| Click a step to run and preview it in isolation; open the failing step to see exactly where it broke. | From after execution to before it - confirm logic at the step level, then generate code. | Nested SQL hides intermediate tables, forcing manual trial and error level by level. |

## 08 | SQL migration

**SQL dialect adaptation: audit the logic once; the compiler emits the target dialect**

Oracle / SQL Server / PostgreSQL / MySQL / Snowflake / ClickHouse and other dialects are produced deterministically from a rule library - never by hand. One piece of logic compiles to many target databases; the common ones are:

**ClickHouse** · **SQL Server** · **Snowflake** · **BigQuery** · MySQL · Oracle · PostgreSQL

*… and others; representative targets only*

| ClickHouse | MySQL |
| --- | --- |
| ![Compile to SQL dialog for ClickHouse](https://img.scudata.com.cn/file/2026/12/b14c231916f14255951ddbc32a40af38_b91fa75341e2b972a7013e74c452499e_8H1k3EQvYG188AAAAASUVORK5CYII.png) addSeconds(col__2, 3600) | ![Compile to SQL dialog for MySQL](https://img.scudata.com.cn/file/2026/12/43889a0acbcd453b9204e4371f18a57d_762f9e1cb215c1375b2f4f144a92b9ec_Ge1MUBlNdZ8AAAAASUVORK5CYII.png) col__2 + INTERVAL 3600 SECOND |

> Dialect differences are resolved once at the SQL layer; stored procedure migration then focuses only on portability of flow and computation.**Audit the logic once; the compiler deterministically recompiles for a new database**.

## 09 | Legacy SQL example and closed loop

**Reverse-translate the black box into white-box steps: logic is documentation, compare and sign off before compiling**

Hundreds of lines of deeply nested, uncommented reporting SQL whose author has left (market share of part types by country). Before and after reverse translation:

```sql
-- Before | black box
select ...,
    sum(case when ... then ... else 0 end) / sum(...) as ...
from (select ... from OrderDetail
    join Orders on ... join Customer on ... join Country on ...
    where ... and ... and ...) t
group by ... order by ...

```

```sql
-- After | white box
OrderDetail: filter area = "AMERICA" and OrderDate in [2022, 2026]
add Year = year(OrderDate), Amount = ..., BrazilAmount = if(...)
summarize sum BrazilAmount sum Amount as TotalAmount group Year
add BrazilAmount / TotalAmount as MarketShare
sort Year
```

Results of the original SQL and the script are compared automatically line by line; replacement happens only when the logic matches. The reverse-translated plain text goes into Git: diffable, unit-testable, easy to hand over.

1. **AI reverse-translates logic** | Owns efficiency: break black-box SQL into readable steps; never make business judgments for people
2. **Human review of steps** | Owns business judgment: definitions and fields are checkable at a glance in the step list
3. **Script comparison sign-off** | Owns logical consistency: SQLazy emulates database execution and compares the script with source code item by item; a match means sign-off
4. **Deterministic compilation** | Owns determinism: only signed-off steps are compiled, with dialect generated for the target database

> Closed loop:**Compare against the source and sign off at the script layer before compiling**. AI efficiency, compiler determinism and human judgment each stay in their own lane.

## 10 | Approach comparison

**Both conventional approaches only relocate comprehension debt:Verify on every change; AI + SQLazy verifies only once**

With the technical part covered, back to the original question: why can neither conventional approach escape comprehension debt?**The answer lies not in the first migration but in every maintenance cycle afterwards**.

> **Both conventional approaches only relocate comprehension debt**.Whether you translate directly with AI or explain into a document first, nobody truly owns the business logic; as long as definitions will change, regulations will shift and performance will need tuning, understanding remains unavoidable.

### Conventional approaches (pure AI translation / document intermediary) | comprehension debt remains

Legacy code→Direct AI translation / explanation doc→Target DB code

(1) **First-pass verification is unavoidable**:A person must read the original code plus the document / new code and confirm section by section that they match; pure AI translation is no different - someone has to inspect the target code.
(2) **Every maintenance change repeats it**:Edit the document -> regenerate code -> review both sides again; another chunk of work every time.

**Comprehension debt is merely relocated, so every change needs another check and verification cost accumulates.**

### AI + SQLazy | the script is documentation and code at once

Legacy code→**SQLazy script**→Target DB code

(1) **First-pass verification is still unavoidable**:Whether the original code and the SQLazy script match still needs a human check (item-by-item result comparison can help); that step should not be skipped.
(2) **Later maintenance needs no cross-checking**:The script is simultaneously readable documentation and a compilable spec; changing a definition means editing one step, and the compiler deterministically produces new code from that same script, so document and code stay consistent by nature.

**Human verification happens only on the first reverse translation: comprehension debt is paid off once, and later maintenance needs no two-sided checking.**

### Conclusion: does comprehension debt accumulate, or get paid off once?

Both conventional approaches only relocate comprehension debt: verify on every change, with verification cost accumulating. AI + SQLazy makes **document and code into one artifact**, and human verification happens only on the first reverse translation,**so verification happens only once**. The difference is not the initial migration but every maintenance cycle afterwards.

## 11 | Stored procedure migration (part 1)

**Give up two capabilities, rewrite only the computation**

### Why this trade-off is safe: too hard, low payoff, and SPL + SQLazy provides a fallback

Before we start, one trade-off:**give up portability and debuggability for now** - both are hard and neither pays off much, since stored procedures no longer fit modern application architectures. SPL + SQLazy later recovers both capabilities.

**Give up 1 | portability - too hard**

Database syntax and capabilities differ too much: sequences, pagination, hierarchical queries and cursor syntax all vary, with no universal mapping. Forcing a port is costly and risky.

**Give up 2 | debuggability - too hard**

Procedures are not just linear flows: writes, consistency, branches and loops make the script too complex, and database differences are hard to emulate.

Nor is it necessary: stored procedures do not fit modern application architectures, and there is still a fallback - **SPL + SQLazy** - which recovers both capabilities. This trade-off is deliberate, not a dead end.

### Legacy procedure assetization: a three-part trade-off

(1) **Host stored procedure** - keep flow, variables, writes, branches and loops; LOOP stays untouched in the host, because readable flow code needs no rewriting.

(2) **Embedded SQLazy fragment** - handles only SELECT and WHERE clauses, turning the hardest computation into linear steps; no control flow, no simulated runtime debugging.

(3) **Compile back to a target procedure** - like precompilation, it produces a native target procedure that runs and debugs directly, with each section verified against test data.

The trade-off: having given up portability and debuggability, only the hardest SELECT computation and WHERE conditions move into SQLazy; the remaining flow is already readable, so little is sacrificed.

### Code example: a SQLazy fragment embedded in a procedure - flow untouched, only computation rewritten

```sql
-- Embedded version (SQLazy fragment between \ and \\)
INSERT INTO tmp_F01\
(ID_CODE,ID_TYPE,TRANS_NO,TRANS_DATE,RISK_LEVEL,INVALID_DATE)
\ods_t4:filter RISK_LEVEL <> ""
R1=rank TRANS_DATE desc, upd_time desc position top 1 partition ID_CODE, ID_TYPE \
ods_t4_h:filter RISK_LEVEL <> ""
R2=rank TRANS_DATE desc, upd_time desc position top 1 partition ID_CODE, ID_TYPE \
R1:set union R2 \
derive ID_CODE, ID_TYPE, TRANS_NO, TRANS_DATE, RISK_LEVEL, INVALID_DATE \\;

COMMIT;
```

```sql
-- Compiled (native procedure on the target database)
INSERT INTO tmp_F01
(ID_CODE,ID_TYPE,TRANS_NO,TRANS_DATE,RISK_LEVEL,INVALID_DATE)
WITH t1 AS (
  SELECT *, ROW_NUMBER() OVER (
    PARTITION BY ID_CODE, ID_TYPE
    ORDER BY TRANS_DATE DESC, upd_time DESC
  ) rn
  FROM ods_t4
  WHERE RISK_LEVEL <> ''
),
t2 AS (
  SELECT *, ROW_NUMBER() OVER (...) rn
  FROM ods_t4_h
  …
)
SELECT ... FROM t1 WHERE rn = 1
UNION
SELECT ... FROM t2 WHERE rn = 1;

COMMIT;
```

Flow, variables and writes stay in the host; only the SELECT computation becomes readable steps, and the compiled result runs directly on the target database.

## 12 | Stored procedure migration (part 2)

**An SPL host owns the flow: both capabilities recovered, with hot swap**

### Migration paths diverge: are the target database's procedural capabilities sufficient?

**Path A | stored procedures supported**

Compile back to a native procedure: the outer skeleton is migrated to target code, while the hardest computation is already a SQLazy asset and needs no second round of understanding; a person can see at a glance whether the result is right.

**Path B | no procedures, or too large a gap**

SPL + SQLazy restructuring: many modern databases, especially MPP platforms, fall into this group. Dialects were already handled at the SQL layer; what remains is portability of flow and write operations.

### The SPL host: recovers portability and debuggability, and enables hot swap

Many modern databases, especially MPP and warehouse platforms, do not support stored procedures at all - or differ so much from the legacy source that the original procedure cannot be reproduced faithfully. Letting an independent host own the flow means computation fragments no longer have to bind to one vendor's procedural syntax. SPL is database-independent and step-debuggable: the portability and debuggability given up earlier are recovered here. Three nested layers:

![Three nested layers: SPL host, $SQL writes, SQLazy fragment](https://img.scudata.com.cn/file/2026/12/fc912979c09845b8b1e9c6dbb184ae5f_image.png)

```sql
-- SPL host -> $SQL writes -> SQLazy computation fragment
17  if v_num == 1
18    >log_message = concat("partition ", partition_name, " already exists")
...
47    $insert into tmp_risk (ID_CODE, ID_TYPE, trans_date)\
          risk_log:filter RISK_LEVEL <> "" \
          rank TRANS_DATE desc, upd_time desc position top 1 partition ID_CODE, ID_TYPE \
          derive ID_CODE, ID_TYPE, TRANS_NO, TRANS_DATE \\
48    $commit
49    $insert into tmp_risk2 (ID_CODE, ID_TYPE, TRANS_NO)\
          risk_log_h:filter RISK_LEVEL <> "" \
          rank TRANS_DATE desc, upd_time desc position top 1 partition ID_CODE, ID_TYPE \
          derive ID_CODE, ID_TYPE, TRANS_NO, TRANS_DATE \\
50    $commit
......
68 else
69    >EndTime = now()
70    >RunTime = interval@s(StartTime, EndTime)
```

One more easily missed point: SPL is interpreted in pure Java, so script edits take effect immediately, **hot swap is supported**, and the Java ecosystem is directly reusable, with no downtime to redeploy procedures. Cross-database computing comes along too, but is uncommon and a secondary benefit.

> **Capability gaps and performance fallback**:In 80-90% of cases the logic is compiled as usual to native target SQL and performance is sufficient. In the other 10-20%, where target capabilities fall short or performance drops sharply after migration, it is rewritten in SPL; heavy computations, cursors and ordered operations can gain an order of magnitude (10x).

## Conclusion

**Toolchain, rollout path and next steps**

### Toolchain: mainstream coding agents handle both kinds of translation

We validated this with mainstream coding agents such as Claude Code, GitHub Copilot and Cursor; all work fine. The only requirements are tool calling and script I/O - no product lock-in, and an in-house assistant works just as well.

| Translate SQL -> SQLazy | Translate procedures -> SPL + SQLazy |
| --- | --- |
| Reverse-translating legacy SQL into canonical steps is handled reliably by mainstream products. | Flow goes to SPL, computation is reverse-translated into fragments; an in-house assistant works just as well. |

### Rollout path: five stages, replacing the outer layers step by step

01 Assess inventory → 02 Pilot validation → 03 Batch conversion → 04 Dual-run cutover → 05 Ongoing governance

The point is not a one-off rewrite: first turn the hardest, most central computation into readable assets, then replace the outer layers step by step.

### Summary & Next Steps

**Assetization = understandable + transferable + maintainable**

Understandable: reverse-translate the black box into white-box steps; people review logic, not a black boxTransferable: plain-text specs in Git are diffable; knowledge survives staff changesMaintainable: change a definition by changing just its step; migration and recompiling for a new database are both maintenance

**Next step: pick the most troublesome legacy SQL query or stored procedure and run the loop once - reverse translate -> review -> compare and sign off -> compile. Start with one legacy SQL query and turn liability into an asset.**

