# ORM-PRECOMPILE-EMIT — emit typed plans and replace complete Fluent expressions

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed result and dependencies

Implement the graph-pinned Design `compile-time-design.md` sections 3–6,
`compile-time-sources.md`, `precompile-coverage.md` and ORM-C01–ORM-C09 version
0.4.0. Consume the exact CompiledSitePlan produced by ORM-PRECOMPILE-FRONTEND.
Generate SQL/typed capture/parameter/result wiring and intermediate C# replacements
that remove the complete approved query construction. The original application
source remains untouched. Do not change the selected Dapper.AOT runtime, implement
a query interpreter, or copy another SQL renderer into the emitter.

Start after ORM-FOUNDATION supplies the exact shared declarations and compiler
model fixtures. Acceptance requires ORM-PRECOMPILE-FRONTEND, ORM-TYPES,
ORM-RENDER, ORM-EXECUTION and ORM-GENERATOR. Build integration owns final Compile
item replacement and output transactions; this task returns generated documents
and a verified replacement plan. ORM-PRECOMPILE-VERIFY owns aggregate real native
database acceptance. Early compiler/generator tests use deterministic model
fixtures; those fixtures cannot count as implemented language-family coverage.

## Owned files and source inheritance

| Owned path | Required content |
| --- | --- |
| `src/Orm/Compiler/Emission/CompiledSiteEmitter.cs` | One complete emission per approved site; exact output model, no partial success |
| `Emission/ArgumentCarrierEmitter.cs` | Readonly Args structs with closed CapturedParameter<T> fields and no object array |
| `Emission/CaptureGroupEmitter.cs` | Typed helpers that evaluate all original call arguments before that method's ordered capture/guard recipe, returning one readonly token group |
| `Emission/StaticTemplateEmitter.cs` | SQL literals, profile/layout/constraint/list-shape/result metadata and exact FromCompiled calls |
| `Emission/ParameterFactoryEmitter.cs` | Derived CompiledArgumentFactory<TArgs>, closed writers, direct Validate/Add calls |
| `Emission/ExecutionEntryEmitter.cs` | Profile/variant selection and CompiledQuery/CompiledCommand calls |
| `Emission/TypeSyntaxEmitter.cs` | Fully qualified and correctly escaped closed C# types from symbols/identities |
| `Emission/GeneratedNameAllocator.cs` | Stable site/document/temporary names, collision checks, no current-directory identity |
| `src/Orm/Compiler/Rewrite/QueryExpressionRewriter.cs` | Replace complete proved expressions with typed entry calls |
| `Rewrite/BuildRegionRewriter.cs` | Accepted finite CFG region: captured locals, selectors, typed phi assignment and terminal dispatch |
| `Rewrite/EvaluationExpressionWriter.cs` | Original expression/conversion/checked context plus capture/guard/barrier placement |
| `Rewrite/CallerInfoPreserver.cs` | Preserve original compiler-bound implicit caller argument constants |
| `Rewrite/SourceMapWriter.cs` | Original source document mapping, line/nullable/pragma context and generated spans |
| `Rewrite/RewriteVerifier.cs` | Rebind complete replacement; compare original enclosing symbols/conversions and output diagnostics |
| `tests/Orm/Precompile/Emission/` | Executable compiler/output/ordering fixtures and `verify.py` |

Reuse Roslyn CSharpSyntaxRewriter, syntax factories, semantic binding and original
IOperation facts. EF's source supplies source-located code organization and
multi-operation analysis mechanisms; RDG supplies verified generated-location and
signature discipline; ComputeSharp supplies semantic known-method lowering. The
actual whole-expression C# replacement and SQL-specific binding are Korda-owned
adaptation, not a claim that one mature upstream already implements this exact
product. Retain source attribution and upstream tests as fixed in the Design map.

Do not edit Compiler/Analysis, Lowering, Metadata, host/input/output files or
provider codecs. Execution owns the public runtime infrastructure; Foundation owns
its initial declarations and compiler project/friend-assembly entries. Shared
changes require a coordinated contract patch rather than a private emitter shim.

## Exact generated runtime contract

Use the Design declarations without another spelling or overload family:

- Contracts `CapturedParameter<T>` and `ParameterCapture.Capture<T>` /
  NonNegativeInt32 and Validate<T>(in token,occurrence), with private T and an
  initialized flag; ParameterValues frozen-token/list-shape helpers from section5.4.
