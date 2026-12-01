# ORM-PRECOMPILE-FRONTEND — bind the complete SQL DSL to shared semantics

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and inputs

Implement the compile-time frontend in the immutable Design revision selected by
`../implementation-graph.json`, contracts **0.4**, ORM-C07/ORM-C08,
`compile-time-design.md`, `compile-time-sources.md` and `precompile-coverage.md`.
Preserve ORM-C01–ORM-C06. This packet fixes analysis and lowering; it does not
authorize a product change or reopen the selected runtime, query API or compiler
route.

The default route is an independent `net11.0` build host using Roslyn to bind the
original C# and replace an approved complete query before final compilation.
This task produces the exact ORM-C07 plan consumed by ORM-PRECOMPILE-EMIT. It does
not rewrite user files, emit Dapper factories, run an application, build a second
SQL renderer or introduce LINQ expression translation.

The final coverage target is the complete reviewed jOOQ SQL capability inventory,
subject to the documented source-license and dialect boundaries. Do not implement
a SELECT-name switch and declare the frontend complete. Fixed structure, finite
variants and the explicit runtime route are distinct outputs. A collection can
retain fixed shape only through its declared supported single-parameter transport
or finite arity specialization. SQL language complexity is not a reason to select runtime AST
construction when its structure and supported dialect behavior are known.

Start after `ORM-FOUNDATION`. Acceptance requires `ORM-TYPES`, `ORM-QUERY`,
`ORM-EXPRESSIONS`, `ORM-DML`, `ORM-RELATIONAL`, `ORM-SCHEMA`, `ORM-RENDER` and
`ORM-PRECOMPILE-COVERAGE`. Start from the fixed shared declarations and synthetic
catalog/schema fixtures without waiting for every behavioral module. The final
coverage and integration gates exercise real family adapters; fixture adapters
cannot count as implemented SQL support.

## Source inheritance and owned files

Use EF Core 11.0.0 at `9e685c7a52d1a344d133a3d370e458db97417b3f` for
`QueryLocator`, the symbol/data-flow portions of `CSharpToLinqTranslator` and the
state/extraction-plan algorithm of `ExpressionTreeFuncletizer`. Use Roslyn at
`e0bd2197e4b99450c257606527b04d451ae92293` for the reviewed SDK semantics. The exact
reuse classifications, paths, licenses and deliberately excluded EF coupling are
in `compile-time-sources.md`; preserve those records when adapting actual source.
ASP.NET RDG supplies verified operation matching and fail-closed model extraction;
ComputeSharp supplies the known-operation adapter organization. Neither supplies
Korda's SQL semantics or an existing whole-C# query rewrite implementation.

| Owned path | Required implementation |
| --- | --- |
| `src/Orm/Compiler/Analysis/QueryLocator.cs` | Terminal candidate filtering, real operation binding and source-local candidate inventory |
| `Analysis/KnownMethodMatcher.cs` | Exact catalog symbol identity, extension normalization and constructed generic arguments |
| `Analysis/InvocationGraphBuilder.cs` | Receiver and nested domain-argument traversal with source occurrence identity |
| `Analysis/StaticStructureClassifier.cs` | Static/finitely variable/fragment/runtime classification from catalog operand roles |
| `Analysis/RuntimeValuePlanner.cs` | Original runtime expressions, bound conversions, typed capture occurrences and their order |
| `Analysis/ExplicitParameterPlanner.cs` | Original Param/ListParam and ParameterValues origins, frozen-token reads, retained list shapes and exact source binding boundaries |
| `Analysis/OperationBoundaryPlanner.cs` | Guards, snapshots, schema initialization and ownership events at original operation boundaries |
| `Analysis/ContextEligibility.cs` | Allowed surrounding C# contexts, caller information, quoted contexts and escape checks |
| `Analysis/ConstantReader.cs` | Roslyn compiler constants and declarative metadata only; no expression evaluator |
| `src/Orm/Compiler/Metadata/SchemaSymbolResolver.cs` | Generated schema/member identity and fingerprint verification |
| `Metadata/CompiledSchemaReader.cs` | Exact assembly-attribute protocol, chunk/hash/schema validation and referenced schema inventory |
| `Metadata/ClrIdentityBuilder.cs` | Roslyn type symbol to the exact portable CLR identity in ORM-C07 |
| `Metadata/ProfileResolver.cs` | Automatic provider/schema/session candidate discovery, advanced explicit selection, pure rules and capability evidence |
| `src/Orm/Compiler/Lowering/SemanticLowerer.cs` | Catalog operation to the common non-generic `SqlSemanticBuilder` entry |
| `Lowering/SemanticBuildContext.cs` | Query-local relation/alias/scope identities; no application values |
| `Lowering/ParameterOccurrencePlanner.cs` | Link evaluation captures to final renderer occurrences without changing evaluation order |
| `Lowering/TemplateCompiler.cs` | Shared validation/lowering/render call and atomic result-plan assembly |
| `Analysis/AnalysisDiagnostics.cs` | Exact ORM-C08 diagnostic descriptors and original source locations |
| `tests/Orm/Precompile/Frontend/` | Source/operation/semantic fixtures, `verify.py` and the frontend test project |

