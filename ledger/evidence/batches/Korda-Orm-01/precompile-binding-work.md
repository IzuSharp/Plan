# Task-06 parallel signature work

At [Korda 1151c044](https://github.com/IzuSharp/Korda/commit/1151c04416ea182cd736d0431319a2284ec23310), the strict verifier reports **356 of 11,118 distinct SQL signatures bound**. Of the **10,762** remaining, **8,928** have at least one operation with a declared Native or Emulated path in all four profile catalogues. The other **1,834** stay on the schedule for applicable-profile implementation, negative evidence or a named dependency. The counts measure CLR identities. Each implementation also needs its real SQL semantics, capability decisions, compiler lowering and observable behavior. The separate pinned jOOQ source inventory has 11,832 required-planned declaration rows. [Source and compiler inventories](task-06-outstanding.md)

## Ownership and first slices

The partition assigns each missing identity once. Across the input, 59 missing identities name multiple families. Choose the lexicographically first family of a four-profile operation when one exists. Otherwise choose the lexicographically first family of any associated operation. Preserve every operation and receiver variant on the owner's row. The first and second numeric columns are disjoint.

| Families | Four profiles | Other routes | Parallel implementation and verification |
| --- | ---: | ---: | --- |
| A00–A07 | 1,185 | 29 | The Types/Expressions and compiler capture owner integrated ten fixed-width Value/Literal identities at `b65cb35e`. Fourteen lifted/BigInteger identities and the first A04 Boolean predicates and folds are in review. Exercise three-valued logic and side-effect order. [Fixed widths](https://github.com/IzuSharp/Korda/pull/193) · [Lifted and BigInteger](https://github.com/IzuSharp/Korda/pull/196) The open Boolean candidates cover 27 initial identities across A01/A02/A04, four expanded folds, one fresh explicit finite-sequence identity and twelve immutable condition model operations. Ten further candidate bindings cover the six A04 existence connectives and four A05 existence/uniqueness predicates on proved scalar SELECT/WHERE expressions. Four profiles matched ordinary renderings, and the SQLite native hit/miss fixture preserved argument order and zero/five runtime slots. Filtered scalar subqueries have a concrete product candidate. Query locals outside the proved region, other query shapes, operand metadata and fragment forms remain open. [Subquery evidence](https://github.com/IzuSharp/Korda/pull/230) [Predicate recipes](https://github.com/IzuSharp/Korda/pull/208) · [Fold overloads](https://github.com/IzuSharp/Korda/pull/212) · [Finite sequences](https://github.com/IzuSharp/Korda/pull/218) · [Condition model](https://github.com/IzuSharp/Korda/pull/223) |
| E00–E10 | 2,013 | 322 | The scalar compiler owner handles overloads sharing an operand and result rule. The first 152 E01/E03 overloads merged at `1b451606`. The dialect/driver owner supplies independent engine evidence. Integration `1151c044` adds 26 non-null NumericFields identities for promoted Int32/Int64, Float64 and decimal. The host compared all 32 covered overloads, including six existing ones. Lifted operands and divide/modulo require their own overload and result checks. [Arithmetic compiler](https://github.com/IzuSharp/Korda/pull/211) [Compiler](https://github.com/IzuSharp/Korda/pull/189) · [Wire result](https://github.com/IzuSharp/Korda/pull/198) |
| N01 | 2,911 | 0 | Five stacked candidates cover 803 distinct fixed-degree identities across degrees 1–22. The first adds 22 constructors and 132 ordered/equality comparisons, the second adds 44 row NULL tests and 88 ranges, and the third adds 44 empty membership and 44 null-safe comparisons. The fourth adds the 253 `FieldN` accessors on typed row expressions, with ordinary and compiled construction retaining the effects of unselected fields. [Row components](https://github.com/IzuSharp/Korda/pull/220) The fifth covers 176 typed field-argument comparisons. All five share the same ordinary comparison, type-validation, capture-order and physical-layout checks. [Separate fields](https://github.com/IzuSharp/Korda/pull/227) The integrated totals exclude each candidate until merge. Remaining N01 work includes component, record, nonempty-list, query, staged and variable-degree overloads. [Constructors and comparisons](https://github.com/IzuSharp/Korda/pull/207) · [NULL and range](https://github.com/IzuSharp/Korda/pull/210) · [Membership and distinct](https://github.com/IzuSharp/Korda/pull/217) |
| Q01–Q10 | 1,192 | 240 | The Query/Frontend owner integrated `6931a468`, binding the 21 fixed schema SELECT degrees 2–22. Four-profile checks compare ordinary CLR SQL, aliases, members and template identity. The installed SQLite native consumer reads the two-column string/Int64 row in declared order even with reversed named arguments. [Query integration](https://github.com/IzuSharp/Korda/pull/205) Candidate `46599ac9` adds the 22 fixed SELECT DISTINCT degrees 1–22. Four-profile comparisons cover scalar, filtered scalar and physical schema fields. A private SQLite Native AOT consumer selects the single distinct row from duplicate heterogeneous input. [DISTINCT candidate](https://github.com/IzuSharp/Korda/pull/222) Reuse the flat shape and typed emission delivered for RETURNING. Continue with a proved FROM and query scopes, followed by query.seek and CTE headers as their underlying semantics become available. |
| M01–M06 | 627 | 409 | The DML/Frontend owner integrated fixed RETURNING degrees 2–22 at `c6c21d61`. Next are stored assignment and predicate shapes. Queue insert.values, rows/records and SELECT inputs separately. Validate actual row counts and result rows per permitted receiver/profile. [Fixed RETURNING](https://github.com/IzuSharp/Korda/pull/201) |
| E11–E15 and N02–N05 | 361 | 278 | AdvancedTypes/Nested and provider owners pair descriptor/capture evidence with actual readers. Start the PostgreSQL declaration Value and explicit Param cases using cidr and closed ranges, carrying the exact CodecId. Retain explicit profile negatives. Stage document and nested table projections by shape and conversion contract. [PostgreSQL declarations](https://github.com/IzuSharp/Korda/pull/197) |
| D01–D09 | 572 | 543 | Candidate `fa2213e2` implements four constant-name DROP builders on tables and views and the generic ToCommand completion. Its native sync/async calls keep the provider’s original nonquery integer on all four engines. Continue with relation-bound and multi-step DDL builders. [DDL compiler](https://github.com/IzuSharp/Korda/pull/215) Keep schema keys, foreign keys and relation-bound expressions with their own typed adapters and per-profile refusal cases. |
| R01–R03 and X01–X05 | 67 | 13 | The next routines/declared-SQL owner starts the typed declared command/result wrappers with static SQL and ordered typed holes. Keep procedure transport and OUT/INOUT checks with the Raw/driver owner. Retain the unsupported and source-boundary dispositions. |
| **Total** | **8,928** | **1,834** | **10,762 distinct missing CLR identities** |

## Dispatch and integration

1. Work from an immutable product commit. The first simultaneous implementation streams are atoms/Boolean, scalar functions, fixed rows, and SELECT/DML projections. Provider owners can run independent PostgreSQL, SQLite, MySQL and MariaDB comparisons against the same candidate while frontend work proceeds. DDL, declared SQL and the next grammar slices can use newly free owners. Task-01 through Task-05 owners continue delivering the actual CI routing, type, renderer, schema, execution, mapper and transport inputs.
2. Claim an operation and a closed signature set in its product PR or linked Plan entry. Reuse an existing topic and PR. Record the exact added CLR identities in the candidate catalogue diff. A method such as fixed RETURNING has one binding row even when its operation depends on the receiver. One owner integrates its complete receiver table.
3. Use separate worktrees and family-specific source/test files. For overlapping compiler dispatch or catalogue changes, the integration owner preserves the union by full CLR signature, compares conflicting recipes, and reruns the real CLR verifier after integrating. Independent PR checks can run together. The single consumer archive and its CI scheduling are unchanged.
4. Each slice verifies the original method through Roslyn, compared runtime/compiled SQL and physical parameter order, execution or explicit refusal on applicable profiles, and C# capture, conversion and replay behavior. Prove the first representative of each new wire/reader behavior on the real transport. Merge only a tested candidate, then update the [outstanding record](task-06-outstanding.md) and [condition matrix](precompile-acceptance.md) with its SHA, proof and residual cases. Recompute the inventory at the merge commit so stacked and cross-family PRs are counted once.

## Reproduce the worklist

Run the product verifier at the named commit. It returns 1 after writing the missing-signature report for this incomplete baseline. The report SHA256 is `5b1720627bb54cb49c266f29da51e5a783193a576e2f08faff279a5b3296d974`. The script below emits one JSON line per missing signature, preserving the full CLR identity and all associated families/operations. Redirect it to a temporary file when selecting a tranche.

```sh
python3 eng/orm/catalog/verify.py --strict --missing-bindings /tmp/korda-missing.json
```

```python
import json
from pathlib import Path

profiles = Path("src/Orm/Language/Catalog/profiles")
supported = []
for filename in ("postgresql-18", "sqlite-3.45", "mysql-8.4", "mariadb-11.8"):
    entries = json.loads((profiles / (filename + ".json")).read_bytes())["Entries"]
    supported.append({e["OperationId"] for e in entries if e["State"] in ("Native", "Emulated")})
four = set.intersection(*supported)
report = json.loads(Path("/tmp/korda-missing.json").read_bytes())
for row in report["MissingBindings"]:
    operations = row["Operations"]
    eligible = [operation for operation in operations if operation["OperationId"] in four]
    family = min(f for operation in (eligible or operations) for f in operation["Families"])
    print(json.dumps({"ownerFamily": family, "fourProfiles": bool(eligible), "signature": row}))
```