- Execution `PreparedParameterWriter<T>`,
  ProviderServices.PrepareWriter<T>(SqlType<T>),
  `CompiledArgumentValidator<TArgs>(in TArgs)`, `CompiledArgumentFactory<TArgs>`,
  `CompiledQuery<TArgs,TResult>` and
  `CompiledCommand<TArgs>`.
- Rendering `SqlTemplates.FromCompiled<T>(TemplateId,string,SqlProfile,
  ImmutableArray<ParameterOccurrence>,ImmutableArray<ListParameterShape>,
  ResultShape,string semanticVersion)` and
  FromCompiledCommand with the corresponding nonrow signature.

The generated code is ordinary consumer C#. It cannot call internal constructors,
read private captured values or rely on an InternalsVisibleTo wildcard. It creates
closed writers through ProviderServices and implements the public factory base's
Validate and protected Add(in ParameterTarget, in TArgs) methods. Its generated
constructor calls base(services). The base owns defensive command initialization
cleanup and forwards to unmodified Dapper.AOT 1.1.0. No original SqlMapper call is
emitted in the hope that another generator will intercept it.

One private generated Args struct contains one readonly CapturedParameter<T> field
per original capture occurrence. Two independent source reads are separate fields;
two physical SQL uses of one logical capture use one field. Capture ordinals are
source-evaluation order. Physical parameter ordinals are renderer order. The maps
are explicit and need not agree: a CTE can move SQL parameter occurrences ahead of
values evaluated earlier in the source. Terminal session/token arguments are
separate typed entry parameters, never SQL parameter fields.

For each immutable profile/variant plan, emit a static CompiledQuery or
CompiledCommand instance. Emit a static createFactory delegate with no captured
request state. The generated derived factory constructor prepares writers from the
provided ProviderServices. Its Validate and Add implementations consist of direct
typed calls in physical occurrence order; Add uses PreparedParameterWriter's
ParameterTarget overload. The Execution-owned internal BindTarget reuses that same
body for C09 batch entries, without a temporary command or moved parameters.
Each repeated occurrence creates its
own provider parameter. Factory state holds only immutable descriptors, occurrences
and prepared writers; it never holds Args, a command, a reader or an AST.

Generated static template initialization contains only fixed SQL and neutral
metadata with typeof(T) restored for runtime descriptors. It must not invoke a
user SqlType property, snapshot callback, business constructor or database. A
descriptor used solely to prepare a writer does not need a snapshot callback:
the already initialized capture token proves capture happened through the original
runtime type policy. Validate matches exact descriptor/closed T and preserves the
existing codec checks. Do not fabricate an identity snapshot for a custom type.

## Ordered emission and rewrite algorithm

### 1. Validate the incoming plan

1. Verify model/protocol version, original source checksum/span and one complete
   frontend success record. Reject missing descriptors, open types, unsupported
   profile cells, overlapping unowned sites or unresolved evaluation events.
2. Verify dense capture ordinals and all physical occurrence mappings. Every used
   slot has one initialized value on every path reaching its factory. A capture
   unused by the final SQL still retains its source evaluation/guard event.
3. Check result/mapping identity and complete physical/logical shape. Do not infer
   mapping from the first row or invent a new DTO constructor policy.
4. Verify the original enclosing context and caller information are available.
   Emission cannot repair a failed context proof by wrapping everything in a
   lambda or executing the original runtime chain.

### 2. Emit deterministic static code

5. Name generated documents/classes using the complete stable SiteId. A short
   human prefix is allowed, but collisions are checked against the full identity.
   A site rename changes SiteId; identical SQL can still retain TemplateId.
6. Emit fully qualified identifiers and escaped C# string literals. SQL is exactly
   the shared renderer's output; no emitter postprocessing changes quoting,
   whitespace-sensitive literals, placeholders or clause order.
7. Emit portable descriptor identity plus runtime typeof(T) declarations using
   the public SqlTypeDescriptor constructor. A writer's SqlType<T> is created by
   `SqlTypes.Define<T>(new SqlTypeDescriptor(..., typeof(T), ...))`, never the
   internal SqlType<T> constructor and never a fabricated identity snapshot.
   Assert the descriptor identity matches the frontend
   record during generation. Metadata-only descriptors never enter runtime code.
