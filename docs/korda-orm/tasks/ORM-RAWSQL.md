# ORM-RAWSQL — natural typed Raw SQL without runtime member discovery

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and inputs

Implement graph-pinned Design `raw-sql.md`, shared contracts ORM-C01/C03/C04/C05/
C06/C09 **0.4.0**, the common `implementation-spec.md` and
`generation-integration.md`. Retain Dapper.AOT **1.1.0** unchanged. Ordinary
`session.QueryAsync<T>(sql, new { age })` must work with an accessible unannotated
DTO, standard local build and Native AOT publish. SQL may be runtime text. The
normal generator provides static binders/mappers even when the Fluent optimization
host is Off. Do not build a parser, interceptor requirement, reflection mapper,
database loop or new public product package.

Start after ORM-FOUNDATION supplies C09 declarations/fakes. Initial work is
independent of completed Batch, multiple results and the Fluent optimizer.
Behavioral acceptance needs ORM-TYPES, ORM-EXECUTION, ORM-GENERATOR,
ORM-SQLITE-DRIVER and ORM-MULTIRESULT: the natural QueryMultiple facade must use
the real shared result reader. Its Batch dependency is transitive through
MultiResult, not another direct start gate. The SQLite driver validates Raw codecs
against core and does not depend on this completed Raw facade. Four-provider composition and packaged consumers
are final ORM-INTEGRATION/ORM-PACKAGE acceptance inputs. The graph owns exact
start/acceptance edges; do not turn all final integration inputs into start gates.

## Ownership and source inputs

| Owned path | Required implementation |
| --- | --- |
| `src/Orm/Execution/Raw/RawExecutionExtensions.cs` | Natural sql/parameters endpoints, including Procedure(name, RawParameters? = null, options = null); forwarding to existing mature execution/cardinality/scalar/stream helpers |
| `src/Orm/Execution/Raw/RawParameters.cs`, `RawParameterBuilder.cs`, `RawParameterCell.cs` | Immutable typed named/positional/direction bags, snapshot and output-slot relationships; no value object[] or arbitrary reflection |
| `src/Orm/Execution/Raw/RawParameterBindings.cs`, `RawBindingAttributes.cs` | Exact generated binder registration/identity and CompiledRawBindings marker; no DTO registry |
| `src/Orm/Execution/Raw/RawCommandFactory.cs`, `RawInvocation.cs` | ParameterTarget writer adaptation, shared command preflight/lifetime, internal frozen argument carrier and ExecutionCommand creation |
| `src/Orm/Generation/Raw/RawBindingPipeline.cs`, `RawShapePlan.cs`, `RawBinderWriter.cs`, `RawBindingRegistrarWriter.cs` | Resolved-call discovery and immutable parameter capture/emission models; normal generator integration |
| `src/Orm/Generation/Raw/RowGenerator.Raw.cs` | Implement the common generator's optional partial InitializeRaw hook, forwarding to Raw.RawBindingPipeline.Initialize(context) |
| `tests/Orm/RawSql/**` | Generator/contract/provider/native/negative tests, fixed fixtures and the module check entrypoint |

Register Execution/Raw and tests/Orm/RawSql as module **orm-rawsql**, inside the
existing Execution product. Generation/Raw is implemented by this task but remains
a source input of the single **orm-generator** module/analyzer project. Its Raw
generator-check Action explicitly depends on that generator build input; this
does not add a runtime CLR dependency or a reverse generator→Raw runtime edge.
Foundation owns initial shared declarations; ORM-CI owns project/runner/registry
files. ORM-GENERATOR owns the common RowPlan, constructor/member algorithms,
Mapping<T>, core generator Initialize and its Raw-pipeline call. Request changes
to these seams from their owners. The Raw owner supplies `RawBindingPipeline`
and generator tests without editing another owner's base emitter concurrently.
The existing `Korda.Orm.Generation.RowGenerator` is public sealed partial and owns
the no-accessibility-modifier declaration `static partial void InitializeRaw(
IncrementalGeneratorInitializationContext context)` plus its Initialize call.
Raw/RowGenerator.Raw.cs implements that optional partial method in the same
namespace and delegates to internal static
Korda.Orm.Generation.Raw.RawBindingPipeline.Initialize(context). Absence of the
Raw source erases the optional call for independent generator development; Raw
and Package acceptance require the implementation and emitted binders, not an
empty generator pass. Do not duplicate Initialize or introduce a runtime edge.
The shared execution owner implements CompiledMapping.BindRaw and provider-facing
BindRawReader/BindRawDynamicReader declarations; provider owners implement real
closed raw codecs. No second dynamic or scalar registry is introduced.