All paths beneath the three compiler subdirectories are task-owned. Foundation
owns the compiler project file and shared ORM-C07 records. The coverage task owns
the central capability/catalog specification and completeness checker; each SQL
family owns its operation adapters. ORM-PRECOMPILE-EMIT owns
`Compiler/Emission/**` and `Compiler/Rewrite/**`. ORM-PRECOMPILE-BUILD owns process,
manifest, build staging and file replacement. Do not introduce a second local
definition of a shared plan, descriptor, diagnostic code or SQL node.

## Entry and exit contract

Consume the ORM-C07 analysis input supplied by the build host. It contains the
original Roslyn compilation, the already generated physical schema declarations,
verified schema metadata, private provider profile catalogues, optional explicit
profile selection, operation catalog and
compiler options. Original source, file/span identity, `Compilation` and
`SemanticModel` remain build-only objects; no Roslyn object is serialized into
application code or stored in a pure runtime contract.

Return one source-located result per candidate: the complete immutable approved
`CompiledSitePlan`, an explicitly classified runtime route, or diagnostics.
Use ORM-C07's `QuerySite`, `BoundOperation`, `CaptureSlot`, `ExplicitParameterInput`,
`BindingBoundaryPlan`, `OccurrenceTokenBinding`, `EvaluationStep`,
`EvaluationGroup`, `GroupResult` and `VariantPlan` records. They retain original source identity, bound query/result
type, semantic root, ordered evaluation/operation-boundary events, typed capture
slots, rendered alternatives, physical occurrence mapping and mapping identity
required by the emitter. Use the exact fields and enum cases in ORM-C07; this
packet does not define a parallel wire format.

No approved result may be partially valid. If an unknown child, unsupported
conversion/context, missing codec/schema fact or invalid dialect lowering is
found, stop that candidate before emitting a template or marking it compiled.
Continue independent candidates to report all useful source diagnostics. Follow
the explicit strict/compatible severity rules; never downgrade a strict build
error into successful runtime fallback.

## Ordered implementation

### 1. Bind known operations without invoking code

1. Resolve required Korda catalog symbols once for the compilation. Use an
   inexpensive syntax-name candidate filter, then `SemanticModel.GetOperation`.
   Accept only an `IInvocationOperation` whose actual method matches the catalog.
   An unrelated `Where`, `Select` or `ToListAsync` is not an ORM query.
2. Normalize a reduced extension to its registered original definition while
   retaining the constructed type arguments and receiver operation. Static
   extension spelling and reduced spelling must produce the same SQL operation.
   Match containing assembly identity, metadata type, method arity, parameter
   types/ref kinds and catalog version, not display text alone.
3. Bind generic/overloaded methods through Roslyn's chosen symbol. Do not resolve
   them again using method names, runtime reflection or CLR generic synthesis.
   Verify every syntax tree and semantic model belong to this compilation.
4. Follow the receiver and all arguments tagged as domain structure by the
   catalog. Include nested comparisons/functions, projections, CASE, windows,
   subqueries, CTEs, joins, set operations and mutation value expressions. Keep
   each source occurrence distinct even if its semantic SQL subtree is equal.
5. If a domain value escapes to an unknown method, property, callback or mutable
   collection, apply the exact supported-data-flow rule from ORM-C07. Do not
   execute that code at build time. Record the first unsupported source construct
   and the reason the whole query cannot use the requested route.

For PCF-17 fixed-degree M05 RETURNING, first bind the exact overload, then use
each proved receiver variant's shared insert/update/delete root to select its
reviewed operation and availability. Exercise reduced and named static calls,
an upcast with a known origin and an opaque mutation parameter (ORMPC003).
A legal fixed-degree overload without a MethodBinding row follows ORMPC002.
An existing row missing any receiver entry fails catalogue load with ORMPC026.
A required unsupported target follows ORMPC009. An opportunistic candidate records its
own rejection. Preserve the source evaluation order and result-column degree.

### 2. Resolve portable schema and type facts

6. Resolve generated table/field/alias members through their declarative stable
   identity and schema fingerprint. Validate the symbol's declared type and
   owning schema version against the metadata. A user getter returning
   `Field<T>` or `Table` is not declarative metadata merely because its return
   type resembles a generated member.
   For referenced models, consume the exact CompiledSchemaAttribute protocol in
   Design section 4.5 through `IAssemblySymbol.GetAttributes`; no original JSON
   AdditionalFile is required in the consumer. Match the selected Contracts
   attribute symbol, validate all chunks and canonical bytes through the shared
   schema codec, and reconstruct expected members with SchemaIdentifierMap and
   the common binding resolver. Group by defining assembly plus SchemaId and
   preserve aliases. Reject missing/duplicate/inconsistent chunks, stale hashes,
   unsupported schema versions or mismatched emitted signatures. An assembly's
   attribute metadata is an explicit generated-member contract, not evidence that
   an arbitrary getter body is pure. Record the resolved schema/member-map hashes
   in the result inventory; the initial input already covers reference-DLL bytes.
7. Convert Roslyn type symbols to the exact ORM-C07 portable CLR identity.
   Preserve assembly identity, metadata names, nesting, constructed arguments,
   arrays/nullable representations and required type-shape flags. Apply the
   frozen type-keyed platform alias catalog from Design section 3; do not collapse
   every type in a platform assembly. Flatten nested generic arguments from
   outermost to innermost, including an inner type with no own type parameters.
   Normalize tuple/native-integer aliases to their actual CLR definitions while
   retaining SQL nullability separately. Never use
   `typeof(object)` as a stand-in for an unavailable source-defined type.