8. Emit static template metadata once, calling FromCompiled with semanticVersion
   `0.4.0`. A malformed generated template is a compiler/fixture failure; there is
   no failure-triggered retry. Normal declared profile miss is handled separately
   by the verified frozen-capture replay below.
9. Emit Args, factory and endpoint with exact generic closures. Use per-profile
   layout/writer instances even if an Args type is shared. Keep mapping and normal
   final-consumer registrar roots visible to the ordinary generator.
10. Emit direct typed factory calls. SQL rendering order determines physical
    parameters; source order determines when each captured token was created.
    The direct-capture Args path requires no ParameterValues dictionary, IParameterValueVisitor,
    expression tree or list of runtime AST operations in this path.

### 3. Preserve each expression's evaluation

11. Reuse the complete original ArgumentSyntax.Expression associated with the
    IArgumentOperation span. Preserve outer checked/unchecked syntax, explicit
    casts, await, conditional/coalescing/short-circuit structure and trivia that
    affects directives. Do not substitute a narrower operation.Syntax fragment.
12. Order generated entry arguments by the frontend's evaluation sequence, not
    source parameter ordinal. The entry signature is generated in that order;
    its body remaps values to semantic slots/session/token parameters without
    evaluating any original expression again.
13. Insert ParameterCapture at each original Fluent capture point. A one-value
    operation can use a direct helper expression. An operation such as
    Between(ReadLower(),ReadUpper()) or Values(ReadA(),ReadB()) first evaluates
    **all of that original method's raw arguments/conversions**, then performs
    its method-body capture/guard recipe. Emit CaptureGroup_<id> with typed raw
    arguments in source evaluation order; its body captures in the recipe's
    parameter/element order and returns one readonly GroupResult struct. Pass that
    group once to the enclosing generated entry, or store it in one typed local
    before reading fields. Do not call the helper twice to extract two tokens.
    Nested SQL calls complete their own groups before the outer call proceeds.
    Only proved built-in expanded arrays can have their private array allocation
    removed; arbitrary ParamCollection builder/spread/explicit enumerable
    observations cannot be omitted. No object[] or delegate group interpreter is
    permitted. Limit/Offset use NonNegativeInt32 with the original parameter name.
    Guards and snapshots occur at the original method-body boundary, neither
    before later arguments of that method nor after a later Fluent operation.
14. Keep implicit/user conversions through the original bound target type and
    exact typed helper parameter. An IsImplicit argument can still have explicit
    source and a user conversion; only actual defaulted arguments are omitted.
15. Preserve original generated-schema initialization by direct trusted static
    descriptor/field touch at its event point. Do not use reflection or
    RuntimeHelpers.RunClassConstructor per invocation. A user getter has no such
    removal privilege. Any custom policy read needed by Capture remains at its
    original position and is not moved into static plan initialization.
16. Keep receiver/session/token evaluations once and in source order, including
    named terminal arguments written token-before-session. Preserve null receiver
    and synchronous exception behavior through the common execution facade.
17. Materialize original compiler-bound caller arguments before rewriting an
    ancestor call when needed. Use original CallerArgumentExpression text and
    original member/file/line constants. If the changed context cannot preserve
    those bindings or an overload, issue ORMPC013/017 rather than guess.

### 4. Rewrite finite control flow without executing another branch

18. An outer whole-query conditional/switch becomes the same selector and one
    generated endpoint per branch. Selector evaluation is once; only the selected
    branch captures values. Terminal argument expressions remain after that
    branch's query-building events.
19. For the admitted source-local build region, replace query definitions with
    typed capture locals and direct metadata/guard events. Keep if/switch conditions
    and data statements at their original positions. Use explicit typed phi
    assignments at merge points; default tokens cannot reach a path that uses them.
20. Do not eliminate an overwritten Where/Limit capture. Its value expression,
    snapshot or guard can throw even when its slot is absent from the final layout.
    It may be emitted as a typed local/discard if no generated Args field uses it.
21. SQL template sharing and control-flow sharing are separate. ReadA/ReadB
    branches can share one SQL template but must preserve their selected capture
    source. Do not merge variants on SQL text alone.