Read these exact mature sources before implementing the adapter:

- DapperAOT `0e071bf05e54caecfa98c885b075fa3e247f3ecc`: `ParamPlan.Create`,
  `AppendShapeLambda`, `DapperInterceptorGenerator.WriteArgs`, `CommandFactory.Cast`,
  public `CommandFactory<T>`, `Command<T>` and `RowFactory<T>`.
- Dapper `188094784256da61d7a37c43ea54c64213c2ce7c`: `DynamicParameters.AddParameters`,
  object-template IL path and `SqlMapper.PackListParameters`. These establish
  explicit non-default boundaries, not a new dependency on vanilla reflection.
- Npgsql `4d174200ed48e3e3ab16419dbf84dd655da59de6`: `SqlQueryParser.ParseRawQuery`
  and parameter placeholder/style handling.
- EF Core/Microsoft.Data.Sqlite `9e685c7a52d1a344d133a3d370e458db97417b3f`:
  `SqliteParameter.Bind`/`FindPrefixedParameter`, actual reader/async behavior.
- MySqlConnector `95875a195369f0dd804f63ded2f95da3fed59ec2`: `SqlParser`,
  `StatementPreparer.GetParameterIndex`/`GetInputParameter` and text transport.

Design raw-sql contains source links, license ownership and the exact reuse vs
adaptation distinction. Do not reference these projects' internal types at runtime.

## Public and internal contracts

Use the exact `RawExecutionExtensions`, `RawParameters`, `RawParameterBuilder`,
`RawParameterBindings.RegisterGenerated<TArgs>` and `CompiledRawBindingsAttribute`
signatures in Design raw-sql section 3. The ordinary namespace is
`Korda.Orm.Execution`. The main Query/QueryAsync return List<T>/Task<List<T>>;
Stream/StreamAsync return IEnumerable<T>/IAsyncEnumerable<T>; Execute returns
int/Task<int>. Async cancellation is a final optional CancellationToken. Options
use the common immutable CommandOptions, not a Raw-specific timeout type.

Add QueryFirst/QueryFirstOrDefault/QuerySingle/QuerySingleOrDefault and their Async
forms, and ExecuteScalar/ExecuteScalarAsync with the C09 fixed closed scalar and
cardinality policy. These are wrappers over the shared existing endpoint helpers;
default forms return default(T) for zero rows, not an invented nullable struct
conversion. Preserve synchronous outer preflight for Task-returning endpoints.

`session.Command(sql, parameters, options)` returns the shared sealed
**ExecutionCommand** from ORM-C09. It is Text mode and carries unknown Raw result
shape. It captures once and uses that command's Fresh/Claimed/Completed/Failed
and OutputValue lifecycle. Raw does not define RawCommand, BatchCommand or another
execution carrier. The normal single-query path may use the same internal frozen
arguments directly without allocating ExecutionCommand.

Same-family QueryMultiple<T1,T2>/Async and three-result convenience overloads
delegate to the command's C09 grid implementation and exact-arity Complete. No
Raw owner may implement a second grid/read loop. `session.Procedure` belongs to
ORM-EXECUTION/C09, takes an explicit procedure name and typed parameters, and
chooses StoredProcedure mode deliberately; do not infer it from a SQL string.

Internal RawParameters stores an immutable sequence of closed generic typed
cells. A cell contains a scalar name or 1-based position, SqlType<T> and initialized
CapturedParameter<T>, direction, and optional OutputValue<T>. Internal visitor
dispatch must reach the existing writer/codec without exposing a mutable captured
value. Bag mode is Empty/Named/Positional; the first entry fixes its nonempty mode.
Do not mix named and positional entries. Completed positional bags require exactly
positions 1..N. Output slots are named and subject to C09 provider/direction rules.

## Ordered implementation algorithm

### 1. Static parameter discovery

