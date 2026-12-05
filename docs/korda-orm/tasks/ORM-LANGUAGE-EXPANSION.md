# ORM-LANGUAGE-EXPANSION — complete the source-derived SQL grammar without a second compiler

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and inputs

Use the immutable Design revision in `../implementation-graph.json`, contracts
0.3 / ORM-C07–ORM-C08 and Design's `precompile-coverage.md`,
`compile-time-design.md`, `language-surface.md`, `implementation-spec.md` and
`upstream-policy.md`. Preserve compatible ORM-C01–ORM-C06 declarations and the
unchanged Dapper.AOT Runtime execution choice.

Implement the full source-derived language additions and reviewed semantic
operation catalogue required by Design's family matrix and exhaustive appendices.
The existing basic query/expression/DML packets are the first compatible layer,
not the final grammar limit. The target includes static SELECT, DML, DDL, advanced
expressions, nesting, SQL lambdas and all available relevant public Step behavior.
The compile-time frontend uses these same immutable factories and render rules.
It must not be redesigned for each new function.

Start after `ORM-FOUNDATION`. Acceptance requires actual `ORM-TYPES`, `ORM-QUERY`,
`ORM-EXPRESSIONS`, `ORM-DML` and `ORM-RELATIONAL`. Implement against their fixed
declarations/stubs in parallel. Advanced/nested/provider implementations join at
ORM-PRECOMPILE-COVERAGE and final Integration, so this task does not wait to begin
on all four live databases or a completed compiler emitter.

## Source inheritance and owned files

Use jOOQ 3.21.10 at `3c58109e7ab69772de75e640852935ee7e284177`. Design sections
6/8 and Appendices A/B/C give the complete operation families and exact source
exceptions. Port reviewed available SQL semantics; independently specified
QUALIFY/nullable-quantifier adaptations keep their distinct provenance. No
commercial source, Java execution runtime, EF Runtime or LINQ translation is added.

| Owned path | Required content |
| --- | --- |
| `src/Orm/Language/Catalog/` | Reviewed operation/signature/child/type/null/conversion/availability metadata, stable operation IDs and generated declaration inputs |
| `Language/Extended/Sql.ScalarFunctions.cs` | Same-assembly partial Sql facade for the full scalar function catalogue |
| `Language/Extended/Sql.Aggregates.cs` | Aggregate and ordered/hypothetical-set factories; source-specific result rules |
| `Language/Extended/AggregateModifierOperations.cs` | FILTER/WITHIN GROUP and allowed aggregate modifiers |
| `Language/Extended/ExtendedRowOperations.cs` | Degree9..22/N and additional row/quantified predicates |
| `Language/Extended/ExtendedRelationalOperations.cs` | Named-window inheritance, frame expressions, table sources and added relational grammar |
| `Language/Extended/Sql.DocumentFunctions.cs` | JSON/XML factories and typed option builders |
| `Language/Extended/Sql.ArrayFunctions.cs` | SQL arrays and SQL lambda factories, scoped SQL variables |
| `Language/Extended/Sql.Ddl.cs`, `DdlOperations.cs` | Source-derived Create/Alter/Drop state transitions and DdlCommand completion |
| `Language/Extended/Sql.Merge.cs`, `MergeOperations.cs` | Ordered MERGE actions with source/target scopes |
| `Language/Extended/Sql.ControlStatements.cs` | Available session/transaction/basic block construction; service boundaries retained |
| `src/Orm/Rendering/Expansion/` | Additional pure operation renderers and shared lowering passes, including the exact section 7 rules |
| `tests/Orm/LanguageExpansion/` | Node/API/validation/lowering tests, generated overload checks and `verify.py` |

Foundation owns Contracts node/handle/enum declarations, project files and the
shared non-generic SqlSemanticBuilder interface. This task supplies the expanded
factory recipes and typed data behavior against those declarations. Existing
family owners keep their existing directories. New public extension classes are
`ExtendedRowOperations`, `AggregateModifierOperations`, `ExtendedRelationalOperations`
and DDL/MERGE-specific classes; the old extension classes and method identities
remain intact. Only the existing Sql facade is split into same-assembly partial
fragments. No type spans assemblies.