22. Respect the frontend's checked pre-expansion variant limit and total SQL-byte
    limit. Do not quietly create an unbounded runtime template cache when a finite
    plan is too large.

### 5. Verify and return complete output

23. Apply replacements from the original syntax trees, resolving nested sites as
    one owned complete region. Never apply offsets computed after another edit.
    Preserve untouched source bytes/trivia where possible.
24. Produce original logical document/source mappings for replaced spans and
    separate generated documents for implementation code. Preserve active nullable,
    pragma-warning, conditional-compilation, unsafe and checked contexts. Do not
    rely on #line alone to repair changed caller-expression text or overloads.
25. Rebind the full transformed Compilation plus generated files. Compare affected
    enclosing bound method/type/conversion identities against the originals.
    Validate generated factory signatures and closed mapping roots. New errors or
    changed outer binding produce ORMPC017 and no successful rewrite result.
26. Return generated documents with relative names/checksums, covered original
    sources, source maps, SiteId/TemplateId/variant/profile records and diagnostics
    to Build. Build alone commits the output transaction and swaps Compile items.
    On failure, no partial generated source can be marked current.

## Concrete representative output shape

For a source query that captures Age, then Limit, then evaluates its session, the
emitted entry has typed parameters in that sequence. At the original source site,
each value remains inside its original capture helper; its expression is not
evaluated by the build host. The generated endpoint constructs Args from already
captured tokens, selects the statically emitted profile plan and calls its ToList.

Within the factory, source capture zero can legally bind SQL occurrence two; each
physical line names that explicit mapping. For example, occurrences
`[(slot1,0),(slot0,1),(slot1,2)]` generate Validate/Add calls over `args.C1`,
`args.C0`, `args.C1` in that order. The snapshot for C1 still ran once at its original
source event. No sorting of argument evaluation is permitted to simplify this code.

Result factories use the normal generated CompiledMapping<TResult>.Bind result.
Static SQL alone does not relax physical column order/aliases, strict NULL,
conversion IDs, optional-row presence or bounded nested JSON decoding. Empty
results retain Dapper's existing Tokenize boundary rather than claiming extra
empty-schema checks were executed.

## Required fixtures and exact observations