1. Add cheap syntax candidates for the public Raw endpoints, Command and shared
   Batch raw-input facades; then require the exact resolved method/assembly symbol.
   A lookalike method is untouched. Reuse one SemanticModel per source tree.
2. For the parameters argument, walk only compiler-inserted conversions to object
   and obtain the original operand type. Ignore the null constant and explicit
   RawParameters. Collect closed source/reference named shapes and anonymous types.
3. Reuse the common member policy for accessible getters and explicit aliases;
   Input is the only direction inferred from ordinary members. Reject unsupported
   CLR values, ambiguous aliases and unclosed/inaccessible members with ORMGEN012.
   An object-typed local is not analyzed by running its initializer or business
   factory. The explicit typed bag is the normal runtime-shape escape route.
   For ordinary unannotated members apply Design raw-sql section 4's exact primitive
   SqlTypes whitelist, nullable-value lift and nullable Text/Binary defaults.
   Reference annotations do not infer SQL NonNull; custom/enum/collection/domain
   values require the existing explicit closed declaration or typed bag.
4. Build immutable, structurally comparable RawShapePlan data containing canonical
   shape/member identities, aliases, types/nullability/facets, conversion/snapshot
   policy and ordered captures. No Roslyn symbols escape into runtime output.
   Named types use the existing portable closed ClrTypeIdentity. Anonymous types
   use Design section 4's raw-anonymous-v1 tag, containing assembly identity and
   source-order property-name/closed-scalar-type pairs; member owners use that
   same tag. Name/MetadataName are empty for anonymous symbols and cannot be keys.
   Do not use compiler-generated anonymous numbers, ToDisplayString, runtime
   metadata-name comparison or source paths. Normalize reference NRT annotations
   out of the CLR shape, keeping declared SQL nullability separately.
5. Supply the shared exact terminal-symbol cases and tests for Raw
   First/Single/Scalar and Grid tuple/result-reader calls to the ordinary
   ResultUsageDiscovery. That common pipeline discovers the closed result T once
   and owns DTO emission/registration. InitializeRaw(context) registers only
   parameter discovery, capture and parameter-registrar outputs; do not inject a
   second DTO-demand pipeline, duplicate hints or recreate constructor selection.

### 2. Generated static binders and roots

1. Emit one capture delegate per distinct parameter plan. Named types use direct
   casts/member reads. Anonymous types use the pinned Dapper pattern: an uninvoked
   `static () => new { ... default(T) ... }` type witness drives generic inference,
   so the typed lambda can read members without naming the anonymous CLR type.
2. Capture every getter once in defined order using the existing typed snapshot
   helper. Anonymous order is source constructor order; named order is the common
   deterministic member order. Throwing getter/snapshot suppresses later work.
3. Register through `RawParameterBindings.RegisterGenerated(bindingIdentity,
   typeWitness, capture)`. The exact RuntimeTypeHandle key selects an already
   generated binder. Witnesses are never invoked. Runtime dispatch has no member
   inspection, fallback generation, Type.MakeGenericType or Expression.Compile.
4. Compute the full binding identity by Design section 4's exact canonical
   length-prefixed UTF-8/32-bit-big-endian encoding and lowercase SHA-256, with
   portable declaring CLR identities and the fixed capture-algorithm version.
   Exclude consumer assembly/source location/generated method/registrar names
   and request values. Compute the sorted inventory with its `raw-bindings-v1:`
   version prefix and full-hash registrar suffix by that same rule. Compare
   identical registration atomically; conflicting identity is KORM-RAW-003.
   Do not silently retain whichever binder arrived first when models differ.
5. Emit one public RawParameterRegistrar_<producerHash>_<inventoryHash>, unique static constructor and
   NoInlining EnsureRegistered per source assembly. Its module initializer invokes
   it. Derive producerHash from the emitting assembly identity as for external row
   registrars. Compile a consumer of two equivalent producers to check both names
   are directly addressable and their binding and inventory identities agree. Emit CompiledRawBindings(typeof(registrar), inventoryIdentity) as assembly
   metadata; do not try to encode `typeof(anonymous)` in an attribute.
6. The final consumer generator reads reference markers, validates accessible
   registrar methods/version/inventory identities and emits direct EnsureRegistered
   calls. An internal anonymous binder remains inside its declaration assembly.
   This explicit root prevents the previously demonstrated library-only module
   initializer trimming gap. Duplicate public named types use matching identities.