8. Create the one shared `SqlTypeDescriptor` through its compiler factory
   `FromMetadata(SqlTypeId, ClrTypeIdentity, SqlNullability, TypeFacets)`;
   preserve every facet, including Domain and ElementType. The runtime `Type`
   payload is absent; all common semantic equality/classification
   uses the portable CLR identity plus `SqlTypeId` and facets. No frontend,
   semantic validation or rendering code may read the runtime-only `ClrType`
   accessor for this descriptor.
9. Use the common non-generic `SqlSemanticBuilder` factories. Public runtime
   Fluent wrappers use those same factories. Do not instantiate
   `Field<unavailable-user-type>`, load an application assembly, use
   `MetadataLoadContext`, compile a fake user assembly or execute schema static
   constructors to create a compiler-side AST.
10. Read C# constants only through Roslyn constant facts and catalog-declared
    static structure. A `static readonly` field, property or apparently pure
    helper call is not a C# constant. SQL type/converter declarations use their
    metadata protocol; snapshot delegates remain runtime actions.
    Resolve profiles using Design section 6's candidate hierarchy: authoritative
    explicit selection when present, verified schema metadata, exact Session/provider
    symbols, then versioned catalogues supplied by installed Korda provider products.
    Never infer a real server version from a package, variable name or connection
    string. Reference metadata describes possible templates; actual Session identity
    chooses at runtime. Validate complete candidate settings using the same pure
    dialect rules. Multiple candidates are bounded/deduplicated by exact identity.
    Omit opportunistically incompatible candidates with a reason; an explicitly
    required or proved unsupported target still fails ORMPC009. No candidate is
    ORMPC027 under Auto/Require policy, not mandatory user configuration. Malformed
    authoritative inputs remain ORMPC006/007. Preserve candidate identity, origin,
    rejected-capability reason and replay proof in the plan/InputHash.

### 3. Plan the original runtime evaluations

11. Traverse each invocation's receiver before its `Arguments`. Roslyn specifies
    that `IInvocationOperation.Arguments` is in evaluation order. Save
    `IArgumentOperation.Parameter.Ordinal` separately for operand/layout
    assignment; never sort the event sequence by that ordinal.
12. Keep each runtime scalar expression as one opaque C# evaluation unit unless
    the contract explicitly authorizes further lowering. For example,
    `enabled ? ReadA() : ReadB()` stays conditional; it is not two captures.
    Preserve its source scope, target type, checked context and bound conversion.
    Obtain the complete original `ArgumentSyntax.Expression` whose span contains
    the bound argument syntax, rather than copying a narrower operation syntax
    that can omit an enclosing `checked(...)`. A source argument with an implicit
    conversion can report `IsImplicit`; skip only actual defaulted/synthesized
    inputs identified by `ArgumentKind` and source mapping, not that flag alone.
    Expanded params is a specific exception to one-argument/one-source-expression:
    `ArgumentKind.ParamArray` represents one compiler-synthesized aggregate whose
    `IArrayInitializerOperation.ElementValues` correspond to the original source
    arguments. Bind each element's conversion/source ArgumentSyntax in evaluation
    order, retaining the common destination parameter ordinal and element index.
    A zero-element expansion is an empty aggregate, not an omitted default.
    `ParamCollection` similarly exposes `ICollectionExpressionOperation.Elements`,
    but this version keeps its whole expression and ConstructArguments,
    constructor/builder invocation and spreads. Only catalog-approved
    compiler-expanded T[] aggregates with proven construction/capture semantics
    may be elided. An unknown construction or arity follows the defined Dynamic
    policy. Explicit array/collection arguments remain original single expressions;
    their elements are not invented independent captures.
13. Read C# conversions from `IConversionOperation` within `Argument.Value` and
    `SemanticModel.GetConversion` as required. Preserve the chosen
    `OperatorMethod`, conversion kind, `IsChecked`, nullable type and parameter
    ref kind. `IArgumentOperation.InConversion`/`OutConversion` are documented
    primarily for Visual Basic reference arguments and cannot prove the absence
    of a C# implicit/user conversion.
14. Assign one capture per original value observation. Two `Next()` invocations,
    two property reads or reads separated by a mutating call remain independent.
    Do not inherit EF's equality-based expression-fragment deduplication.
    SQL occurrences may share an already captured value only according to the
    explicit slot-identity contract, not a heuristic based on source text.
15. After the arguments of each DSL operation, schedule that operation's
    runtime-dependent validations and snapshots immediately. A throwing
    `SqlType<T>.Snapshot` must stop evaluation before a later `Limit(MarkB())`,
    session getter or cancellation-token getter would run. Preserve collection
    enumeration/copy count and the original snapshot source.
16. Move only checks whose inputs are completely static into build-time
    validation. The removal of AST allocation is permitted; moving a
    value-dependent error or callback invocation is not. Do not perform all
    scalar reads first and run all snapshots/guards in a later aggregate helper.
    In a single variadic value call, all original argument/element evaluations and
    conversions precede that method's first capture/guard. For
    `Values(MarkA(), MarkB())`, do not snapshot A before MarkB if the original
    Values method snapshots only after receiving the completed params aggregate.
    Nested DSL calls inside those arguments retain their own earlier boundaries.
    Encode this with ORM-C07 EvaluationGroup/GroupResult rather than a flat helper
    argument list. Derive a group from each original invocation that performs
    captures/guards after receiving multiple runtime arguments, including ordinary
    Between(lower, upper) and expanded In(a, b). Its input sequence comes from the
    bound receiver/Arguments and each proven params element in evaluation order;
    destination parameter ordinals/element indices remain separate mapping facts.
    Its post-input event sequence comes from that method's EvaluationRecipeId.
    Map every produced CaptureSlot to the group's typed result component and
    preserve original source/conversion/checked facts on each input. Nested groups
    remain nested at their original argument position, so an inner operation's
    capture completes before the outer call evaluates its next argument.
    The emitter generates one direct typed helper taking those already evaluated
    inputs, executes the recorded capture/guard sequence in its body and returns
    the declared readonly token struct. No delegate, object array, runtime plan
    interpreter or partially captured source argument is introduced. Thus the
    plan never asks emission to turn In(ReadA(), ReadB()) into
    Entry(Capture(ReadA()), Capture(ReadB())).