| Case | Input and expected result |
| --- | --- |
| EMIT-01 | Basic Select/From/Where/Project/OrderBy terminal: generated source compiles through only public infrastructure; no internal constructor access |
| EMIT-02 | Nested Ge/Eq/And/Asc calls: complete original construction absent from selected runtime IL; no terminal-only replacement |
| EMIT-03 | Two textual uses of one logical slot: one capture, two parameters and correct physical names/ordinals |
| EMIT-04 | Equal source text invoking Next twice: two evaluations/captures, never deduplicated |
| EMIT-05 | CTE values evaluated after outer values but rendered first: source trace unchanged, physical mapping follows SQL |
| EMIT-06 | Named terminal token before session: trace token,session; endpoint still receives the right values |
| EMIT-07 | User implicit conversion: exactly once and before the original capture guard |
| EMIT-08 | checked overflow: same OverflowException, no later capture/session evaluation |
| EMIT-09 | Throwing snapshot before later Limit: trace value,snapshot only; original exception preserved by BIND-005 |
| EMIT-10 | Required input/output NULL and missing policy: BIND-004/005 at the original point, before later effects |
| EMIT-11 | Mutable byte/custom payload after capture: stored owned value unchanged; no second snapshot at execution |
| EMIT-12 | Query capture contains await: same suspension and once-only value evaluation; no capture moved across await |
| EMIT-13 | Pre-canceled token: original query captures/terminal arguments still evaluated first, no command/lease admission |
| EMIT-14 | Throwing receiver or session getter: same source trace and exception; no duplicate read |
| EMIT-15 | Generated schema initializer fails: same first access/TypeInitializationException behavior; cold metadata count separate |
| EMIT-16 | Direct static descriptor barrier repeated 100,000 times: no per-call carrier object; no RunClassConstructor loop |
| EMIT-17 | Outer conditional has a throwing unused branch: no evaluation of that branch |
| EMIT-18 | Source-local optional Where: two variants, selector once, correct conditional snapshot and returned rows |
| EMIT-19 | Old Where overwritten by new Where: old capture still executes/throws, final binder uses only new slots |
| EMIT-20 | ReadA/ReadB variants with equal SQL: selected source preserved, SQL sharing does not merge value observations |
| EMIT-21 | Variant overflow: configured ORMPC010; no generated partial plan or unbounded runtime cache |
| EMIT-22 | CallerArgumentExpression ancestor: original expression text exactly retained |
| EMIT-23 | Caller file/line/member under #line: original implicit values retained; stack/source mapping points to original document |
| EMIT-24 | Enclosing overload changes after replacement: ORMPC017, not a successful compile |
| EMIT-25 | Nullable/pragma/checked/unsafe context changes across source regions: restored contexts; unsupported ref-like context ORMPC005 |
| EMIT-26 | Quoted expression tree or dynamic invocation: explicit ORMPC005/013, no accidental expression semantics change |
| EMIT-27 | Two profiles with same Args but different placeholders/writers: distinct prepared plans, no cross-profile reuse |
| EMIT-28 | Two provider catalogs: exact closed writer/mapping instance from each, no cache contamination |
| EMIT-29 | Default/uninitialized capture or descriptor mismatch: BIND-001/002 before CreateCommand |
| EMIT-30 | Writer failure during Add plus failing Dispose: original failure/stack retained, cleanup attached best-effort |
| EMIT-31 | DML returning and nonquery DDL: correct result/nonrow endpoint; DDL sentinel preserved. For fixed-degree M05 RETURNING, compare the compiled template and frozen replay against the selected mutation's ordinary renderer, row shape, order and cardinality on a supported profile. |
| EMIT-32 | Compiled stream early break/repeat/overlap: existing EXEC-004/005 rules and exactly-once cleanup |
| EMIT-33 | Source rename/delete and output-name collision: stable unique ownership; stale source is not compiled |
| EMIT-34 | Source-defined enum/domain/DTO and nullable/array identity: no application assembly load, runtime descriptor restored with exact typeof(T) |
| EMIT-35 | Static plan initialization: no user snapshot/property/database action; only fixed metadata |
| EMIT-36 | Repeated identical emission: byte-identical generated text/manifest and unaffected input source bytes |
| EMIT-37 | Real generated consumer: unchanged Dapper.AOT 1.1.0 factory API, no SqlMapper interceptor requirement and no runtime Roslyn/EF closure |
| EMIT-38 | Between(ReadLower(),ReadUpper()) with first snapshot throwing: trace lower,upper,snapshot-lower; no following Fluent operation, and no second group evaluation |
| EMIT-39 | Expanded params values with a throwing first snapshot: every original raw element/conversion precedes snapshot-one; nested Sql.Val captures still occur at their inner boundaries |
| EMIT-40 | Named raw arguments reverse parameter order: raw evaluation follows source order and group-body snapshots follow the registered original method recipe |
| EMIT-41 | ParamCollection custom builder/spread or unknown enumerable: preserve the complete expression/observations or emit the specified dynamic diagnostic; never synthesize a guessed fixed array |

Run the source/compiler fixtures through
`python3 tests/Orm/Precompile/Emission/verify.py --all`. The command compiles the
declared cases with the pinned SDK, checks expected diagnostics and generated
semantic output, and runs only the bounded local lifecycle/value fixtures relevant
to this module. Native database, broad SQL coverage and archived-package consumers
remain the declared aggregate acceptance inputs; do not rerun every unrelated
provider test for a formatting-only emitter change.

## Acceptance and stop gates

Accept only with the real frontend model, runtime infrastructure, mapping
generator and shared renderer. All required fixtures pass, every generated consumer
compiles without internal-access or AOT/trim suppression tricks, and the compiled
call graph contains no query-building/rendering path for accepted sites. Record
actual command, SDK/source pins, fixture count and concise outcomes in the normal
product acceptance record when implementation is later authorized.

If a source construct cannot preserve evaluation or an exact factory/metadata
signature cannot be emitted, report the specified diagnostic or return a concrete
contract defect to the shared owner. Do not invent a delegate interpreter,
reflection fallback, a second query AST or a new public API during implementation.
No raw generated source, experiment executable or benchmark artifact belongs in
these design/plan repositories.

## Explicit parameters, original Bind boundaries and pure argument validation

