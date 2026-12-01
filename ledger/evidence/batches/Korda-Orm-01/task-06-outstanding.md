# Task-06 outstanding precompiler work

At [Korda `597187bf`](https://github.com/IzuSharp/Korda/commit/597187bf8430cce55357b4331d4696baef67a4f8), all four nodes have merged implementations and all four remain open for whole-node acceptance. The [acceptance matrix](precompile-acceptance.md) records evidence for each numbered condition. The sections below identify implementable work, dependencies and the exact inventory behind the coverage totals.

## Work by owner

| Node | Work that can proceed on this baseline | Evidence or dependency needed for closure |
| --- | --- | --- |
| [ORM-PRECOMPILE-COVERAGE](../../../../docs/korda-orm/tasks/ORM-PRECOMPILE-COVERAGE.md) | Add exact CLR MethodBindings for existing language methods. Examples with four-profile catalogue routes include [`Sql.Abs(Field<double>)`](https://github.com/IzuSharp/Korda/blob/a1e051db626dbd7493527ca60ad7235768e1ea7a/src/Orm/Language/Extended/Scalar/Sql.E01.cs#L769) and [`Sql.Substring(Field<string>, Field<int>)`](https://github.com/IzuSharp/Korda/blob/a1e051db626dbd7493527ca60ad7235768e1ea7a/src/Orm/Language/Extended/Scalar/Sql.E03.cs#L63). Check overload identity, normal and missing-binding diagnostics, nullability, SQL and logical/physical parameter order against the actual renderer. | Resolve each signature's applicable operation and availability. The related language, advanced-type, nested and dialect nodes supply missing semantics or capability evidence. The [four dialect lists](task-03-05-outstanding.md) account for 43 explicitly unimplemented cells. |
| [ORM-PRECOMPILE-FRONTEND](../../../../docs/korda-orm/tasks/ORM-PRECOMPILE-FRONTEND.md) | Extend the supported scalar and query shapes, optional clauses, multi-file input order, capture and conversion order, list shapes and DML. The schema mutation path now admits one generated non-null Int32/Int64 assignment with explicit AllRows, either Execute or one fixed RETURNING column. SQLite Native AOT hit and fallback preserve the returned row, affected count and checked conversion before session evaluation. Verify additional assignments and predicates, RETURNING degrees 2–22, parameterized and variable-degree results on their permitted profiles. [UPDATE and RETURNING](https://github.com/IzuSharp/Korda/pull/186) · [Verify](https://github.com/IzuSharp/Korda/actions/runs/46611562589/job/142528014685) | M05 shares each fixed-degree CLR method across INSERT, UPDATE and DELETE. Preserve ORMPC002 for an absent row, ORMPC003 for an unproved receiver, and ORMPC026 for a damaged binding. One-column INSERT, UPDATE and DELETE now exercise receiver selection. [Plan #66](https://github.com/IzuSharp/Plan/pull/66) · [Korda #177](https://github.com/IzuSharp/Korda/pull/177) |
| [ORM-PRECOMPILE-EMIT](../../../../docs/korda-orm/tasks/ORM-PRECOMPILE-EMIT.md) | Extend frozen capture and replay beyond the supported scalar patterns to lists, parameter frames, writers, complex projections, streams, `AsCommand` and escaped/reused handles. Verify source-side effects, conversions, exceptions, cancellation, mapper identity and disposal against ordinary execution. Direct bound scalar cardinality endpoints already have sync/async hit and fallback evidence. [Korda #178](https://github.com/IzuSharp/Korda/pull/178) | Caller-owned sessions require the reviewed Execution dispatch helper. Application DTOs need a compiler-visible neutral renderer plan and shared generator row-mapping analysis. Recheck hit and fallback with merged owner inputs, including two same-shaped DTOs with distinct CLR identities. The single-column joint prototype has bounded evidence only. [Execution](https://github.com/IzuSharp/Korda/pull/62#issuecomment-7299078903) · [Renderer](https://github.com/IzuSharp/Korda/pull/61#issuecomment-7299704744) · [Generator](https://github.com/IzuSharp/Korda/pull/74#issuecomment-7299874332) |
| [ORM-PRECOMPILE-BUILD](../../../../docs/korda-orm/tasks/ORM-PRECOMPILE-BUILD.md) | Finish the cancellation timing cases in PCB-20 and the malformed/traversal/symlink output-protection evidence in PCB-22. The installed SDK already exercises same-directory mode changes, cache invalidation, protected output and recovery. | PCB-29 also needs the integrated typed DTO and frozen snapshot, and separate zero steady-state counts for AST construction, rendering, layout and traversal. Package/Verify repeats archive-sensitive cases against the exact consumer package. [PCB-29](../../../../docs/korda-orm/tasks/ORM-PRECOMPILE-BUILD.md) · [SDK fixture](https://github.com/IzuSharp/Korda/pull/141) |

The unnumbered packet revisions still apply, including A02 parameter presentation, E04/E05, Q03, R01–R03, X01, DML/DDL and the M05 receiver rules. Closure follows the original positive and negative examples for each admitted shape.

## Exact signature inventory

The locked source catalogue has 62 SQL families and 11,118 distinct public CLR signatures. The compiler has **123 bound SQL signatures and 10,995 missing**. Its 151 registered bindings also include execution and rendering ABIs. Overloads count separately. Of the missing signatures, **9,122** have at least one associated SQL operation for which each of the four profiles declares a Native or Emulated route. This criterion establishes candidates for work. Each overload still needs a real lowering, binding and execution comparison.

The complete list is reproducible from the [pinned verifier](https://github.com/IzuSharp/Korda/blob/597187bf8430cce55357b4331d4696baef67a4f8/eng/orm/catalog/verify.py) and the committed [language catalogue](https://github.com/IzuSharp/Korda/tree/597187bf8430cce55357b4331d4696baef67a4f8/src/Orm/Language/Catalog). Run these commands from the product checkout at the snapshot commit.

```sh
python3 eng/orm/catalog/verify.py --strict --missing-bindings missing-bindings.json
sha256sum missing-bindings.json
```

At this snapshot the verifier writes the full report and exits 1 for incomplete coverage. Its SHA256 is `01b3afb03de2643b08dd098b3c2291d0b8493b57b68c4b1c69daa26e2412da8c`. Each row identifies the assembly, declaring type, method, generic arity, complete parameters, return type and associated operations/families. To recover the four-profile subset, use the four committed profile files. For each profile collect the operation IDs with at least one Native or Emulated availability entry. Intersect the four sets and select every missing signature with any operation in the intersection.

The table lists all 58 families with a missing signature. Each pair gives the number missing and the number with a four-profile route **within that family**. Families can share a CLR identity. The totals above count each identity once.

| Family group | Missing / four-profile route |
| --- | --- |
| A | A00 89/89, A01 521/519, A02 119/114, A03 47/45, A04 61/61, A05 130/130, A06 77/57, A07 182/182 |
| D | D01 322/161, D02 47/16, D03 156/70, D04 93/60, D05 164/74, D06 141/53, D07 141/131, D08 49/22, D09 40/23 |
| E | E00 29/29, E01 662/660, E02 113/113, E03 470/434, E04 288/184, E05 478/412, E06 16/16, E07 136/88, E08 92/92, E09 69/59, E10 176/102, E11 155/72, E12 9/4, E13 293/186, E14 85/36, E15 12/1 |
| M | M01 456/388, M02 137/136, M03 78/70, M04 331/25, M05 52/5, M06 10/10 |
| N | N01 2914/2914, N02 23/16, N03 23/14, N04 55/48, N05 5/2 |
| Q | Q01 223/223, Q02 313/296, Q03 163/114, Q04 56/56, Q05 439/290, Q06 20/9, Q07 47/47, Q08 9/7, Q09 171/171, Q10 21/9 |
| R and X | R01 21/21, R02 32/22, R03 6/3, X01 21/21 |

The separate jOOQ inventory at [3.21.10](https://github.com/jOOQ/jOOQ/commit/3c58109e7ab69772de75e640852935ee7e284177) counted 15,326 Java signatures, including 11,832 with the source disposition `required-planned`. See the [language node record](task-01-02-outstanding.md) for its mappings and the conditions needed to accept them.

## Integrated evidence and remaining consumer gates

The tested candidate `0409b5822c3be667e990d359c16a8e23dddbc8a6` and the integration commit share Git tree `1b727b44dfc385b1cce8bac0b6c8e24d813843ad`. The combined check exercised six selected precompile groups, four modules and 118 tooling tests. The private four-provider consumer compiled 16 sites with eight templates per site. PostgreSQL 18.7 and SQLite 3.45.3 passed four corpus queries each. MySQL 8.4.11 and MariaDB 11.8.10 passed three each and reproduced the same Int32 XOR result-type error in Auto and Off. The [Task-05 driver entry](task-03-05-outstanding.md) owns that defect jointly with the dialect owners. [Combined Verify](https://github.com/IzuSharp/Korda/actions/runs/46575787513/job/142403951926) · [XOR reproduction](https://github.com/IzuSharp/Korda/pull/103#issuecomment-7298064950)

[ORM-PRECOMPILE-VERIFY](../../../../docs/korda-orm/tasks/ORM-PRECOMPILE-VERIFY.md) and [ORM-PACKAGE](../../../../docs/korda-orm/tasks/ORM-PACKAGE.md) still need the applicable Auto/Off/Require, transitive import, mapper and Native AOT scenarios on the exact `Korda.Orm` consumer archive. [ORM-INTEGRATION](../../../../docs/korda-orm/tasks/ORM-INTEGRATION.md) owns the complete same-archive four-profile correctness matrix. Its accepted candidate is an input to [ORM-PERFORMANCE](../../../../docs/korda-orm/tasks/ORM-PERFORMANCE.md).