Rendering's owner integrates the reserved expansion dispatch entries. A
`FunctionNode` still goes through one FunctionId dispatch; scalar function growth
does not add one Roslyn visitor branch per function. Expansion passes consume and
return immutable SqlNode graphs and use the same scope/type validators. Dialect
owners supply actual versioned capability tables and codec requirements; this
task does not create competing dialect singletons or provider registries.

E09, E11, E12 and E13 use the exact Korda.Orm.Contracts definitions of
`Korda.Orm.SqlArray<T>`, `Korda.Orm.JsonText` and `Korda.Orm.JsonbText`
in public field and aggregate signatures. Compile these calls in a consumer
and check their defining assembly and portable identity against runtime and
compiler projections. The original [advanced types packet](ORM-ADVANCED-TYPES.md)
governs carrier semantics and downstream codec acceptance.

## Fixed data and public seams

### Operation catalogue

Each source operation has one stable operation ID and a typed descriptor:

```text
operationId, familyId, upstreamSignature/implementation
nodeKind, orderedChildRoles, structuralOptions, builderTransition
typeRule, nullRule, conversionRule, resultShapeRule, scopeRule
allowedModifiers, SQL volatility, mayRaise
sharedFactory, renderer/lowering rule IDs, profile prerequisites
public overload identities, capture/evaluation recipes, fixture IDs
```

The compiler binding record and its fields are owned by ORM-C07 and consumed by
ORM-PRECOMPILE-COVERAGE/FRONTEND. This task fills semantic data and recipes; it does
not create a competing MethodBinding layout. Unknown operation IDs fail closed.
Unknown public Korda overloads are catalogue errors, not an invitation to render
their method name as a database function.