Also own Emission/ExplicitBindingEmitter.cs and PureArgumentValidatorEmitter.cs.
Consume the exact ExplicitParameterInput, BindingBoundaryPlan and
OccurrenceTokenBinding records in C07. ExistingCapture is not permission to reach
private cells. Preserve original Param/ListParam and ParameterValues evaluation
once, retaining caller-created immutable input metadata rather than reconstructing
SQL nodes. Use the runtime handle's actual ID through public GetCaptured helpers;
the resulting opaque typed token then maps to the separate generated local slot
and physical occurrence. No source ID and normalized ordinal are interchangeable.

At an explicit Bind/RenderAndBind boundary, evaluate all original call inputs in
source order before the original method-body checks. Preserve its null/default,
profile/shape and binding guard order. Validate every ListParameters entry with
ValidateCapturedList(originalSlot,declaredShape), including Count=0, before physical
occurrences. In original Bind occurrence order, obtain GetCaptured/GetCapturedElement
and call ParameterCapture.Validate against the exact occurrence. Repeated uses may
reuse one already frozen token, without repeated snapshots. An exception here
prevents later session/token expressions, as in the original source. A selected
variant carries its own list shapes and use-site constraints; no guard from an
unselected/removed clause leaks into it.

Only a proved complete single-use BoundCommand region may be eliminated.
BindingBoundaryPlan.InvocationOriginId and its SingleUseRegion proof must account
for aliases, terminal count, escaping values and observable intervening operations.
Unproved escape/reuse receives the prescribed region diagnostic and original runtime
behavior under Auto; it is never replaced with a fresh invocation per execution.
A missing compiler binding for Param SQL is not a dynamic-query explanation.

Emit opaque token fields plus the declared private BindingValidated marker for
explicit binding groups that produce no tokens. Set that marker only after all
list/descriptor/constraint guards succeed; default/unvalidated args fail BIND-001.
An ordinary truly parameter-free query needs no artificial binding marker. Emit one
static pure CompiledArgumentValidator<TArgs> method per args plan, and pass its
method group to the plan constructor before the createFactory delegate. It checks
markers and pure token/occurrence constraints without a provider. The runtime
endpoint invokes it after the original session/cancellation/profile selection
checks and before cached codec/factory/mapper preparation; Factory.Validate then
performs provider checks. This prevents an unavailable codec from masking an
original Bind failure. Explicit Bind checks remain at their earlier source point.

The direct-capture path uses direct readonly token fields. Explicit ParameterValues
inputs may perform their specified per-slot typed dictionary lookups at binding;
that is data access, not query traversal, rendering, SQL scanning or layout discovery.
The final generated factory still has direct physical writer calls. Preserve the
same normal/compiled lazy-stream first-MoveNext preflight boundary. Research's
zero-counter and timing results remain limited to the actually measured paths.

| Case | Required result |
| --- | --- |
| EMIT-42 explicit scalar Param | Source runtime ID differs from local layout ordinal; correct frozen value, no snapshot repeat |
| EMIT-43 fixed list and zero arity | Exact descriptor/count validation before occurrences; zero-list guard runs despite no emitted parameter |
| EMIT-44 explicit Bind failure | Missing/wrong-count/negative-frame failure occurs before later session/token side effects |
| EMIT-45 invocation origin | One Bind reused/escaped cannot become several fresh CompiledQuery invocations; expected region diagnostic or retained original ownership |
| EMIT-46 per-use/variant guard | Same Param normal versus frame occurrences differ; negative arithmetic child remains allowed; removed-frame branch has no leaked guard |
| EMIT-47 pure validation order | Simultaneous bad bound value and missing codec reports the original bind error before factory preparation; pre-cancel retains its original precedence |
| EMIT-48 empty binding marker | Successful empty-list binding sets marker; a default/unvalidated generated Args cannot bypass its validation |

## Fourth-round profile dispatch and replay emission

Add `Emission/ProfileDispatchEmitter.cs` and `Emission/CaptureReplayEmitter.cs` in
this owner's directory. Consume candidate/replay fields from C07; never discover
a profile or decide SQL support independently of Frontend/shared rules.