17. Record a generated-schema initialization barrier where required by the
    contract. The build host never executes it. The emitter preserves the first
    relevant runtime initialization before subsequent user evaluations; static
    metadata initialization is reported separately from per-query AST work.
18. Preserve terminal session/transaction/options/token evaluation order and
    once-only semantics. Named terminal arguments can appear in an order
    different from parameter declaration order. A canceled token does not allow
    the compiler to skip user evaluation that the original API performs first.

### 3.1 Preserve explicit parameter binding

Implement compile-time-design sections 4.2 and 5.4 exactly. A fixed-shape query
using an opaque ParameterValues input remains eligible for compilation. It does
not become Dynamic merely because the source supplies explicit Param values.

1. Separate new CaptureSlot events from ExplicitParameterInput records. Retain
   the exact original Param/ListParam handle and ParameterValues expression,
   source span and evaluation-step identity; never invent a raw value expression
   or read a private cell in generated consumer code. Known descriptors and
   actual source identity/alias proofs remain required.
2. Create a BindingBoundaryPlan for each original Bind/RenderAndBind or existing
   terminal-internal binding. Preserve all receiver/argument evaluations and
   conversions before that original method entry. BindingStartStepOrdinal is
   after those inputs, not before later session/token expressions by convenience.
   Preserve original optional-null explicitValues semantics without broadening
   the nonoptional Bind(values) contract.
3. Give every required expanded list a ListShape input even if its fixed Count is
   zero or SQL lowering removes all its occurrences. Per variant/profile,
   ListShapeInputIds follow template.ListParameters order. The generated helper
   uses ValidateCapturedList(originalHandle, shape) before occurrence validation;
   shape.Slot is template-local, while lookup uses the original handle.Id.
4. Map each scalar/list element through GetCaptured/GetCapturedElement to its
   ResultTokenOrdinal, then to fixed physical occurrences. These APIs return
   opaque frozen tokens and never resnapshot or re-enumerate values. Extract a
   token on its first occurrence and immediately apply ParameterCapture.Validate
   for that occurrence; subsequent uses reuse the token and retain their own
   Constraint. Direct window-offset parameters can be NonNegativeInt64; SQL
   arithmetic child parameters stay None. Do not reorder a later missing value
   ahead of an earlier occurrence constraint failure.
5. Record RequiresValidationMarker for a zero-token explicit binding. Its private
   BindingValidated_<BoundaryId> flag is set only after list/type/constraint
   validation succeeds. The generated CompiledArgumentValidator rejects default
   Args; an ordinary zero-parameter query without explicit binding needs no flag.
   The terminal runs its pure validator after ordinary session/cancellation and
   profile checks, before writer/mapper preparation. An earlier explicit binding
   remains earlier and can repeat only pure checks, never snapshots.
6. Prove the full BoundCommand/BoundMutation single-use region and retain its
   InvocationOriginId. Escaping, inspected, possibly multiply consumed or unknown
   aliases receive ORMPC003 under the existing Auto/Require policy, preserving
   the original runtime invocation ownership. Never generate fresh invocations
   for multiple uses of one bound command. Separate Bind calls on a reusable
   template are separate origins. Source ParameterValues lookup is permitted for
   this explicit route; direct capture and later factory paths retain direct
   typed fields and no runtime AST/render/layout/remapping mechanism.

### 4. Classify structure and lower through the common SQL implementation

19. Apply the operation catalog's operand roles. Static identifiers, field sets,
    SQL operators, result degree and profile decisions produce shared nodes;
    runtime values produce typed slots; finite shape inputs produce the bounded
    alternatives permitted by ORM-C07. A runtime collection preserves fixed SQL
    only where its declared native array/JSON/table-valued transport supports the
    exact semantics, or an explicit finite arity set covers it. Unbounded textual
    placeholder expansion uses the reported runtime route; no automatic transport
    substitution or generated-fragment engine is introduced by this task.
20. Account for the whole alternative product before emission using the fixed
    contract budget. Report the actual branching sources. Do not enumerate an
    unbounded set, silently truncate alternatives or relabel an over-budget
    query as fixed SQL. Runtime scalar NULL does not by itself import EF's
    null-compensation expansion into SQL-first equality.
21. Lower every known semantic operation using the shared catalog builder and
    pass the result through the existing renderer's fixed pass order: descriptor
    and scope validation, semantic validation, pure nested lowering, dialect
    lowering, revalidation, SQL/occurrence/result traversal and final freeze.
    Do not assemble SQL with a frontend string switch.