### 3. Typed bag and native provider arguments

1. Implement Empty, With/WithPosition and the builder using typed closed cells.
   With/build Add snapshots once immediately; freeze/merge/execute never recapture.
   Copy-on-write public bags cannot expose their mutable builder or backing array.
   Completing Build permanently closes its builder; a callback-retained builder
   cannot append later or change the emitted immutable bag. Input-only bags may
   create fresh invocations repeatedly; explicit output destinations remain single-use.
2. Validate exact prefix-free `[A-Za-z_][A-Za-z0-9_]*` names without trimming or
   prefix/case normalization, unique names/positions, positive positions,
   closed declared types, nullability/facets and output-destination ownership.
   Provider preflight reads the core ParameterNameRules from
   GetParameterNameRules(commandType), rejects equivalent collisions using that
   Comparer and unsupported Named/Positional styles, then validates types. Do not
   switch on provider assemblies or normalize two names into one silently.
3. Dispatch explicit RawParameters directly; dispatch an ordinary object only
   through its exact registered RuntimeTypeHandle. Missing registry is KORM-RAW-001
   before command creation. No arbitrary DynamicParameters template is accepted.
4. Create one shared writer per distinct closed type/codec, validate all frozen
   values before admission, and add parameters to C09 ParameterTarget. Named raw
   parameters preserve their supplied names, unlike rendered Fluent occurrence
   names. A repeated SQL token does not cause a second getter read.
5. Leave SQL untouched. Bind all declared scalar members; do not call Include,
   regex replacement or literal interpolation. The provider handles comments,
   literals, native placeholders and missing-name failures. Explicit positional
   bags use exact collection order; SQLite unnamed positions fail capability checks.
6. Preserve MySQL/Maria fresh text transport and CanPrepare=false. Retain the local
   initialization-failure disposal guard from LayoutCommandFactory and all shared
   non-recycling/transaction/timeout invariants. Heterogeneous batches write each
   entry into its own ParameterTarget; never move a parameter between commands.
7. Create binding occurrences in frozen bag order with Name equal to the canonical
   prefix-free bag name, or empty for positional style. Shared codecs assign
   ParameterName=occurrence.Name. Existing Fluent PG names are already empty and
   named-dialect occurrences are pN; do not override an added parameter afterward
   or force all PG Raw parameters unnamed merely because Fluent is positional.

### 4. Raw result binding through the same mapper

1. Use **only** Mapping<T>.RegisterGenerated(mapping, identity) and the common
   compiled row model. BindRaw returns a Dapper.RowFactory<T> from that model;
   Fluent Bind(ResultShape,services) retains its strict declared order.
2. On the first materialized Raw row, Tokenize maps actual aliases to member tokens
   using OrdinalIgnoreCase, without underscore removal. Validate degree and one
   occurrence of each member; reject duplicate/unknown/missing aliases.
3. Call ProviderServices.BindRawReader<TMember>(reader,ordinal,member) once per
   static member. Provider metadata chooses an existing closed codec with the
   declared conversion/null policy. Cache typed delegates only for that reader.
4. Read uses those tokens/getters, enforces NULL/checked conversions per value and
   invokes the common direct constructor/init code after all required values
   succeed. A SQLite first-row storage class never licenses a bad later value.
5. Automatic Raw name binding covers scalar/flat DTO/closed-row members and known
   closed scalar codecs. Nested rows/MULTISET with hidden physical shape require
   the existing explicit SqlTemplates.Declare<T>/ResultShape path; fail MAP-002
   before dispatch if a typed terminal knows T and this metadata is absent.
   Untyped QueryMultiple cannot know a future T; validate at Read<T> and abort the
   active reader on failure. Never infer presence/JSON wire shape
   by splitting aliases or silently reduce the established Fluent nested surface.
6. Empty results intentionally skip Tokenize in the upstream Runtime. Preserve
   this exact limit instead of a hidden schema roundtrip or forked row loop.
   DynamicRecord is an explicit supported result with known dynamic cell codecs;
   arbitrary runtime CLR result types are ORMGEN010/explicit runtime mapping errors.