1. Emit the original evaluation groups and their typed frozen tokens in source
   order. Preserve overwritten captures, selected branches and terminal arguments.
   Evaluate Session/profile at its original operation boundary. For a caller-owned
   session or effectful getter, dispatch through Execution's exact
   `OrmSession.MatchesCompiledProfile(OrmSession?, SqlProfile)` entry point.
   Create each cached comparison profile from the pure provider factory with
   the candidate metadata and keep its provider rules. Exercise one getter call
   on a native hit and frozen replay, a metadata-only miss, null/disposed and
   pre-cancelled terminals. Before the Execution ABI is present, keep the
   proved factory/local path and record the missing dependency for this case.
2. Emit a finite exact-identity dispatch over admitted candidate profiles and the
   already evaluated variant. A hit uses the existing static CompiledQuery/Command
   and generated factory with zero runtime AST/render/layout construction.
3. A normal absent candidate calls the emitted replay method only when C07 has a
   valid CaptureReplayPlan. Pass frozen typed tokens, original explicit handles,
   ParameterValues lookups and zero-list shapes; never pass original expression
   delegates. The replay method calls public Fluent structure overloads plus
   CompiledSqlValues/CompiledSqlReplay, which use the existing internal builder,
   and the runtime render/bind path for the real profile. It must not call Capture again.
4. If no safe replay can be emitted, return the Frontend's whole-original-source
   disposition; do not publish a partially rewritten region. Preserve explicit
   bound-command single consumption and repeated-use failures.
5. Dispatch precedes provider codec preparation, command creation and execution.
   Template/factory/layout corruption, query errors and provider errors propagate;
   there is no catch that retries runtime SQL after any execution attempt.
6. Emit counters/manifest evidence that separates CompiledHit from RuntimeProfileMiss.
   A profile-miss correctness test may use AST; a compiled-hit performance test
   must still satisfy the existing no-AST fault injection and allocation budgets.

Add EMIT-49 through EMIT-56: exact-profile hit; valid profile miss; unsupported
actual capability; Session getter after earlier values; snapshot throw suppressing
later values; finite branch with unused value; corrupted static identity; and
explicit token/zero-list replay. Compare original and rewritten event traces,
results and exception types. Both the normal native verifier and public-path
performance task consume these fixtures. Startup/acceptance dependencies remain
the existing independent ones; this task does not own provider packages or Raw
parameter generation.

Generate one FromCaptured Field per source capture identity on the replay branch
and reuse it for repeated occurrences. Distinct captures retain distinct slots.
Implicit expanded lists use the public In/NotIn frozen-array bridges, including
Empty versus default; explicit ListParam keeps its original handle/values. Emit
Limit/Offset through CompiledSqlReplay after the original nonnegative guard event.
An unrelated consumer assembly must compile these calls without friendship and
fail a direct internal-node access negative control. Bridge behavior is owned by
Expressions/Query; the emitter cannot replace it with resnapshotting public value
overloads or a new runtime OperationId interpreter.

## C09 compiled terminals and command entries

Emit the exact First/FirstOrDefault/Single/SingleOrDefault and Async endpoints
from Design section 5.2 for their resolved source terminals. Preserve cardinality,
required-NULL and synchronous preflight behavior; do not replace Single by List
followed by a generated count check.

Emit CompiledQuery/CompiledCommand.AsCommand(in args, options = null) only for a proved complete
single-use bound region. It runs the pure validator and creates one frozen entry;
provider preparation waits for the entry's execution preflight. It does not call
a Session getter or allocate an original BoundCommand merely to consume it. When
ownership proof fails, preserve the original bound object and AsCommand's existing
transfer/EXEC-006 behavior. The profile comes from the original render/bind event,
with identical evaluation and failure order. A missing safe profile/recipe keeps
the entire original region under Auto and fails the required internal coverage.
Preserve the original options expression and order. Query entries retain the
Execution-owned typed declared-result carrier, including an explicit mapping
override; mutation entries are NonQuery, not UnknownRaw. Do not emit references to
the internal carrier from the application assembly.

Add EMIT-57..60 for a generated factory writing both command targets; all eight
cardinality endpoints; compiled AsCommand with early pure failure and deferred
codec preparation; and escaped/reused bound commands preserving ownership.
Unrelated-assembly generated subclasses must compile using only the protected
constructor/Add and public writer surface; internal BindTarget stays Execution-owned.

### A02 integer value carriers

Emit canonical structural signed BigInteger and normal frozen value bindings for the A02 integer families. Compare runtime/compiler results and bytes on >96-bit data, sign boundaries, NULL and source-ordered bound values.