22. Preserve relation identity and alias scope independently of source spelling.
    Repeated table references, derived tables, CTE references and correlated
    subqueries must have the same scoping behavior as the runtime frontend.
    Compiler-generated identities are deterministic within the plan and do not
    embed process-specific `SlotId`/`RelationId` allocation in fingerprints.
23. Link each final physical parameter occurrence back to its logical typed
    capture or ExplicitParameterInput token using the shared renderer output and
    OccurrenceTokenBinding. Preserve the separate required ListParameters array
    even when a lowering removes its occurrences. A dialect may duplicate a logical
    parameter in emitted SQL; this duplicates binding occurrences, not C# value
    evaluation or snapshotting. Keep provider placeholder numbering exact.
24. Verify all declared profiles. Unsupported SQL is a dialect capability
    diagnostic with the specific operation and profile; the frontend must not
    guess a dialect, execute a hidden setup statement or use a nearby version.
    Profile selection and mismatch behavior follow ORM-C07/ORM-C08.

### 5. Implement the fixed finite-structure subset

The finite route admits exactly these two construction forms; it does not
authorize arbitrary C# partial evaluation:

- An outermost conditional or switch expression/statement whose selected branch
  contains a complete statically shaped query. Preserve the original selector and
  branch evaluation. Each admitted branch is analyzed as its own static graph.
- A single-method, contiguous, single-entry region with one terminal query use.
  The query local has one initial definition and is rebound only through known
  immutable DSL operations. Finite `if`/`switch` branches are allowed. The query
  local must not escape, enter a loop, cross `try`/`catch`/`finally`, `goto`, a
  `ref`/`out` alias or an unknown helper/callback. Reassignment means a new SSA
  definition, not mutation of an earlier SQL root.

Build Roslyn's `ControlFlowGraph` for the containing body and identify the exact
eligible region. Use its predecessor/successor and reachable-block facts to prove
single entry, one terminal, definite initialization and permitted merges. Retain
every query-local definition's corresponding immutable semantic root and original
evaluation events. Reject an unproved escape/control-flow edge under the precise
runtime/strict diagnostic policy; never execute the CFG in the compiler process
to obtain runtime values.

Lower the eligible source region to typed capture temporaries and structural
selector state. Values, conversions, snapshots and guards remain at their original
statement and branch positions. A later reassignment that makes an earlier
capture unused by the final SQL does **not** remove that earlier value evaluation
or its exceptions. `VariantPlan.used capture ordinals` controls binding only; it
does not authorize dead-code elimination of original runtime effects.

Deduplicate reusable semantic structure, then calculate a conservative alternative
product before expanding. The default maximum is **32 variants per site**, with
an explicitly configured range **1–1024**; total rendered SQL defaults to **4 MiB**
and cannot exceed the configured maximum of **64 MiB**. Use the exact ORM-C08
property names. Check bounded arithmetic before materializing combinations and
count reachable alternatives; do not allocate an enormous cross product and only
then count it. An over-budget result records the responsible selectors and the
precise route/diagnostic, rather than silently dropping branches.

SQL template sharing and executable-variant equality are different checks. Equal
SQL can reuse `TemplateId`, but a variant key also includes its capture-ordinal
mapping, result/profile identity and control-flow obligations. For example,
different branches may supply `ReadA()` or `ReadB()` to equal `Age >= @p0` SQL.
Retain their distinct mappings unless emission explicitly creates a correctly
typed phi assignment at the original branch merge. A node hash alone cannot
prove the two evaluation plans interchangeable.

### 6. Produce a reviewable plan for the emitter

25. Resolve row/result shape from declared DTO/record/projection symbols and
    catalog semantics. Preserve exact CLR types, nullability and conversion IDs.
    Mapping is generated later by the existing normal mapper generator; the
    frontend does not reflect DTO members at runtime or demand a generated
    registrar be present in its original analysis compilation.
26. Inspect surrounding C# context before approving a replacement. Preserve
    implicit caller-information arguments from the original bound operations;
    `CallerArgumentExpression` on an ancestor can observe changed query text.
    Record the original literal or reject the context under the contract. A
    source-map line directive alone does not solve this case.
27. Detect quoted expression trees, unsupported ref lifetimes, unknown callbacks,
    aliasing/escapes and third-party-generator-only symbols. Emit the exact
    contract diagnostic and route classification. Do not turn any of these into
    a limitation on the associated SQL node family.
28. Return the full plan and deterministic diagnostics. No generated template is
    approved until every evaluation/guard/source context and required dialect
    alternative is accounted for. The emitter must rebind its transformed
    compilation and compare the retained expression symbols/conversions against
    this plan before the build publishes replacement inputs.

## Diagnostic assignment

Use the shared descriptors and Auto/Require policy in ORM-C08. The frontend
selects these codes; it does not define another severity system or silently
translate internal failures into dynamic queries.