Use the exact maintained files and canonical byte rules in Design section 2.2:
catalog.json, operations/<familyId>.json for every family, and the four named
profiles/*.json files. Coverage generates method-bindings.json and
coverage-manifest.json; Packaging places that same payload at
tools/net11.0/any/catalog. A profile row references operation/availability,
validator, lowering, codec and transport IDs already declared in this catalogue.
No second package format or handwritten compiler capability map is introduced.

### Shared expansion pipeline and assembly direction

Implement `ExpansionLowering.BeforeDialect(SqlNode,SqlProfile,DialectCapabilitySet)`
and `AfterDialect` in Rendering/Expansion, using the exact Contracts declarations
in Design section 3.3. Both return SqlNode. Rendering's owner calls
DescribeCapabilities once, checks metadata/hash identity, runs BeforeDialect,
calls IDialectRules.Lower, runs AfterDialect, revalidates and writes the result.
Rules.Lower invokes NestedLowering before its own dialect transformation.
Concrete dialects never reference Rendering; Nested never calls either expansion
method. No reverse assembly reference is needed to obtain profile facts.

Generate immutable capability rows and closed lookup/validator switches from the
same catalogue. BeforeDialect resolves named windows and applies QUALIFY before
DISTINCT ON, followed by the declared relational/aggregate/scalar passes.
AfterDialect runs its fixed topologically ordered list once for new expansion
nodes. Each rule declares its input/output tags, phase and decreasing expansion
rank. Reject cycles, unknown emitted tags and a post-pass that produces Nested
nodes or needs the completed dialect phase. Do not implement a retry-until-valid
render loop. Track applied rule IDs for template diagnostics while preserving
scope, conversion, shape and occurrence identities throughout.

For MariaDB frame parameters, the MySqlConnectorText requirement is static under
contract 0.4's retained CanPrepare=false/fresh-command policy. Carry that requirement into
the frozen profile's required command_transport="mysqlconnector.text" setting;
the existing profile hash/preflight is its contract identity, with no extra public
plan field. Do not infer it by executing a probe or consulting Execution from
Rendering. Any future prepared mode requires a reviewed capability/contract.

### Node payloads

Use exactly the ordered node payloads in Design section 4. Ordinary functions extend
the closed generated FunctionId and FunctionNode rules. Add AggregateCallNode,
NamedFunctionNode, QuantifiedComparisonNode, GroupingNode, SeekNode,
TableFunctionNode/relation decorations, SQLLambdaNode, JsonTableNode, XmlTableNode,
UDT/sequence nodes, MergeNode, DdlCommandNode and StatementSequenceNode only for
grammar needing their explicit payload. Preserve existing dedicated arithmetic,
comparison, CASE, CTE, set and nested nodes and all conversion lineage.

The generic factory recipe calls SqlSemanticBuilder with SQL children, structural
metadata and typed placeholder descriptors. It must not need actual request data
to derive a result shape. Public runtime constructors create captured sidecars
with the existing capture rules; compiler callers supply placeholders and an
independent evaluation schedule. A semantic operation's SQL/type validation is
implemented once.

### Declared SQL composition (X01)

Use the pinned Design section 4 node payloads and the X01 composition rules in section 6. Test quoted text containing brace and question marks next to actual typed holes, repeated physical occurrences, profile mode changes, a bare table name with a separately quoted alias, duplicate or malformed result columns, and ordinary sibling rejection alongside successful lateral references. Exercise a table fragment with an explicit ordered result shape and reject unknown dynamic identifiers or shapes in strict mode. Publish the operation, result and constant-structure recipes for compiler binding. The existing low-level terminal declaration uses its physical layout as specified in ORM-RENDER.

### Exact DDL command seam

Add the `public sealed DdlCommand` Contracts handle from Design section 4.1. It
wraps `DdlCommandNode` and captured values and has only internal constructors.
Use the single immutable `DdlBuilder<TVerb,TObject>` wrapper and the closed marker
pairs/transition table in Design 4.1. Do not generate the Java Step interface
inheritance hierarchy. The registered pure `DdlOperations.ToCommand` validates
profile-independent completion and produces DdlCommand; incomplete builders have
no Execute method or implicit conversion. Render applies the selected profile's
remaining grammar/parameter/capability checks. DdlCommand does not derive from
Mutation.

The existing SqlRenderer gains `Render(DdlCommand, SqlProfile, RenderShape? = null)`
returning RenderedMutationTemplate and `RenderAndBind(DdlCommand, SqlProfile,
ParameterValues? = null)` returning BoundMutation. These legacy public template
names now represent non-row command plans. Execution's additive DdlExecutionExtensions
provides `Execute(DdlCommand, OrmSession)` and `ExecuteAsync(DdlCommand, OrmSession,
CancellationToken = default)`. The compiled path uses CompiledCommand<TArgs>.
Return the driver's actual nonquery result, including a DDL sentinel. Do not
invent an affected-row count, hidden transaction or extra statement.

### Degree-N and window seams

Generate the existing Row/RowExpression/projection/value-row patterns through
degree22. Preserve existing scalar Select and degree1..8 behavior. Add
RowExpressionN and `Sql.Row(params IField[])` plus the exact comparison/null/IN
methods in Design section 4.2. Put those additional extension overloads in
ExtendedRowOperations. N-degree values retain an explicit descriptor vector and
never create CLR types dynamically.

Add `Sql.Window(NamedWindow parent)` and `WindowNode.BaseWindowName`. Resolve and
validate parent windows by the prescribed three-state DFS; direct Over(named)
remains distinct from copying/inheriting a window specification. Add the exact
Param<long>/Field<long> WindowBound offset overloads and captured-sidecar behavior
from Design 4.2. No runtime value changes a frame's unit/kind or SQL string on an
accepted parameter-offset profile.

Use Design 4.2's exact offset/transport matrix. Bound-kind order, not absolute
offset magnitudes, determines frame syntax validity; same-kind reversed offsets
produce a valid empty frame. MariaDB parameter offsets require the already chosen
CanPrepare=false MySqlConnector text protocol and a required actual driver test;
server-prepared marker rejection is a separate capability row. Do not reject a
fixed template merely because this driver's normal wire binding writes literals.

Consume C03's occurrence-level ParameterValueConstraint and logical
ListParameterShape contracts without another guard or layout model. A complete
direct scalar ParameterNode frame offset uses the constraint-aware NextParameter
overload with NonNegativeInt64. An ordinary use of that same slot, or its use
inside SQL arithmetic, keeps None. The shared pure validator runs at the existing
Bind boundary; no snapshot or provider lookup is added to the range guard.
The common pipeline collects referenced list shapes from the final logical graph
before expansion, so a rule eliminating physical occurrences cannot erase its
already required list descriptor/count. Do not collect abandoned clauses from an
earlier immutable query version or treat a native SQL array as an expanded list.

Implement Design 4.3's exact locking additions: NoKeyUpdate/KeyShare, WaitFor,
WaitSeconds, field-to-local-relation OF adapters and profile rules. Seconds in a
WAIT literal are structural. MySQL OF and MariaDB InnoDB NOWAIT/SKIP LOCKED/WAIT
are required native rows. PostgreSQL/MySQL bounded-wait source emulation would
require extra SET statements and remains unsupported by the single-command
execution contract; do not hide that limitation under a frontend diagnostic.

## Mechanical implementation sequence

### 1. Import operation meaning, not Java execution machinery

1. For each Appendix A/B/C operation, open the pinned constructor, result-type
   logic, node modifiers and actual `accept` implementation. Follow inherited
   aggregate/window/table helpers and the section 8 exception map. Record the
   source path/symbol and reuse kind before implementation.
2. Normalize value, Param and Field overloads to the same semantic operation.
   Preserve meaningful mode distinctions: named field versus SQL fragment,
   window rank versus hypothetical rank, vendor conflict `values` versus VALUES
   relation, CASE-like decode versus vendor byte decode, and literal versus bind.
3. Generate the source-derived C# declarations using the existing Field/value/Param
   patterns, generic arity and descriptor mapping. New names use the Design
   PascalCase/keyword-escape rule; existing C# names are stable aliases. Check
   reference-nullability overload collisions at generation time.
4. Translate immutable operand/result/type/null rules, replacing Java Class and
   DataType reflection with portable static descriptors. Keep SQL/CLR carrier
   differences explicit and preserve existing checked read conversion IDs.
5. Port native/emulated SQL branches into the shared renderer. Retain profile
   preconditions and semantic comments for nonobvious rewrites. Java Configuration,
   JDBC execution, RecordMapper, listeners, connection mutation and runtime code
   emission never enter the pure dependency closure.

### 2. Scalar/function and modifier families

Complete A01–A07 and E01–E15 from the exact name/interface membership. For a normal
function, implementation consists of a catalogue row, typed public overloads,
shared semantic factory/type/null rule, renderer/profile rule and fixtures. It
must not require a special case in C# query location, capture extraction, rewrite,
MSBuild or Dapper execution.

Keep comparisons, NULL distinctness, CASE/COALESCE, patterns, signed arithmetic,
numeric widening and conversion lineage consistent with existing contracts.
Add missing math/bit/text/binary/date/system functions without broadening a strict
provider reader to accept unrelated physical storage types. Unsupported physical
representations remain codec/type failures rather than silent text conversions.

AggregateCallNode stores ordinary arguments, DISTINCT, FILTER and within-group
sorts separately. Allowed modifiers, NULL retention, separator role, empty result
and numeric result rule are per operation. WindowCall/Over data stores null
treatment, first/last, offset/default and specification independently. An SQL
window over a grouped aggregate is a valid phase pattern where supported; the
old blanket nested-aggregate rejection must distinguish that from nesting two
same-phase aggregates.

### 3. Relational, array/document and nested grammar

Implement Q01–Q10 and N01–N05 against the existing query/scope/result contracts.
The compiler-facing factory recursively accepts any implemented SQL child, so
adding a CTE, derived table, window, row, array lambda or document expression does
not add a different frontend translation pipeline.

For Q10, implement the three immutable query-model waiting setters in Design §4.3. Initialize an absent lock to Update, preserve an existing strength and ordered OF targets, and replace the wait mode with its associated seconds. Verify that earlier query values retain their original waiting behavior and the Fluent methods still reject a missing or contradictory wait selection.

Named relations preserve identity separate from alias text. CTE allocation occurs
before body validation; recursive reference scope is explicit. SQL array lambda
parameters have lexical SQL-variable IDs, typed body and captured slots. Runtime
construction invokes the approved builder once to create immutable SQL structure;
compile-time construction analyzes that body without invoking the callback.

JSON/XML options are typed node fields. Do not omit NULL/ABSENT, RETURNING,
wrapper/empty/error or passing policy. Table-valued document functions have fixed
column descriptors and paths. SQL arrays retain SQL element/null/index semantics;
JSON transport is not an implicit replacement. PostgreSQL extension types retain
empty/bounds/infinity/domain/network semantics and use the chosen .NET codecs.

Extend degree-specialized signatures by generation, then validate N-degree paths
using descriptor vectors. Projection/nested collection conversion IDs survive all
aliases, scalar subqueries, windows, CTEs and set operands. Advanced/nested owners
provide their actual transport/codecs at the Coverage integration gate.

### 4. DML, DDL and control families

Complete M01–M06 with INSERT/UPDATE/DELETE extensions, ordered MERGE actions and
delta-table/returning shape distinctions. A single-command semantic contract must
not be implemented with multiple hidden commands. MERGE clauses preserve target
and source scopes, row/column degree, ordered condition precedence and the exact
native/version capability; an INSERT ON CONFLICT approximation is not a general
MERGE implementation.

Follow Design 5.2's closed PG18 action/result matrix. Preserve the pin's
deleteWhere-before-update normalization, and distinguish it from an Oracle-style
update-then-delete assumption. PostgreSQL result-bearing MERGE is an explicit
native-specification extension reusing ReturningMutation, since the reviewed
jOOQ MergeImpl has no returning API. The SQLite JSON_TABLE row is the fixed
unsupported boundary in Design 5.3; json_each/json_tree remain separately typed
table-function operations and do not count as JSON_TABLE parity.

For the separate deprecated `MergeUpsert` signature rows in M04, preserve
the keyed command intent and both PostgreSQL input forms in Design §5.2.
Verify an actual conflict arbiter and trigger-modified input for VALUES, the
ordered key projection and duplicated source cardinality for SELECT, and the
explicit profile failures before publication. When keys are omitted, cover
VALUES with a default-populated primary key outside the input list, and SELECT
with the declared key paired to leading source positions, including a one-column
source assigned to a different target column. Check that an explicit key outside
the target input list and an empty matched SET fail before SQL emission. For
omitted keys, reject an insufficient source degree or an incompatible comparison
type. Include the source's degree 1–22
and runtime-degree KEY, VALUES and SELECT APIs in the signature ledger.

Complete D01–D09 by mapping the available public Create/Alter/Drop/Truncate Step
operations into the exact closed wrapper pairs and transitions in Design 4.1.
Generate receiver-specific extension overloads, not a Step interface hierarchy.
Copy the corresponding immutable
action payload and SQL grammar from each actual *Impl. Column/default/identity,
constraint/reference actions, index predicates/include, CTAS/view query source,
sequence options, comments and privilege targets remain typed structure. Build
terminal DdlCommand handles only from complete valid states. Runtime unbindable
DDL literals/names are dynamic shape, not a fixed SQL template.

R01 routine metadata, R02 transaction/session statements and available R03 blocks
remain explicit command/service boundaries. The pure SQL model does not own a
connection, commit an implicit transaction, discover a routine by reflection or
execute business code during compilation. Parser, live Meta acquisition, diff,
migration orchestration and Java execution utilities remain X02–X04 services.

### 5. Implement the mandatory shared lowerings

Use Design section 7 as the exact algorithms and fixture contract:

- DISTINCT ON: source-derived ROW_NUMBER selection on SQLite/MySQL/MariaDB;
  preserve visible shape, original order, NULL grouping, tails and safe evaluation.
- QUALIFY: the explicitly independent window-output/predicate/final-filter layers;
  preserve phase order, alias identity, nullable predicates, DISTINCT/order/limit,
  correlated scope and unsupported effect combinations.
- FILTER: native where supported; operation-specific CASE arguments for
  NULL-ignoring aggregates; COUNT star -> CASE 1; no generic rewrite for
  NULL-retaining aggregates.
- SEMI/ANTI: source-derived EXISTS/NOT EXISTS at the correct join Boolean scope;
  preserve left duplicates and prohibit right-side output columns.
- Quantified nullable predicates: native where possible; otherwise the single
  comparison stream and true/false/unknown aggregation from Design. An EXISTS-only
  source helper does not prove projected three-valued equivalence. On MariaDB use
  Design 7.4's legal aggregate block and CASE true/NOT/else unknown flag; preserve
  the observed nullable row-comparison IS NULL regression and exact complex-
  correlated restriction as distinct fixtures.
- NULL sort ordering, condition/field conversion, null-distinct comparison,
  named-window expansion, known-schema asterisk exclusion and eligible CTAS:
  source-derived shared rules with precise capability and type metadata.

Every operation declares SQL volatility and potential failure. No lowering may
duplicate or hoist a volatile/unknown/potentially failing expression without an
accepted proof/rule. A rejection identifies that exact emulation combination and
is identical on both frontends; it is not a generic C# unsupported diagnostic.

## Required changes to earlier limited scope

| Earlier finite assumption | Required replacement |
| --- | --- |
| FunctionId has only the small basic aggregate/text set | Closed generated catalogue contains the full available operation set and exact per-signature mappings |
| Row conveniences stop at 8 | Generate through 22 plus the explicit descriptor-based N seam; no compiler arity cutoff |
| DISTINCT ON is PostgreSQL-only | Shared source-derived row-number emulation mandatory for the other three profiles |
| QUALIFY is rejected on all four profiles | Required independent safe-graph lowering with exact phase/volatility guards |
| Only simple aggregates and ROW_NUMBER/RANK/DENSE_RANK | Full aggregate/window families and modifiers, with per-function capability and type rules |
| Named-window inheritance has no entry | Exact Sql.Window(parent) graph/DFS/rule contract |
| Every window offset is a structural Int64 literal | Additional typed expression/Param offset forms, admitted per profile grammar |
| Locks are Update/Share; MySQL OF is empty; MariaDB has no wait modifiers | Full modes and exact native/engine rules in Design 4.3; bounded wait remains an explicit execution-contract limit where it needs extra statements |
| DDL is grouped with optional parser/schema tooling | DDL grammar and command precompilation mandatory; parser/acquisition/diff tools stay separately optional |
| Only INSERT/UPDATE/DELETE are mutation grammar | MERGE and data-change/returning families included with honest profile/version capabilities |
| QOM alone is the feature inventory | Union of DSL, Step/model operations, actual renderer/helper closure, dialect DSL and type metadata |

Do not edit another task owner's files opportunistically. Coordinate the small
core visitor/facade integration through the shared declarations and additive
dispatch seam, then demonstrate the actual combined build at this task's gate.

## Concrete acceptance cases

Use the exact Author/Book fixture in Design. Run every operation's fixture and the
following cross-family cases, keeping expected outputs distinct from source-count
completeness:

| Case | Required result |
| --- | --- |
| LANGX-01 Math/string/binary/date | power(2,3)=8, substring('abcd',2,2)='bc', byte preservation and leap-day addition; type/null/domain negatives |
| LANGX-02 Complete overload generation | No collision or missing signature; foreign same-spelling method not accepted; concrete generic/nullability carriers preserved |
| LANGX-03 Aggregate modifiers | Filter Price >=10 gives count2/sum30; false gives count0/sumNULL; ordered titles A,B,C; NULL-retaining collection semantics stay intact |
| LANGX-04 Windows/grouping | Running price totals10,30,35; peers distinguish ROWS/RANGE/GROUPS; legal grouped aggregate window works; illegal same-phase nesting fails |
| LANGX-05 DISTINCT ON/QUALIFY | First Book per Author is12,13; runtime rank limit2 returns11,12,13 without changing the fixed template |
| LANGX-06 Semi/anti/quantifiers | Semi Authors1,2; anti3; all seven ANY/ALL truth-table outcomes preserve NULL in projection/NOT/CASE |
| LANGX-07 Recursive/static nesting | SQL recursive 1..3; CTE+window+set tail preserves root order/limit and lexical scope |
| LANGX-08 Degree and window expansion | Degrees1,8,9,22,23; N mismatch rejection; inherited window cycle/frame/order errors; parameter offset stable SQL |
| LANGX-09 Documents/arrays | JSON missing versus JSON null versus SQL NULL; XML declared-mode round trip; `[1,2,NULL]` map/filter rules; unsupported profile type explicit |
| LANGX-10 DML and MERGE | Correct affected/result rows and target/source scopes; native MERGE fixture; unsupported profile emits before mutation |
| LANGX-11 DDL | Create/query/inspect/drop disposable table/view/index with exact metadata; sentinel nonquery return unchanged; unsupported ALTER action precise |
| LANGX-12 Provenance/effects | Source-unavailable hierarchy/PIVOT/procedural grammar cannot render an empty approximation; volatile/throwing unsafe rewrite fails with exact reason |
| LANGX-13 Lock state and native profiles | PG NoKeyUpdate/KeyShare, MySQL OF alias, MariaDB WAIT 0/NOWAIT/SKIP LOCKED on InnoDB; unsupported bounded-wait/session emulation fails before dispatch |
| LANGX-14 MERGE result/action distinctions | All PG18 match-kind/action rows, source/target scope, nullable returning shape, native duplicate-source error and deleteWhere normalization from Design 5.2 |
| LANGX-15 Expansion stages and metadata | Same canonical graph/SQL for runtime and compiler, with exact before/dialect/after order; mismatched profile facts fail, and an after-stage rule cannot re-enter Nested/dialect lowering |

Extend LANGX-08 with direct negative Param rejection (BIND-005), ordinary reuse of
that slot without the constraint, and n=-2 in arithmetic offset n+5 on PG/SQLite.
Extend LANGX-15 with the stable nested empty-IN case from PCOV-09: listA count2 and
listB count0 have no surviving SQL occurrences but retain two ListParameterShape
entries and their original validation order. Runtime and compiled plans compare
those arrays and each occurrence Constraint, not only SQL/result columns.

The task's pure gate checks nodes, overload binding, normalization/lowering and
type/scope outcomes. The actual four-profile SQL corpus is accepted by
ORM-PRECOMPILE-COVERAGE with its dialect dependencies. Final compiler replacement,
Native AOT/Dapper execution and all-source effect timing belong to Integration.
No passing layer substitutes for another.

## Local validation and CI selection

After product implementation authorization:

```bash
python3 tests/Orm/LanguageExpansion/verify.py
dotnet test tests/Orm/LanguageExpansion/Korda.Orm.LanguageExpansion.Tests.csproj -c Release
python3 tests/Orm/LanguageExpansion/verify.py --generated-api --all-families
python3 tests/Orm/LanguageExpansion/verify.py --lowerings --truth-tables
```

These test projects/entry points are packet outputs. They use fixed metadata and
require neither a database nor Java. Four-profile renderer/database/native
consumers use the maintained Coverage corpus through their respective owners.
Register `orm-language-expansion` dependencies on Contracts, Types, Query,
Expressions, DML and Relational, with actual semantic family selection. A scalar
function addition selects its overload/type/renderer cases; shared visitor or
parameter-role changes select the applicable wider compiler corpus. Documentation
CI remains the existing independent-graph/prose mechanism and runs none of these
product tests.

## Stop and handoff

Stop after the complete reviewed operation/factory/lowering additions are
implemented and the actual core language modules integrate without parallel
contract definitions. Hand the validated semantic catalogue and fixtures to
Coverage/Frontend and the exact profile prerequisites to dialect owners. Report
source-unavailable/absent/unsupported rows honestly; do not describe them as
successful typed grammar support. The complete family plan remains mandatory,
and temporary source copies, prototypes, generated artifacts and logs remain local.

### E05 offset-time integration

Cover all four E05 currentOffsetTime/offsetTime declarations using the SqlOffsetTime identity and exact string parsing of Design precompile-coverage §2.1. Keep the server clock expression and frozen input cells distinct. Check the shared runtime/compiler result and explicit unsupported profiles.

### Routine metadata and typed statement integration

Implement Design precompile-coverage §4.1 R01–R03. Verify typed routine parameters, immutable registration-order lists, independent direction/defaulted/unnamed facts, optional return ordinal, and identity through an INOUT parameter in both lists. Freeze ordered block children once and classify all supported typed controls and blocks for session admission. Test the direct SQL export on PostgreSQL 18, SQLite 3.45+, MySQL 8.4 and MariaDB 11.8 with committed row 2, savepoint-reverted row 3 and fully rolled-back row 4.

### E04 vendor binary-string adaptation

Map each of the 33 pinned legacy Java String E04 overloads in Design precompile-coverage Appendix C to the corresponding byte-array or binary-field C# method. Preserve raw and field operand roles, arity, the length result and the separate text digest forms. The individual source rows retain independent coverage status.

### E05 elapsed day-to-second intervals

Implement the eight no-unit timestampDiff/localDateTimeDiff source forms as first minus second with the §2.1 signed day-time interval descriptor. Preserve scalar DatePart count forms separately, ordered source captures, max endpoint precision and NULL propagation.

### E05 offset-date-time source disposition

Record both checked UTC candidates and pending original-offset behavior on the three offsetDateTime overloads and currentOffsetDateTime. Keep Instant normalization distinct. Verify rejection of nonzero offsets, malformed strings, absent default-zone policy, and UTC NULL/precision preservation.

For SQLite, `currentInstant()` renders the UTC statement clock in the same canonical TEXT form as a stored `TimestampTz`. The source clock has whole-second precision. Keep all six fractional digits in its physical representation and verify a comparison with a stored instant through the actual driver.

### X01 declared result queries

Implement §6 X01 declared result queries and the four D05 view-body variants. Keep static scalar projection witnesses independent of the neutral query and captures. Verify accepted SELECT/WITH text, nested clause order, output degree, SELECT INTO at the main query depth, executable MySQL/MariaDB comments and stable lexical failures.

### X01 declared commands, storage and parts

Implement the X01 declared nonreturning DML, storage, literal and ordered-list roles in Design §6. Preserve the upstream generic query and storage source denominators. Keep unsupported command kinds and unverified options visible in each source row. Distinguish fixed literal-only text from active template markers, including PostgreSQL's JSON question-mark operator. Verify immediate empty children between rendering siblings and collections containing only immediate empty children. Verify nested list order, repeated occurrences, a typed scalar hole with a known descriptor and an unknown text result without one.

### A02 integer value carriers

Publish the complete eighteen pinned A02 inline/val/value declarations for primitive and boxed signed byte, UByte, UShort, UInteger and BigInteger. Test the exact closed CLR and SQL identities from the Design section A02 integer value carriers before publishing per-signature bindings.

### E13 MariaDB aggregate integrity

Keep ordinary SQL/JSON values and positional nested collections on their own
result contracts. Implement the E13 single-command guard in Design
`precompile-coverage.md` §6.2 only for a proved effective input. Record the exact
availability for default/explicit NULL, omitted NULL, DISTINCT, ordering, filter
and query-source forms. Return SQL NULL for an empty aggregate and `[]` for an
empty query constructor. A subquery proved to yield at most one row can use
`JSON_ARRAY` directly. Compile-time and Fluent construction use the same gate. Preserve SQL input collation, equality,
chosen DISTINCT representative and ordering. Track the zero-row versus one-NULL
case. Admit object aggregation only where result width is proven through every
physical use; otherwise reject the variant before rendering.

### Q03 PostgreSQL tuple identifiers

Implement the qualified PostgreSQL heap locator and its immutable relation getter/replacement. Resolve lexical aliases and relation scope, validate explicit heap/table evidence and retain the exact result descriptor. Test genuine PostgreSQL 18 ctid, SQLite rowid/_rowid_ with complete lexical/source and spelling-specific shadowing evidence, including a competing explicitly named _rowid_ in a second joined table, declared PostgreSQL oid and unsupported profiles. Separate parser/rendering proofs from binary codec admission.

### A02 parameter value inspection and forced rendering

Follow Design A02 parameter value inspection and forced rendering. Keep the two host raw-value getters as non-language. Preserve the five available upstream rendering-policy signatures as unsupported-mode with their individual source evidence and a02.parameter-render-mode or a02.subtree-render-mode. Preserve frozen named, indexed and repeated slots through field, predicate and nested-query composition. Do not synthesize a public CLR or SQL operation for these five declarations.

### E13 SQLite session-dependent temporal input

Classify temporal E13 inputs by selected value and logical result type. An explicit numeric offset determines a UTC instant, while an unzoned spelling can be independent for a local timestamp and session-dependent for an instant. Preserve path, wrapper, outcomes and checked carrier failures for each admitted variant. [Design §6.2](https://github.com/IzuSharp/Korda-Design/blob/0fc2e7b09fb9d641c9a2fd8a32890f9a05f3122d/docs/korda-orm/precompile-coverage.md#e13-sqlite-sqljson-temporal-results-and-session-context)

### E13 MySQL-family temporal input and session context

Classify temporal input by receiver, target and selected value. Determine separately whether date order, source zone rules or an existing transaction’s start time affects the value or its validity. Preserve independently provable TIME and explicit-offset instants. Carry unresolved stored documents and paths in the generic inventory. [Design §6.2](https://github.com/IzuSharp/Korda-Design/blob/6174692765ac1cc76a59c2b5c4797cc512617d8a/docs/korda-orm/precompile-coverage.md#e13-mysql-and-mariadb-sqljson-temporal-results-and-session-context)

### E13 elapsed interval input style

Distinguish style-independent elapsed intervals from a selected spelling that needs the absent reference interval input style. Verify invalid input, checked transport and lazy outcome defaults independently. [Design interval input style](https://github.com/IzuSharp/Korda-Design/blob/704f2ad1630105757680141fae56af1d4d56fdd9/docs/korda-orm/precompile-coverage.md#e13-sqljson-elapsed-interval-results-and-input-style)