7. Do not apply DTO name matching to ScalarCompiledMapping<T>.Members.Empty.
   Its rowful Raw path requires exactly one column and binds ordinal0/actualalias
   through BindRawReader<T>; closed T fixes value nullability, while unqualified
   string/byte[] use nullable raw descriptors. ExecuteScalar deliberately has its
   separate first-cell/ignore-extra policy, implemented with original
   QueryFirstOrDefault/Async plus a first-cell closed-codec RowFactory. The original
   generic ExecuteScalar<T> uses CommandUtils.As<T> and is not the strict Korda
   conversion/null contract. Closed Row defaults remain Value1..N
   names, not guessed positional aliases.
8. DynamicRecord Tokenize validates actual unique nonempty aliases and calls
   ProviderServices.BindRawDynamicReader(reader,ordinal) once per column. Each
   fixed delegate returns typed DynamicCell values via the existing closed codec
   set, using nullable Raw-dynamic descriptors. First Read builds/caches one flat
   shape from aliases and cell descriptors; subsequent rows must match every full
   descriptor or fail MAP-002, never silently adopt another shape. Unknown/untyped-NULL metadata cannot invent a descriptor
   and fails MAP-002 with explicit Declare as the remedy. SQLite validates every
   row's storage, not only its first value. No generic type construction, reflection
   mapping or hidden schema query is allowed.
   In particular, SQLite's BLOB/byte[] metadata fallback on first NULL is ambiguous:
   permit only proved declared INTEGER/REAL/TEXT first-NULL classification, reject
   BLOB/unknown with Declare as the remedy; an established nonnull binary codec
   may accept later NULL.

### 5. Execution and composition

1. Match the shared outer ordering: disposed/public arguments/pre-cancellation,
   capture, profile/codec/mapping preparation, lease admission, then mature runtime.
   The Task-returning outer method remains non-async for synchronous preflight.
2. Direct queries/nonqueries/cardinality/scalars call original Dapper.AOT endpoints.
   The common helper handles connection restoration and releases the session
   lease after mature disposal. Do not swallow provider exceptions. Preserve the
   original Runtime's observable exception behavior; the stronger primary-plus-
   cleanup guarantee belongs to the C09 direct reader/native Batch lease it owns.
3. Streaming captures at API entry but admits lazily. Reuse the shared single-use,
   overlap, linked-token and early-disposal wrapper; do not create a background
   queue or copy values out of disposed reader storage.
4. Command() creates the same frozen C09 entry used by Batch/Grid. Mixed Raw and
   Fluent nonqueries are supported when capabilities permit. Unknown Raw plus
   strict Fluent grid entries fail GRID-BOUNDARY before dispatch, because raw text
   has no reliable rowset count/command identity. All-Raw uses BindRaw; fully
   declared entries use their trusted shapes. Explicit Declare or separate
   operations is the supported remedy, never guessing a rowset/entry alignment.
   Retain C09's typed DeclaredExecutionResult and any explicit CompiledMapping;
   do not reduce it to an untyped ResultShape and lose the selected mapper.
   Non-generic QueryMultiple binds each requested T at Read/Stream boundary and
   aborts on a mapping error; typed tuple helpers prepare every known mapping
   before dispatch and carry those same prepared plans into the grid.
   Procedure is owned here as a RawExecutionExtensions method, uses Empty for an
   omitted/null typed bag and creates the same entry with StoredProcedure mode.
   Core/provider own capability, binding, lease and completion through the common
   arguments interface; core must not reference RawParameters or this leaf.
5. Explicit OUT/INOUT input is snapshotted; OutputValue publication happens only
   on successful complete provider processing. Early dispose/failure leaves it
   unavailable. Ordinary anonymous objects are immutable input descriptions,
   not output callback targets.

## Provider feature dispositions

| Case | Required behavior |
| --- | --- |
| Runtime text + known input/DTO | Automatic generated binder/map; all four providers have an AOT route for their valid text |
| Runtime parameter count | Explicit typed RawParameters; no new runtime CLR member discovery |
| Runtime result shape | Explicit DynamicRecord and known dynamic codecs |
| Named repeated/unused parameters | Preserve one frozen value and native provider behavior; do not rewrite strings/comments |
| PostgreSQL array | Explicit closed array codec with ANY/ALL; preserve empty/null array semantics |
| Enumerable-as-IN convenience | No automatic regex expansion. Reject unsupported implicit enumerable capture; use Fluent In or explicitly constructed valid parameterized text/bag |
| JSON/binary/LOB/custom values | Existing supported closed codecs and snapshots; no arbitrary serializer/stream replay promise |
| Positional names | PG $1 and MySQL/Maria ? use explicit bag order; SQLite unnamed parameters fail before dispatch |
| Procedure IN/OUT/INOUT | C09 explicit procedure/typed-output lane, provider capabilities and completion rules |
| Scalar/first/single | Fixed closed scalar/member codecs and mature cardinality; no Convert.ChangeType fallback |