| Condition | Required code |
| --- | --- |
| Catalog/tool/shared-semantic identity mismatch | ORMPC001 |
| Missing legal-operation binding / ambiguous or wrong binding | ORMPC002 Auto miss + internal coverage failure / ORMPC026 fatal |
| Escaped/mutated/unproved query region, loop or disallowed control flow | ORMPC003 |
| Structural input is not constant/verified metadata | ORMPC004 |
| Unsupported C# conversion/context/ref lifetime | ORMPC005 |
| Invalid mode/profile/opt-out/budget configuration | ORMPC006 |
| Missing/stale/contradictory schema metadata | ORMPC007 |
| SQL type/scope/degree/cardinality validation failure | ORMPC008 |
| Declared profile has no valid lowering | ORMPC009 |
| Variant/SQL-byte budget exceeded | ORMPC010 |
| Unbounded textual list/VALUES arity | ORMPC011 |
| Original capture/guard/snapshot/initialization point cannot be preserved | ORMPC012 |
| Caller information/quoted expression/source mapping cannot be preserved | ORMPC013 |
| Invalid closed mapping/writer contract | ORMPC014 |
| Unrepresentable or inconsistent portable CLR identity | ORMPC015 |
| Unavailable third-party-generated input or cross-assembly fragment contract | ORMPC016 |
| Overlapping query regions lack one verified replacement | ORMPC020 |
| Catalog completeness or compile/runtime semantic parity defect | ORMPC021 |
| Duplicate physical/incremental or same-assembly schema output owner | ORMPC024 |
| Internal invariant failure | ORMPC025 |

Every diagnostic points to the first responsible original syntax or schema
reference, carries a deterministic safe reason and records its classification in
the result manifest. Missing bindings, stale schema and dialect rejection are
errors under enabled modes; they are not intentional dynamic C#.

## Mandatory fixtures

Each fixture supplies source, schema/catalog/profile inputs and expected plan or
diagnostics. Behavioral traces compare an actual runtime DSL invocation with the
transformed invocation once the emitter is integrated. A string snapshot alone
does not prove evaluation behavior.

| ID | Input | Required result |
| --- | --- | --- |
| PCF-01 | Fixed SELECT with `Ge(age)`, ordering and a concrete DTO | Shared renderer produces fixed SQL/layout; age is a typed runtime capture |
| PCF-02 | Unrelated methods named Select/Where/ToListAsync | No Korda candidate or replacement |
| PCF-03 | Reduced and static extension spellings plus overloaded/generic methods | Same registered semantic operation; exact selected type arguments retained |
| PCF-04 | Named arguments `b: MarkB(), a: MarkA()` | Event order B then A; destination ordinals remain 1 then 0 |
| PCF-05 | User implicit conversion to the DSL value type | One runtime conversion; `OperatorMethod` preserved even when argument InConversion reports identity |
| PCF-06 | Checked numeric conversion that overflows | Same exception point; no later capture/session event |
| PCF-07 | Two `Next()` uses and one local read on either side of a mutation | Distinct captures in original order; no equality-based merge |
| PCF-08 | Throwing first snapshot followed by another fluent value and session getter | Later events absent; no SQL execution |
| PCF-09 | Mutable bytes/list changed by a later argument | Snapshot observes the original position; enumerate/copy exactly once |
| PCF-10 | Conditional scalar with a throwing unselected arm | Only selected arm evaluated; static SQL shape retained |
| PCF-11 | Nested Ge/And/Asc/Project/functions and subquery | Every domain invocation classified; no missed nested AST factory |
| PCF-12 | Generated schema initialization with an observable test barrier | Barrier at original boundary, once per initialization; build never executes it |
| PCF-13 | User property returning Table/Field with side effects | Not silently accepted as generated metadata |
| PCF-14 | Source-defined enum/domain/DTO absent from host CLR | Portable CLR identity resolves; no application assembly load or fake object type |
| PCF-15 | Source and metadata symbols with the same type name in different assemblies | Distinct identity or explicit ambiguity diagnostic |
| PCF-16 | Missing/changed schema fingerprint, unknown member or incompatible field type | Source-located schema diagnostic before rendering |
| PCF-17 | Static INSERT/UPDATE/DELETE with returning/result/no-result variants | Appropriate shared mutation plan, values and terminal semantics |
| PCF-18 | Static joins/grouping/having/aggregates plus correlated subquery/CTE | Shared scope/type checks and runtime-equivalent SQL/occurrences |
| PCF-19 | Windows, set operations, CASE/row predicates, advanced and nested values | Registered family route; completeness checked against the central inventory |
| PCF-20 | Every final renderer duplicates one logical parameter during lowering | Multiple physical bindings, one original capture/snapshot |
| PCF-21 | More than three nullable scalar values | No imported EF pregeneration limit; SQL-first NULL behavior |
| PCF-22 | Finite optional shape within and above the contract budget | Exact alternatives below budget; explicit over-budget classification above it |
| PCF-23 | Variable-cardinality collection with declared transport, finite arity, or unbounded textual expansion | Correct fixed/finite/runtime classification and once-only capture; no implicit semantic transport substitution |
| PCF-24 | Runtime unknown identifier/operator/query fragment | Explicit runtime or strict error with the first responsible source location |
| PCF-25 | Known SQL operation unsupported by one selected dialect/profile | Precise capability failure; no partially approved profile set |
| PCF-26 | CallerArgumentExpression and CallerLineNumber on enclosing calls | Original bound caller values retained or precise context diagnostic |
| PCF-27 | Quoted expression, ref/out flow, inaccessible helper boundary and unknown callback | Contracted supported handling or explicit context diagnostic; no silent rewrite |
| PCF-28 | SQL family adds a public overload without catalog classification | Completeness check fails before family acceptance |
| PCF-29 | Same source/metadata under shuffled input-file enumeration | Identical approved plan/template identities and diagnostic order |
| PCF-30 | One schema/profile/catalog change with unrelated queries present | Only actual dependent plans change; affected ones cannot reuse stale output |
| PCF-31 | Sync/async terminals with token/session getters and cancellation | Original order/count; correct terminal result type and cancellation flow |
| PCF-32 | Source requiring an unknown third-party generator's type | Named missing-input diagnostic; host does not run arbitrary generators or guess symbols |
| PCF-33 | Finite if/switch with a throwing value in the unselected query branch | Selector once; only selected branch values/guards run |
| PCF-34 | Query definition captures value, then later rebinding replaces the query | Old capture and snapshot still occur once; final binder excludes unused value |
| PCF-35 | Side-effectful selectors across two sequential permitted conditionals | Each selector evaluated once at its original position, before its branch values |
| PCF-36 | Finite alternatives at 32, above 32, configured bound and byte cap | Correct admission/rejection without materializing an over-budget product; no integer overflow |
| PCF-37 | Two branch roots render equal SQL but capture different typed origins | SQL may share TemplateId; mapping/phi chooses the selected branch's value correctly |
| PCF-38 | Query local escapes or crosses loop/try/goto/ref and a comparable valid region | Invalid region explicitly classified; valid SSA region precompiles without broadening support |
| PCF-39 | Expanded params containing checked/user-converted elements and zero arguments | Each source argument/element conversion retained in order; aggregate is not skipped as implicit/defaulted |
| PCF-40 | One variadic value operation whose first snapshot throws after later argument evaluation | Later arguments run before the method's first snapshot; following Fluent operations do not run |
| PCF-41 | Explicit array argument and params collection with constructor/builder/spread effects | Original expression/construction boundaries retained or exact dynamic-context diagnostic; no invented scalar expansion |
| PCF-42 | Nested generics, tuple/native-integer aliases, platform forwarded/internal/runtime-only types | Portable bytes match the common frozen catalog and runtime adapter; unsupported aliases cannot collide |
| PCF-43 | Metadata-only descriptor equality/hash/printing/with copy followed by shared validation/render | No runtime ClrType getter access; all TypeFacets and nullability survive |
| PCF-44 | Referenced models supplied only as metadata reference, with valid schema attribute chunks | Recover canonical schema/member map and precompile without loading the assembly or requiring its original AdditionalFile |
| PCF-45 | Missing/repeated/out-of-order/inconsistent chunks, malformed Unicode, stale hash or unsupported schema version | Out-of-order complete groups reconstruct deterministically; all malformed groups fail ORMPC007 before query approval |
| PCF-46 | Same schema namespace in different assemblies, aliases, and an unrelated same-named attribute | Assembly-scoped exact symbol mapping; unrelated attribute ignored; no namespace-only collision/merge |
| PCF-47 | Correct schema payload but wrong Tables/column/As signature or an unmarked user getter | Present mapped contract mismatch fails; unmarked getter is not trusted generated structure |
| PCF-48 | Between(ReadLower(), ReadUpper()) and expanded In(ReadA(), ReadB()) with a throwing first snapshot | Group inputs/conversions complete first; helper executes original capture sequence; later outer operations stay unexecuted |
| PCF-49 | Assembly/type/method ProfileNames inherit and override across PostgreSQL-only and SQLite-only sites in one application | Each site renders only its selected declared subset; policy resolution remains independent |
| PCF-50 | Duplicate/unknown/empty profile selection, invalid settings/version interval or unavailable schema inference | Malformed explicit declarations fail ORMPC006; ordinary inference miss is ORMPC027; no business factory runs |
| PCF-51 | Missing profile file with no enabled sites, one content-equal verified schema profile, or conflicting schemas | Follow the exact no-candidate/single-inference/error branches; never choose an installed provider heuristically |
| PCF-52 | Schema version token normalizes omitted patch or allowed suffix and lies in the declared family series | Inferred profile uses the canonical whole supported interval/placeholders and unchanged validated settings, equal to the ordinary runtime default profile |
| PCF-53 | Empty defaultProfiles with explicit inherited selections, then an unselected active site | Only fully selected sites compile; missing ordinary selection is ORMPC027 under Auto/Require policy |
| PCF-54 | Two same-named scalar Params with distinct source identities and opaque frozen ParameterValues | Fixed SQL compiles; lookup uses each original handle.Id, tokens map to template-local occurrences, and no snapshot runs again |
| PCF-55 | Fixed list arities zero/two, wrong count/type, and a lowering that removes occurrences | ListShape inputs survive; ValidateCapturedList checks missing/type/count before occurrences, including zero; no enumeration or snapshot repeats; zero-token Args require the successful binding marker |
| PCF-56 | Explicit Bind/RenderAndBind followed by observable session/token expressions; missing value or direct negative frame offset | Binding failure remains at the original source boundary and suppresses later terminal expressions; n+5 with n=-2 carries no child nonnegative constraint |
| PCF-57 | One proved bound invocation, two independent Bind calls, and escaped/possibly twice-consumed aliases | First cases retain correct independent ownership; unproved cases are ORMPC003 and preserve original single-consumption behavior rather than creating fresh invocations |
| PCF-58 | Terminal-internal pure constraint failure together with missing codec, plus an earlier explicit binding and a lazy stream | Plan requires pure CompiledArgumentValidator after session/cancel checks but before writer/mapper preparation; explicit binding stays earlier and streaming admission stays at first MoveNext |

## Local validation, integration and stop

Create `tests/Orm/Precompile/Frontend/verify.py` as the maintained entry point. It
builds the real frontend, runs the fixture suites, compares shared-runtime and
compiler lowering for the registered families/profiles, and reports each route
explicitly. The future authorized product commands are:

```bash
python3 tests/Orm/Precompile/Frontend/verify.py --suite binding
python3 tests/Orm/Precompile/Frontend/verify.py --suite evaluation
python3 tests/Orm/Precompile/Frontend/verify.py --suite semantics
python3 tests/Orm/Precompile/Frontend/verify.py --suite coverage
```

The first two suites can start from foundation fixtures; final `semantics` and
`coverage` acceptance use real SQL family/catalog/render implementations. The
emitter owns final transformed-source rebinding and generated execution, while
integration owns the native executable/real database matrix. Once integrated,
the evaluation suite must run original-versus-transformed event traces and fail
if original AST construction, traversal, layout analysis or SQL rendering occurs
on a fixed compiled path. Its dependency chain must contain no EF Runtime or
runtime Roslyn dependency.

Do not weaken a failed semantic trace, disable nullable/overflow checks or mark a
missing family supported to make the suite pass. Return a contradiction to the
contract owner with the precise bound operation and expected behavior. Acceptance
requires the approved plan format, complete family adapters, all specified
diagnostics and passing fixtures. Record the actual implementation commit and
limitations; stop without merging, publishing packages or authorizing another
product task.

## Fourth-round transparent-optimization implementation

Add `Analysis/OptimizationDisposition.cs` and `Analysis/CaptureReplayPlanner.cs`
under this task's existing ownership. The former distinguishes RuntimeDynamic,
RuntimeOptimizationMiss, RuntimeProfileUnknown and integrity errors. The latter
projects the already-proved EvaluationGroups/BindingBoundaries into the ORM-C07
CaptureReplayPlan consumed by Emit. Do not add another runtime AST or value model.

For each candidate, first verify exact symbol/catalogue cohort integrity. Zero
known bindings records ORMPC002 and preserves the whole original site in Auto;
multiple bindings or wrong signatures fail ORMPC026. Do not catch a lowerer's
exception as a miss. Next classify static structure, validate SQL semantics when
known, resolve candidate profiles and build bounded variants. Only after every
retained evaluation event has a typed frozen input may a profile-dispatch/replay
plan be admitted. Explicit Param handles and zero-list shapes retain their source
identity; generated normalized SlotIds are never used to rediscover source values.

A replay plan contains exact public-Fluent ReplayRecipeIds and frozen-value bridge calls, original
explicit binding boundaries, result mapping and variant identity. It contains no
user expression/getter/snapshot/delegate invocation. If an original capture or
validation event cannot be preserved, use ORMPC012 and retain the original entire
region. The runtime actual-profile decision must remain after the original
terminal receiver/arguments; do not evaluate a Session factory early.

Add these acceptance fixtures to the existing frontend verifier:

| ID | Input and required result |
| --- | --- |
| PCF-59 | Known legal runtime operation deliberately removed from binding table: Auto yields RuntimeOptimizationMiss with its exact method ID, Require/coverage fails; duplicate table row fails both |
| PCF-60 | One provider product, no profile file: its pure default catalogue produces candidates without executing connection/business code |
| PCF-61 | Two providers and an opaque Session: each compatible candidate is explicit; actual-profile miss has a frozen replay proof or whole-original fallback |
| PCF-62 | Unknown but valid runtime settings: no guessed static identity and no configuration-required build error |
| PCF-63 | Candidate rejects a feature but another target supports it: omit opportunistic template; explicit unsupported target remains ORMPC009 |
| PCF-64 | Snapshot/selector/terminal side effects around profile miss: one ordered capture graph and no callback in replay |
| PCF-65 | Missing/empty list and pure constraints: replay retains all original list-shape inputs and validation events |
| PCF-66 | First/FirstOrDefault/Single/SingleOrDefault plus Async: exact resolved terminal, cardinality and result-nullability metadata reach the matching compiled endpoint |
| PCF-67 | Bound query/mutation followed by AsCommand: a complete single-use region records command construction, immediate pure validation and the original render/bind profile; no Session evaluation is invented |
| PCF-68 | Escaped/reused bound AsCommand input: retain original ownership/transfer behavior rather than creating fresh compiled entries |

The existing command `python3 tests/Orm/Precompile/Frontend/verify.py` runs these
cases with synthetic contracts; final acceptance still requires the real shared
SQL modules/catalogue. Startup dependencies remain unchanged. An Auto compatibility
pass cannot satisfy the strict full-language coverage dependency or final stop gate.

ReplayRecipeId must bind an exact accessible public symbol. Use the five frozen
bridge signatures in Design section 6: FromCaptured, In, NotIn, Limit and Offset.
Pure-structure calls retain original semantics; no generated method calls internal
SqlSemanticBuilder or SqlNode. Retain schema handles at their original proved
barriers. Missing public recipe/handle proof keeps the whole original region and
fails any mandatory internal optimization coverage fixture.

AsCommand is a command-construction terminal, not a database dispatch. Its C07
record retains the source binding/profile boundary and exact row/no-row result
contract, and defers provider preparation to C09 entry preflight. Recognize it by
its exact symbol and preserve the complete single-use proof; method-name matching
or an inferred Session is insufficient. Raw command construction continues to use
the independent ordinary-generator parameter plan.

### A02 integer value carriers

Recognize only the exact constant BigInteger constructor/digit recipes and typed nullable NULL in the Design section A02 integer value carriers. Preserve dynamic ordinary bound inputs as source-ordered captures. Cover invalid and dynamic strict structural arguments.