## Required positive and negative acceptance fixtures

Implement stable fixture IDs with the exact expected behavior below. A skipped
database/Native cell is not a pass. Use local temporary data and discard it after
execution; keep only concise final results in the normal product acceptance record.

| IDs | Fixture and expectation |
| --- | --- |
| RAW-01–04 | Constant SQL, finite text choice, text obtained from a runtime method and independently built library wrapper; no optimizer/interceptor requirement; correct rows and no AST/render counters |
| RAW-05–09 | Anonymous inputs, named class, record, struct and closed generic inputs; external public DTO record/class/struct/init/closed generic; no DbRow required; correct generated factory and native result |
| RAW-10–13 | Anonymous witness is never invoked, exact CLR identity retained, getter/snapshot counted once, throwing early getter prevents later capture/CreateCommand |
| RAW-14–18 | Typed NULL, repeated placeholder, unused member, duplicate bag name, provider-equivalent duplicate name; correct value or documented zero-dispatch error |
| RAW-19–24 | Placeholder spelling in comments/string/escaped/dollar-quoted text/quoted identifier and an injection payload; original SQL remains unchanged and payload is only parameter data |
| RAW-25–30 | Result reordering and case aliases succeed; duplicate/unknown/missing/extra aliases fail; required NULL/overflow fail with existing MAP/TYPE context; empty incompatible schema returns empty under upstream semantics |
| RAW-31–34 | Unknown object/static-open parameter shape is ORMGEN012; missing runtime binder is KORM-RAW-001; equal registration idempotent; conflicting identity fails deterministically before dispatch |
| RAW-35–39 | Explicit runtime bag and DynamicRecord with supported metadata/typed NULL, duplicate aliases and unsupported/untyped-NULL metadata failures; mutable binary snapshot; positional valid/gapped/mixed/style-capability cases; PostgreSQL nonempty/empty ANY/ALL array and JSON/known custom codec |
| RAW-40–44 | Sync/async/stream/cardinality/scalar; scalar Query/Grid exactly-one-column versus ExecuteScalar ignore-extra, required/nullable SQL NULL and empty results; pre-cancel zero dispatch; provider exception and early break leave session reusable; transaction passed unchanged and borrowed connection remains alive |
| RAW-45–48 | Cross-assembly parameter registrar rooted by final consumer; two consumers of one named shape agree; differing model IDs fail; missing analyzer/registrar is diagnosed instead of dynamic code |
| RAW-49–53 | Raw/Fluent Batch parameter isolation; all-Raw differently typed grids; unknown Raw/strict Fluent mixed grid rejected; explicit Declare restores trusted shapes; output unavailable before completion and on early disposal/failure |
| RAW-54–57 | Exact provider nupkg consumer with normal build/publish and no framework-specific precompile config; optimizer Off still works; no Roslyn/compiler runtime assets; no runtime dynamic code enabled |
| RAW-58–60 | Distinct anonymous property names/types and source-order permutations get their exact distinct static shape identities; same assembly/same property order+CLR types converge despite source relocation or string/string? annotations; unsupported nested anonymous parameter member diagnoses rather than creating a false named CLR identity |

Fixture-only manual binders are permitted as a matched control, not as the ordinary
API implementation. Source snapshots/asserted generated output complement actual
native execution and cannot replace it. Treat generated-code compile errors,
missing registration markers and unknown codec paths as failures, not Auto misses.

Module acceptance runs the common contract/generator/negative/lifetime corpus and
the real SQLite-supported native cases, including explicit SQLite capability
rejections. Cross-provider array/procedure/output behavior in RAW-35–39/49–53 is
consumed by ORM-INTEGRATION's selected actual provider lanes; use deterministic
core fault fixtures for independent Raw development. RAW-54–57 are exact-archive
ORM-PACKAGE consumers, with ordinary source-build equivalents available earlier.
Those consuming gates are not prerequisites for accepting this module and are
not reported as passed merely because its SQLite gate succeeds. This preserves
the graph's forward flow from Raw to Integration/Package without an acceptance
cycle or an undisclosed all-driver start gate.

## Local verification commands and cost gates

The task owns `tests/Orm/RawSql/check.sh`. It accepts `--mode contracts`,
`--mode generator`, `--mode native --provider sqlite|postgresql|mysql|mariadb`,
`--mode packaged --provider ...` and `--mode performance --provider ...`.
Family-only fixtures use `tests/Orm/RawSql/Native/{Sqlite,Postgres,MySql,MariaDb}/`
and the more-specific test-only owners in ORM-CI; Postgres's Action passes the
fixed Raw argument `--provider postgresql`. Compile/diagnostic-only contracts and
generator checks request dotnet only; actual native provider Actions request only
their selected service and native resources. The ordinary Raw module has no
implicit performance campaign or server discovery.
Reject unknown modes/providers. Contract/generator modes compile the true shared
declarations and negative diagnostic cases; native mode publishes and executes
the resulting binary, never substitutes `dotnet run`. Provider connection details
are supplied by the existing local fixture/service mechanism and excluded from
output. `--list` prints the exact selected commands without starting services.

```bash
bash tests/Orm/RawSql/check.sh --mode contracts
bash tests/Orm/RawSql/check.sh --mode generator
bash tests/Orm/RawSql/check.sh --mode native --provider sqlite
bash tests/Orm/RawSql/check.sh --mode native --provider postgresql
bash tests/Orm/RawSql/check.sh --mode native --provider mysql
bash tests/Orm/RawSql/check.sh --mode native --provider mariadb
bash tests/Orm/RawSql/check.sh --mode packaged --provider sqlite
bash tests/Orm/RawSql/check.sh --mode performance --provider sqlite
```

These are future product entrypoints to implement under this task, not files
claimed to exist today. ORM-CI selects affected Raw/provider/native consumers by
the actual registered dependency graph. Document-repository CI runs none of them.
No unconditional four-database campaign is added for a prose edit.

Measure a matched generated Raw path and hand-authored typed parameter/RowFactory
control through the same public session, profile checks, strict row mapping,
transaction/timeout/cancellation and resource ownership. Include SQL-constant and
runtime-text cases, actual parameter-object allocation, capture/bag/writer costs,
zero/two/100-row results and first-use registration separately. Report time,
allocations and confidence/variance from two valid rotated process campaigns.
Do not use a control that bypasses the public session/profile/registry guard, and
do not call reflection-based vanilla Dapper the equivalent AOT baseline.

All existing fixed Fluent gates remain unchanged (matched Dapper limit 1.15x,
at most +256 B/op, and the existing finite/runtime budgets). For the Raw
automatic-dispatch increment relative to the matched typed Raw control, require
no per-row dispatch/reflection and no adapter-added provider roundtrip; record the measured
per-invocation bytes and time. ORM-PERFORMANCE owns any additional aggregate
budget derived from actual evidence; this packet does not claim the research
adapter satisfies full product gates or use noisy results to loosen old ones.

## Integration and stop conditions

Accept this module only when the real shared contracts compile, the normal
generator provides static binders and the same DTO mapping, the common required
negative/lifetime cases pass and the SQLite-supported native cases execute through
the real SQLite driver and MultiResult peer. Hand those verified outputs and
explicit remaining provider/archive fixtures forward to ORM-INTEGRATION and
ORM-PACKAGE. Neither consumer task must already be accepted to accept Raw.
An independent reviewer verifies SQL unchanged/value parameterization, anonymous
identity, cross-assembly roots, exact binder conflict behavior, Raw-vs-Fluent
mapping, output completion and the mixed-grid boundary.

The fourth-round research already ran a bounded normal-generator/native Raw
experiment against SQLite and PostgreSQL, summarized in the graph-pinned Design.
It is evidence for choosing this mechanism, not completed execution of RAW-01–60,
the full nupkg matrix or production performance. This packet remains a planned
candidate. Stop for its normal product acceptance boundary; no merge, package
publication, old-backend migration/deletion or other product direction is
authorized by completing it.
