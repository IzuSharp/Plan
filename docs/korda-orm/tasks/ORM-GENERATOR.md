# ORM-GENERATOR — compiled mappings over the Dapper.AOT runtime

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and inputs

Implement the selected one-pass incremental frontend in the graph-pinned Design
`generation-integration.md` sections 1–5 and 7. Use ORM-C01, ORM-C03–ORM-C06 and
`implementation-spec.md`; use Dapper.AOT 1.1.0 at
`0e071bf05e54caecfa98c885b075fa3e247f3ecc`, specifically `RowPlan`, `ParamPlan`,
`DapperInterceptorGenerator` row/argument emission, `CommandFactory<T>` and
`RowFactory<T>`. The runtime dependency is Dapper.AOT; this task must not invent an
execution engine, fork its row loop or require its interceptor generator to see
Korda generator output.

The result is ordinary `Query<T>.ToListAsync(session, token)`/`StreamAsync` use
with known Entity/DTO/record results. Ordinary closed result usage discovers DTOs automatically; users may optionally
add `[DbRow]` for proactive generation or use
an already-generated row. They do not write Dapper calls, factories, reflection
configuration or a mapping method for each ordinary DTO.

Start after `ORM-FOUNDATION`. Final acceptance requires `ORM-TYPES`, `ORM-SCHEMA`
and `ORM-EXECUTION`. Work against the fixed contract fixtures immediately; there
is no dependency on the live schema tool or every provider being implemented.

## Files, targets and ownership

Own these files and their tests under the existing graph scope:

| File/module | Required contents |
| --- | --- |
| `src/Orm/Generation/Korda.Orm.Generators.csproj` | netstandard2.0 analyzer target; C# 15 build; Roslyn Common/CSharp 4.14.0 private build references; no runtime project output reference in applications |
| `RowGenerator.cs` | `IIncrementalGenerator.Initialize`; independent usage/explicit-DTO and AdditionalFiles pipelines |
| `Model/RowPlan.cs`, `Model/MemberPlan.cs`, `Model/ConstructorPlan.cs` | Structurally equatable output models; fully qualified names, exact aliases, types/nullability, conversion IDs and constructor order |
| `Analysis/RowPlanBuilder.cs` | Symbol-to-model projection, constructor selection and accessibility checks |
| `Analysis/TerminalMappingAnalyzer.cs` | Exact known terminal recognition and ORMGEN006/010 diagnostics; no method-name-only matching |
| `Emission/RowFactoryWriter.cs` | Direct Dapper `RowFactory<T>` source; strict tokenization and typed reads |
| `Emission/RegistrationWriter.cs` | Public per-row registrars, compiled markers and sorted EnsureRegistered calls |
| `Emission/SchemaDeclarationWriter.cs` | Tables/fields/keys/optional DTOs from the validated neutral snapshot |
| `Diagnostics/OrmGeneratorDiagnostics.cs` | Exact ORMGEN001–012 descriptors from Design, stable locations and safe messages; Raw defines ORMGEN012's parameter-shape detection |
| `Input/` linked Schema format sources | Reuse the Schema owner's parser/validator/model; register the linked-source dependency |
| `tests/Orm/Generation/` | Real generator-driver tests, compilation fixtures, native consumers and `check.sh` |

The portable source boundary is fixed. `Model/SchemaPlanBuilder.cs` converts a
validated snapshot into neutral row/table models. `Emission/SchemaSourceEmitter.cs`
provides `internal static ImmutableArray<GeneratedSource> Generate(SchemaSnapshot
snapshot)` for declaration-only requests. For requested mappings use the overload
`Generate(SchemaSnapshot snapshot, SchemaMappingContext context)`. Bind the generated
row declarations and their member types against the target compilation first, then
supply neutral portable declaring/member identities and row plans in the context.
A missing context for requested mappings is an error. Test the same schema under two
defining assembly identities (distinct mapping hashes) and verify incremental and
physical output agree within each assembly. In both overloads, `GeneratedSource` is an internal record `(string HintName,
string Text)`. Keep these models and emission files free of Roslyn ISymbol,
Compilation, SyntaxNode and Location values. C# syntax parsing/escaping may use the
fixed Roslyn 4.14 utility APIs; user code is never compiled or executed by this
facade.

The analyzer links `src/Orm/Schema/Model/`, `Format/`, `Generation/` and
`Diagnostics/` portable source files and adds its netstandard IsExternalInit shim.
It does not ProjectReference/load the net11 SchemaModel assembly. SchemaTool
instead references that real net11 assembly and links this generator's neutral
Model/Emission source subset, excluding RowGenerator, Analysis and generator
Diagnostics. Do not reference Generators.dll from SchemaTool: the analyzer contains
a linked copy of SchemaSnapshot, so such a reference would create a second CLR
assembly identity for the same model name. Each host compiles the emitter against
its own one schema-model definition. CI declares both linked-source dependencies.

Schema-generated DTOs have no DbRow attribute: the schema pipeline already has
their row plans and emits mappings directly when requested. Both incremental and
physical generation emit CompiledRow/registrar output from that plan. This prevents
physical generated DTOs from being mapped twice by the attributed-row pipeline.
If physical generated types and an enabled AdditionalFile claim the same schema
or CLR output identity, report ORMGEN009. `KordaOrmGeneration=None` disables only
that AdditionalFile, leaving usage/explicit DTOs and registrar rooting active.

Execution owns `DbRowAttribute`, `DbConstructorAttribute`, `CompiledMapping<T>`,
`Mapping<T>`, shared parameter-layout binding and terminal signatures. Request a
contract amendment if they disagree; do not emit an alternative local version.
The generator owns no driver catalog queries, execution cleanup loop, root
project registry or package producer. The CI owner integrates the proposed
`orm-generator` registration.

`src/Orm/Generation/Raw/**` is an explicit subdirectory ownership exception:
ORM-RAWSQL implements its resolved-symbol parameter discovery, capture model,
anonymous-shape emission and parameter registrar/marker algorithms. ORM-GENERATOR
owns the common incremental driver, its call into that pipeline, normal DTO/row
mapping, shared diagnostic registration and referenced-root integration. There
is one Korda.Orm.Generators analyzer project and one `orm-generator` source module;
the Raw directory does not create a second analyzer or a duplicate source-module
owner. Raw's check action depends on the generator check in one direction. The
generator check uses reviewed C04/C09 Raw stubs and does not depend on the Raw
runtime check; product acceptance later composes the actual modules.

The one compile-time integration seam is fixed. `RowGenerator` is the existing
`public sealed partial` generator class in namespace `Korda.Orm.Generation`.
Its normal Initialize method calls `InitializeRaw(context)` after registering
its own ordinary mapping/schema pipelines. The normal-owner declaration is:

```csharp
static partial void InitializeRaw(
    IncrementalGeneratorInitializationContext context);
```

It has no accessibility modifier, no return value/out parameter and no public
registration API. The Raw owner supplies `Raw/RowGenerator.Raw.cs` in that same
partial class with exactly this implementation:

```csharp
static partial void InitializeRaw(
    IncrementalGeneratorInitializationContext context)
    => Raw.RawBindingPipeline.Initialize(context);
```

`RawBindingPipeline.Initialize(IncrementalGeneratorInitializationContext)` is an
internal static method in namespace `Korda.Orm.Generation.Raw`, owned by Raw.
Without the Raw implementation source, C# erases the optional partial call;
ordinary mapping/schema compilation and acceptance remain independent. There is
no reflection, runtime callback registry, driver interface or dependency on a
completed Raw module. The generator gate includes an isolated normal-source
compilation without `Raw/**`. Raw acceptance and final package acceptance must
include the real partial implementation, execute Raw generation and verify its
registrar output; an omitted hook cannot pass those gates. Graph acceptance is
Raw → Generator, never Generator → Raw.

## Fixed annotation and closed-row registration contracts

Execution owns `MappingAttributes.cs`; the generator consumes these exact public
attributes in `Korda.Orm.Execution`:

```csharp
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Struct,
    AllowMultiple = false, Inherited = false)]
public sealed class DbRowAttribute : Attribute { }
[AttributeUsage(AttributeTargets.Constructor, AllowMultiple = false, Inherited = false)]
public sealed class DbConstructorAttribute : Attribute { }
[AttributeUsage(AttributeTargets.Property | AttributeTargets.Field,
    AllowMultiple = false, Inherited = false)]
public sealed class DbColumnAttribute : Attribute
{
    public DbColumnAttribute(string? alias = null) => Alias = alias;
    public string? Alias { get; }
    public string? ConversionId { get; set; }
}
[AttributeUsage(AttributeTargets.Property | AttributeTargets.Field,
    AllowMultiple = false, Inherited = false)]
public sealed class DbIgnoreAttribute : Attribute { }
[AttributeUsage(AttributeTargets.Assembly, AllowMultiple = true)]
public sealed class DbCompileRowAttribute : Attribute
{
    public DbCompileRowAttribute(Type rowType) => RowType = rowType;
    public Type RowType { get; }
}
[AttributeUsage(AttributeTargets.Assembly, AllowMultiple = true)]
public sealed class CompiledRowAttribute : Attribute
{
    public CompiledRowAttribute(Type rowType, Type registrarType, string mappingIdentity)
        => (RowType, RegistrarType, MappingIdentity) = (rowType, registrarType, mappingIdentity);
    public Type RowType { get; }
    public Type RegistrarType { get; }
    public string MappingIdentity { get; }
}
```

`DbCompileRow` is an explicit source input for any supported closed DTO/Row type;
`CompiledRow` is generated evidence for a compiled mapper. The runtime does not
scan either attribute. Public instance properties are mapped unless ignored;
static/indexed properties are not columns. Fields participate only with
`DbColumn`; conflicting ignore/column annotations and hidden duplicate members
fail ORMGEN003. An overriding property replaces its base declaration; a hidden
`new` property is not an override. The selected declaration's mapping annotations
apply. Order inherited members base-to-derived and then by ordinal CLR member
name within each declaring type; constructor parameter order is separate.

Emit an assembly `CompiledRow(typeof(T), typeof(Registrar), mappingIdentity)` marker for every
valid generated DTO and closed Row mapping. DTO registrars are public static
infrastructure classes named `Korda.Orm.Generated.RowRegistrar_<hash>`; hash is the
full lowercase SHA-256 of the row's fully qualified CLR metadata name.
When emitting a fallback mapping for a DTO defined in a different assembly,
append an underscore and the full lowercase SHA-256 of the UTF-8 Roslyn
`Compilation.Assembly.Identity.GetDisplayName()` to its registrar name. Two
independent producers can then emit directly nameable registrars for the same
external DTO. The producer suffix does not enter the mapping fingerprint. Each
has an explicit static constructor containing the sole Mapping<T>.RegisterGenerated call with its identity,
and a public parameterless void EnsureRegistered method marked NoInlining.
The declaring module initializer invokes that registrar. The final consumer also
runs the generator: at compile time it reads pre-existing CompiledRow attributes from its source
assembly and referenced assembly symbols, validates the public registrar method, deduplicates content-equal mapping identities and rejects conflicting rules, and emits direct EnsureRegistered calls in its own module
initializer. Local generated rows feed registration descriptors directly without
asking Roslyn to rediscover another source-output stage. A closed Row marker
points to its corresponding RowMappings<T1,...,TN> type.

These consumer calls are required static reachability, not runtime attribute
scanning. A native negative control showed that registration only in a library
whose helper was optimized away can be absent although the same managed fixture
passes. Do not infer registration retention merely from a referenced DLL or an
output marker. Do not use RunModuleConstructor as a Native AOT repair. A consumer
without the generator must deliberately invoke the public registrar/RowMappings
entry point or pass an explicit static mapping. Normal provider-package use supplies the generator automatically. Public external
DTOs without a producer marker can be mapped in the consuming compilation.
No handwritten registration is required. The analyzer accepts usage-discovered or
explicit closed row plans, referenced-assembly CompiledRow markers, the fixed
Execution scalar set, and explicit mapping overloads. A referenced DbRow marker
alone does not prove its assembly ran the generator. A deliberately handwritten
mapping remains usable through the explicit terminal overload.

For built-in `Row<T1,...,TN>`, N=1..8, the consumer generator collects actual closed
Row symbols from source type syntax and semantic invocation/argument/result types.
Only exact `Korda.Orm.Row` metadata identities count. Inspect nested generic
arguments of `Query`, `Projection`, terminal return types and arguments; never
classify an unrelated class named Row. Reject any remaining type parameter,
unbound generic or unsupported arity. Include explicit
`[assembly: DbCompileRow(typeof(Row<long,string>))]` inputs for generic library
paths where a closed result shape is otherwise absent from consumer source.
Project the closed type names into equatable data and deduplicate by full CLR
metadata identity before emitting registrations.

Execution supplies `public static class RowMappings<T1,...,TN>` for each arity,
with `public static void EnsureRegistered()`. Its explicit static constructor
creates the one matching `RowCompiledMapping<T1,...,TN>` and calls
`Mapping<Row<T1,...,TN>>.RegisterGenerated` once with the closed row identity. Each generated module initializer calls
`RowMappings<closed arguments>.EnsureRegistered()`. Multiple assemblies may make
that call safely; generic static initialization performs the registration once.
Do not weaken ordinary DTO duplicate-registration errors. Without the generator,
an advanced caller may explicitly call this same EnsureRegistered entry point.
A fully generic library helper emits no open registration; a missing eventual
closed mapping fails KORM-MAP-001 before dispatch.

A malformed/open/non-Row DbCompileRow request is ORMGEN001. A known closed terminal
with neither a valid generated registration nor a supported scalar/manual mapping
is ORMGEN006. Duplicate identical hints coalesce; conflicting generated mappings
are errors. Known scalar mappings come from Execution's fixed BCL/nullable list,
with degree one and alias from the actual ResultShape, never a hard-coded Value
alias. This does not advertise a provider codec that the chosen profile lacks.

Source-generated type descriptors call the public SqlTypes factories from
ORM-TYPES. The descriptor CLR type must be exactly typeof(T), its nullability must
agree with nullable value types, and facets must be valid. Built-in scalar types
use `Define<T>(descriptor)`, whose fixed policies include owned byte-array copies.
For an explicit binding, use
`Define<TColumn>(descriptor, declaredStaticSqlTypeMember)` to preserve that
SqlType<TColumn>'s snapshot policy while applying the validated column metadata.
The generated consumer never reads internal Snapshot or calls an internal
SqlType constructor. A generated enum is known immutable and uses
`Define<TEnum>(descriptor, static value => value)`; this is not permission to
assign identity snapshots to arbitrary structs. Complete physical identity is
retained in schema metadata; generated SQL qualifies PostgreSQL/MySQL/MariaDB and
SQLite names with the profile's schema/database alias plus local name. It never
blindly renders all catalog/schema/name identity segments.

An explicit custom binding names a static SqlType<TColumn> member for the final
column carrier/nullability. A nullable custom column supplies a column override
whose ClrTypeName and static member already represent that nullable type; the
application may initialize it with SqlTypes.Nullable or NullableReference. The
offline emitter does not guess whether an unknown CLR name is a struct or class,
generate a runtime generic adapter, or erase nullable-value identity. Built-in
carrier lifting follows the fixed Types table. A mismatched custom closed type is
ORMGEN004; a statically known nullable-to-required mismatch is ORMGEN005. Offline
physical output still requires its ordinary consuming C# compilation; the CLI
does not load application assemblies to perform symbol checks.

Validate the accessible static member's exact closed SqlType<TColumn> declaration.
Do not execute its getter, inspect a callback body, or claim its value contains a
non-null snapshot policy. A valid declaration with a missing runtime policy is
accepted for read-only use; capturing a non-null custom value fails KORM-BIND-005.
The same code applies when a declared snapshot throws; preserve InnerException.
Required input/output null fails KORM-BIND-004. A custom struct containing mutable
references is subject to this rule. Array bindings use an explicitly supplied
typed element snapshot; default array-clone/IsValueType heuristics are forbidden.

## Implement in this order

1. Create the netstandard2.0 analyzer project and compile a trivial generated
   declaration in the SDK 11.0.100 host. Do not reference SDK-local Roslyn DLLs in
   the product project; use the fixed private package references. Keep the
   generator assembly out of application runtime dependency closure.
2. Build the attributed row pipeline with `ForAttributeWithMetadataName` for
   `Korda.Orm.Execution.DbRowAttribute`. Select source declarations only; a
   consumer prefers a referenced valid CompiledRow mapper, otherwise it may emit
   one for an accessible public external DTO. Merge exact semantic usage discovery
   and DbCompileRow hints into the same neutral RowPlan pipeline.
3. Project all symbol information into equatable data immediately. Use a sequence
   comparer for immutable arrays; default `ImmutableArray<T>` reference equality
   is not sufficient. Do not retain a Compilation/Symbol/SyntaxNode in an output
   cache or perform per-keystroke assembly-wide inheritance scans.
4. Implement the fixed constructor algorithm: a unique marked accessible
   constructor, otherwise a unique valid non-parameterless constructor, otherwise
   an accessible parameterless constructor plus complete init/setter assignments.
   A candidate's every parameter must match one mapped CLR member (exact name,
   then unique ordinal-ignore-case fallback), have a compatible declared type and
   not be ref/in/out. Every mapped member not passed to that constructor must be
   assignable. A constructor without SetsRequiredMembers requires generated
   initializer assignments for every C# required member, including any also passed
   as an argument; reject inaccessible required assignments. Exclude record copy constructors. Ambiguity and
   missing required members are errors, not selection heuristics.
5. Build the JSON AdditionalFiles pipeline. Validate/normalize the schema through
   the shared format code. Emit table/type/key declarations and optional rows;
   feed a generated row's neutral model directly into row emission rather than
   relying on a second generator to inspect generated declarations.
6. Emit each compiled mapping independently. `Bind(ResultShape, ProviderServices)`
   validates the declared projection and produces an immutable bound row factory
   with ordered aliases/member indexes/codecs. For each scalar member of known CLR
   type TMember, call `services.ValidateResult(column, member)`. This validates
   the effective read-conversion rule: a null member ID uses the column ID; a
   null column ID uses the member ID; two Ordinal-equal non-null IDs use that ID
   once; two different non-null IDs fail KORM-MAP-002 in Bind before command
   creation. After successful validation compute
   `var effectiveReadConversion = member.ConversionId ?? column.ConversionId`
   and call `services.BindReader<TMember>(column.Type, effectiveReadConversion)`
   once. Store the
   returned `Func<DbDataReader,int,TMember>` in a typed readonly field of that bound
   factory; never look up a codec per row. `Tokenize` validates the actual
   first-row field count and exact alias at each expected ordinal, then writes the
   already-selected member indexes into the runtime token buffer and calls
   `services.ValidateReaderColumn(reader, ordinal, expectedColumn, member)` for
   actual representation checks. `Read` uses cached tokens and the already-bound
   typed delegates, typed locals and one constructor/object initializer. The typed
   delegate alone handles DBNull: a non-null descriptor fails KORM-MAP-003; a
   permitted nullable representation returns default(TMember). The generator does
   not introduce a second null-conversion policy. No reflection, `Activator`, dynamic IL or `Convert.ChangeType` path
   is emitted.
7. Emit the immutable mapping descriptor alongside the factory. Its aliases,
   CLR/nullability requirements and conversion IDs are the execution preflight
   input. Multiple SQL types may map to one CLR type only through the declared
   compatible conversion; do not reject that legitimate case merely because SQL
   IDs differ.
8. Collect only registration descriptors and emit one module initializer in
   ordinal CLR-name order. Call each generated registrar EnsureRegistered; its explicit static constructor
   registers through `Mapping<T>.RegisterGenerated` with its canonical identity. Add the compile-time referenced-registrar roots
   described above; no runtime `Type` dictionary or assembly scan. Compiled mapping descriptors are singletons; bound row factories are immutable
   per-projection/provider values and per-reader token state is local. No global
   shape cache or singleton mutation is introduced.
9. Add exact terminal diagnostics for known closed DTO use. A generic helper
   need not become an interceptor: default mapping lookup remains in the runtime,
   with its missing-map preflight error. An explicit manual-mapping overload is
   accepted without requiring `[DbRow]`.
10. Emit deterministic source, XML comments and escaped names. A hint name is
    formed from a stable metadata ID/hash, not an absolute filesystem path or
    traversal counter. Preserve source/NOTICE attribution for adapted upstream
    algorithms. Do not copy an upstream source tree into the module.

The effective read-conversion algorithm is shared with the Execution scalar,
closed Row, explicit mapping and dynamic-record factories. Apply it to every
generated DTO and nested scalar leaf. Preserve the projection's ID even when a
DTO member has no DbColumn.ConversionId: explicit Cast projections carry
`cast.int16.checked` or `cast.int32.checked`, and aggregates carry their fixed
`aggregate.*` IDs. For a nested scalar leaf, assemble its logical column with the
leaf's conversion ID before validation/binding; copy it from the corresponding
RowColumns entry for a flattened row or NestedJsonMember.ConversionId for a JSON
cell. The latter selects ORM-NESTED's fixed typed JSON decoder/conversion; it is
not lost when a collection is wrapped in another nested shape. Its built-in cast
IDs use checked integer decoding, and aggregate decimal IDs use the declared
decimal-string wire representation. An unknown custom JSON wire conversion is
KORM-NESTED-006 at preflight, not a guessed ordinary scalar decoder. Actual reader
validation still uses its physical column descriptor. Equal IDs do not create two conversion
steps. A custom composed codec requires one explicitly registered ID; two
different metadata IDs never imply composition or precedence. A null effective
ID selects the ordinary strict reader.

Nested mapping is a separate explicit input contract from `ORM-NESTED`.
`NestedRow<T>` requires its declared presence discriminator; `NestedCollection<T>`
requires its explicit payload schema and generated typed decoder. A normal
`[DbRow]` does not imply recursive property scanning or Dapper multi-mapping.
Without the required `[DbNested]`/`Nested.Project<T>`/`Collect<T>` shape descriptor,
a nested property is rejected with ORMGEN004. The nested module owns payload and
presence semantics; this generator emits a call to that statically planned decoder
inside `Read`, without adding a reader loop.

The implementation uses normal `RegisterSourceOutput`, not experimental
`RegisterPreCompilationSourceOutput`, recursive generator execution, a custom
MSBuild compile stage or custom interceptors. Those are researched alternatives,
not tasks still waiting for an architectural decision.

## Exact schema-generated API and name scopes

For generation namespace N, emit `N.Tables`, descriptor wrapper classes in
`N.TableRefs`, result records in `N.Rows`, and declared enum/type metadata in
`N.Types`. `SchemaIdentifierMap` preserves each legal original spelling unless
an explicit override applies. It does not guess singular English words or change
case. For relation name R:

- `N.Tables.R` is a public static get-only property of `N.TableRefs.R`.
- `N.TableRefs.R` is a public sealed class with an internal constructor accepting
  Table, a public get-only Table property, one public get-only Field<TColumn>
  property per visible column, a public `R As(string alias)` method, and a public
  static get-only SchemaRelation Metadata property. As creates a new wrapper over
  Table.As(alias); it keeps every field on the alias's new RelationId.
- Each field is initialized with Table.Column<TColumn>(sqlColumnName, columnType,
  effectiveBinding.CodecId). Preserve the same declared ID in a generated row's
  RowMember; the effective-read rule executes an equal column/member ID once.
  The three-argument Column overload writes ColumnNode.ConversionId, preserving
  custom schema conversions for scalar, Row and derived-table projections too.
- Its default instance calls `Table.Define(qualifiedSqlName, keys)`. Emit each
  real primary/unique column key as TableKeyDefinition(ordered SQL column names,
  IsPrimary, AllNotNull, IsPartial=false). Schema v1 emits only complete simple-column
  keys; it does not pretend a filtered/expression index is such a key. Primary/unique
  semantics and nullable columns come from the snapshot. Hand-declared partial keys
  do not prove presence/cardinality; an
  expression index is never fabricated as a list of simple column names.
- When GenerateRows=true, `N.Rows.R` is a public sealed positional record with
  one parameter/property for each visible column in ordinal order. CLR names
  come from the same column name map; row mapping aliases remain exact original
  SQL column names. Hidden columns stay in Metadata but are not projected into
  the default row. The corresponding table-wrapper fields use those same types.
- Metadata is emitted as immutable constructor data, including ordered keys/FKs;
  the generated application does not parse its schema JSON or connect to discover
  metadata at startup. Unknown/unresolved bindings fail generation.

A wrapper is used as `Sql.Select(Tables.R.Id, Tables.R.Name).From(Tables.R.Table)`;
an alias is `var u = Tables.R.As("u")` followed by fields from u and `.From(u.Table)`.
Do not add a generated inheritance hierarchy, per-table execution facade or
conversion to a different query object. The ordinary generic Query<T> terminal
remains unchanged.

The identifier allocator groups relation names in each Tables/TableRefs/Rows
scope, type names in Types, and columns within their owning relation. Equal column
names in different relations are not collisions. Each input snapshot allocates
its complete scopes deterministically. Collect small output-name claims across
AdditionalFiles before emission; two files claiming the same fully qualified CLR
output name produce ORMGEN003 unless their explicit namespace/name overrides
separate them. Do not rename one according to file traversal order. Reserve Table, As and Metadata,
and record/object member names Clone, EqualityContract, PrintMembers, Deconstruct,
ToString, GetHashCode, Equals, GetType, MemberwiseClone and Finalize. An automatic
name colliding with a reserved/emitted name gets the stable ID hash suffix;
a conflicting explicit override is ORMSCHEMA006. Enum label names use the same
escaping/collision rule within their enum, with identity encoded from owning type
ID plus original label. Their numeric CLR values are zero-based declaration order;
original labels are emitted as an immutable typed value/label array, never inferred
through Enum.GetValues or Enum.Parse. Provider conversion still requires its
explicitly declared static binding.

Emit column descriptors through a private generated generic helper that calls
SqlTypes.Define<TColumn> and uses typeof(TColumn). Its explicit-binding form takes
a SqlType<TColumn> source and calls Define<TColumn>(descriptor, source), retaining
the declared policy. For a custom binding, emit its final ClrTypeName unchanged;
do not append a second nullable marker or infer a different closed type. The
consuming compiler closes TColumn and checks the static member's matching type.
Use the bound static member's declared base descriptor, then apply the schema's
validated facets/nullability and the advanced contract's exact domain/enum/range
identity encoding. A domain does not collapse to the base type's SQL ID just
because its CLR representation is the same. If an explicit binding contradicts
that identity/codec contract, fail validation rather than silently changing it.

Hint names are ASCII role prefixes plus the full lowercase SHA-256 of the stable
schema/CLR metadata identity and `.g.cs`; no absolute path or source traversal
number enters the name. Schema DTO declarations and their mappings belong to the
same target, so their registrars use the unsuffixed row-name hash above.
CLR symbol comparisons and compiled-marker validation still include assembly
identity. Two different referenced types that cannot be named unambiguously by
the emitted fully qualified C# name fail ORMGEN001; no arbitrary winner is selected.

## Nested and custom-codec boundary

For a flat DTO, each logical member has one physical column. For nested results,
use the exact Contracts ResultShape.Members, ResultMember and
NestedShapeDescriptor declarations in ORM-NESTED. Match the DTO's logical member
count/names to Members; Columns remains the physical reader layout. DbNested
requires the explicit RequiredRow/OptionalRow/Collection contract. Collection
scalar elements are valid and use one-cell row arrays. Parent factories generate
private ReadChild methods and typed ChildReadPlan values, with no call to a
standalone child's Tokenize. Respect the fixed external-child accessibility error
and physical-versus-logical nullability distinction; presence0 skips all child
getters. Call NestedJsonDecoder with a generated static element reader for the
single collection payload. No runtime member scan or object JSON deserializer is
introduced.

The bound plan contains a validator RowMember for each physical leaf. A presence
discriminator uses the synthetic metadata
`new RowMember(physicalOrdinal, physicalColumn.Alias, typeof(long), false)`.
Its fixed Int64 transport is emitted as an explicit BIGINT/INTEGER/SIGNED cast
according to the profile; the logical presence values remain 0 and 1.
A flattened child column uses that child's scalar CLR type/nullability and
effective conversion ID. Tokenize passes these leaf entries to
ValidateReaderColumn with the unchanged physical ResultColumn. It never supplies
an outer NestedRow<T> or ImmutableArray<T> member as a scalar codec request.
The collection payload binds
`services.BindReader<ReadOnlyMemory<byte>>(physicalColumn.Type, "nested.payload.utf8")`
and uses a synthetic RowMember with that carrier, required nullability and the
same conversion ID for physical validation. Preserve the profile's actual
json/jsonb/text SQL identity in physicalColumn.Type. Its closed provider codec
returns privately owned strict UTF-8 bytes to NestedJsonDecoder; required DBNull
fails KORM-MAP-003. The decoder's byte limit bounds accepted payloads, not the
provider's earlier text/buffer allocation. Logical
nonnull child binding does not replace the nullable physical descriptor used to
validate an outer-joined payload.

Generation validates a custom SqlTypeMember's static symbol, its closed SqlType<T>
type, the target CLR type, and the explicit conversion declaration's syntax. It
cannot prove an arbitrary runtime ProviderServices configuration contains that
codec. ORMGEN004 applies to statically known mismatches or a missing required
conversion declaration. A complete declaration whose selected provider has no
closed codec fails execution preflight with KORM-MAP-002 before command creation. A declared conversion whose
body subsequently fails is KORM-TYPE-005; required DBNull remains KORM-MAP-003. Do not load application plugins or execute user code in the
generator/schema tool to manufacture a compile-time guarantee.

## Required fixtures and exact expected outcomes

| Fixture | Expected result |
| --- | --- |
| `RecordCtor` with `(long Id, string Name, long? Score)` | Compiled factory invokes that constructor; a database NULL produces `null`, never 0 |
| `InitClass` with public init properties | Compiled object initializer; no runtime setter reflection |
| `MarkedConstructor`, `AmbiguousConstructor`, `RequiredWithoutSetsRequiredMembers` | Unique valid mark succeeds; two candidates/marks fail ORMGEN002; required members compile with complete initializer assignments |
| `PrivateNested`, `AbstractRow`, `OpenGenericRow` | ORMGEN001, no executable mapper |
| `WrongCodecSymbol`, `NullableToRequired`, `DuplicateAlias` | Static SqlType<T>/CLR mismatch gives ORMGEN004; known nullable-to-required mismatch gives ORMGEN005; duplicate alias gives ORMGEN003 |
| `MissingRuntimeReadCodec` | Declared fixture.missing conversion compiles; BindReader lookup fails exactly KORM-MAP-002 before CreateCommand |
| `SchemaSnapshotPolicy` | Generated custom column uses Define<TColumn>(descriptor, declared member); mutate the original mutable object/array after capture and observe the copied value. Snapshot counter is 1 per captured non-null element and remains unchanged through Render/Bind/Execute. |
| `CustomSnapshotMissing`, `StructWithMutableReference`, `SnapshotThrows` | A valid static SqlType<T> declaration without a policy compiles for result-only use; non-null capture fails KORM-BIND-005 even for a struct. A throwing policy retains its exception as InnerException; CreateCommand calls=0. |
| `NullableCustomSnapshotBinding`, `WrongSnapshotBindingSymbol` | An explicit final SqlType<Money?> member preserves the lifted Money policy and bypasses it for null. A missing/inaccessible/wrong closed static type member fails ORMGEN004; a known nullability mismatch fails ORMGEN005. |
| `SchemaColumnReadConversion` | A declared binding ID reaches ColumnNode, ResultColumn and generated RowMember. Scalar, closed Row, DTO and a derived-column projection receive the same effective ID; the DTO path does not execute it twice. |
| `ProjectionReadConversion` | An ordinary DTO with short Small/int Medium and no member conversion IDs consumes projection IDs cast.int16.checked/cast.int32.checked; each BindReader receives the corresponding ID and reads values 123/456. Repeat through supported scalar, closed Row and generated nested scalar-leaf plans; no custom member annotation is required. |
| `AggregateReadConversion` | A nullable decimal DTO member without a conversion ID receives projection ID aggregate.int-sum.decimal; BindReader receives that exact ID once, and an all-NULL integer SUM remains null. |
| `MemberOnlyReadConversion`, `MatchingReadConversions`, `OrdinaryReadWithoutConversion` | A registered fixture.identity.int64 codec receives member-only ID or equal member/column IDs; its counter increments exactly once for each materialized value. With both IDs null, BindReader receives null and uses the ordinary reader. |
| `ConflictingReadConversions` | A single scalar leaf with column ID cast.int16.checked and member ID fixture.other.int16 fails exactly KORM-MAP-002 in Bind, even when both codecs are individually registered; BindReader calls=0 and CreateCommand calls=0. Run for a one-member DTO and a nested one-member row. |
| `NestedJsonReadConversion` | A collection's Int32 scalar cell retains cast.int32.checked in NestedJsonMember.ConversionId and decodes 456 through the fixed checked decoder. Wrapping that collection in another nested row preserves the ID; an unknown custom JSON wire conversion fails KORM-NESTED-006 before CreateCommand. |
| `NestedPhysicalTransport` | The generated plan binds the presence leaf as long and the collection payload as ReadOnlyMemory<byte> with nested.payload.utf8. No scalar codec is requested for NestedRow<T>/ImmutableArray<T>; payload SQL NULL fails KORM-MAP-003, and presence 0 skips every child getter. |
| `PhysicalAndIncrementalSameSchema` | ORMGEN009; no duplicate C# types/factories emitted |
| `UnconstructibleMappingTerminal`, `RuntimeTypeTerminal` | ORMGEN006 and ORMGEN010; valid discoverable DTOs now auto-generate, no reflection fallback |
| `SchemaNoExecution` | Pure table/field/DTO generation compiles with core only; requesting mappings fails ORMGEN008 |
| `ReorderedProjection`, `UnexpectedActualOrder`, `DuplicateActualColumn`, `MissingActualColumn` | A reordered declared projection gets a corresponding bound plan; any actual ordinal/alias mismatch against that plan fails before first materialization |
| `WrongShapeEmptyResult` | Declared preflight errors still fail; an otherwise valid descriptor with an empty actual reader does not claim runtime schema-drift detection |
| `ExternalModelsGenericTerminal`, `ExternalAnnotationWithoutCompiledMarker` | Consumer SG roots the DTO registrar across a generic helper; an annotation without emitted mapping evidence fails ORMGEN006 at known closed use |
| `LibraryOnlyRegistrationNegative`, `ConsumerRegistrarRoots` | Managed-only success must not be counted as Native AOT retention; consumer-emitted direct roots pass the native case with no handwritten registrar call |
| `ClosedRowTwoAssemblies`, `ClosedRowHint`, `OpenRowHint`, `ManualRowRegistration` | Same closed shape registers once across assemblies; an explicit closed hint works; an open hint fails ORMGEN001; explicit EnsureRegistered works without SG |
| `ScalarArbitraryAlias`, `ScalarNullable`, `UnknownScalar` | Supported scalar accepts the declared one-column alias/nullability; unknown CLR scalar needs an explicit mapping |
| `IncrementalUnrelatedEdit`, `OneRowEdit`, `InputReorder` | Unchanged row outputs are cached; only affected row/registration data changes; canonical order is byte-stable |
| `NoGenerator`, explicit static mapping | Query and execution work through the documented manual overload; no analyzer is a runtime dependency |

The native fixture must use a real database and run fixed/dynamic WHERE, changed
parameter counts, nullable data, expanded/empty lists, two result types, buffered
async, streaming early disposal, cancellation before execution, and a borrowed
transaction/rollback. The local generator fixture uses a small test-only ProviderServices adapter with
closed SQLite scalar codecs from ORM-SQLITE-DRIVER's declared table, over the real
pinned Microsoft.Data.Sqlite connection and the common Execution factory. It does
not require the production provider task to finish, and does not count as that
provider's acceptance. Inspect emitted factories and actual runtime dependency
files. The research's 21-check native slice is evidence of feasibility, not a
replacement for these product fixtures.

## Local commands, CI selection and completion

The task creates and runs these entry points from the product root:

```sh
bash tests/Orm/Generation/check.sh
python3 eng/ci/impact.py origin/main --output artifacts/orm-generation-plan.json
```

`check.sh` builds the actual generator, runs driver/diagnostic/incremental tests,
compiles positive and expected-negative consumers, publishes and executes the
selected Linux native fixture, and returns nonzero on any unexpected diagnostic
or fallback. It must not count a build-failed consumer as a runtime pass. Native
publish warnings are reviewed and treated as failures unless a specific justified
baseline is explicitly part of the contract; no blanket trimming suppression.

Register the generator's source, tests, linked Schema inputs and exact consumers.
A generator change reaches generated native consumers and package acceptance;
a provider-local codec change does not rebuild unrelated providers. Ordinary
prose edits select no product build. Final package-asset acceptance belongs to
`ORM-PACKAGE` and consumes the exact nupkg, not this task's project references.

Stop after its reviewed implementation PR and the declared checks. Do not redesign
terminals, publish packages, add a runtime mapper fallback or start migration.


## Precompiler schema staging and extended closed shapes

Keep ordinary DTO/RowFactory/registrar generation as specified. The independent
Precompile host uses the same neutral SchemaSourceEmitter to provide schema types
before its semantic analysis; it does not rely on an ordinary generator seeing
another generator's output. Compiler and SchemaTool reference the real net11
SchemaModel and link only the neutral emitter subset; they never reference the
netstandard analyzer DLL with its source-linked duplicate model types.

Implement the exact CompiledSchemaAttribute protocol from compile-time-design
section4.5 for generated source and referenced model assemblies. Emit bounded
16384-UTF16-unit chunks of the existing SchemaSnapshotCodec canonical schema JSON,
without splitting a surrogate pair, with exact count/index/hash metadata. Do not
invent a second envelope or serialized member-map format: the host reconstructs
member identities from that same snapshot using the shared schema identifier
allocator and declaration emitter. Attribute identity and the resolved producer
assembly are mandatory, including attributes retained in reference assemblies.
The host reads those attributes through Roslyn metadata, never Assembly.Load or a
schema property getter. Generated schema static accessors retain explicit trusted
initialization/barrier semantics; an arbitrary user Field-returning getter is not
proof of static structure. Physical CLI output uses the identical declaration and
metadata emitter.

When the build package owns physical schema emission, only the successfully owned
schema inputs are marked KordaOrmGeneration=None before generated editorconfig
metadata is collected. The host preserves their original mode for its own input.
Normal DTO/registrar generation remains enabled, including final-consumer roots
for generated compiled plans. A failed physical stage stops Csc; it cannot continue
with both schema generators disabled. Design-time analysis adds the same schema
in memory and leaves normal IDE Compile/generator inputs intact.

Extend closed Row registration/mapping to arities1–22 and explicit N shape rules
from precompile-coverage. Add GEN-23 same-round SG blindness versus physical/in-memory
schema stage; GEN-24 no duplicate schema plus retained DTO registrar; GEN-25
cross-assembly schema chunks/hash/symbol mapping; GEN-26 stale/ambiguous/spoofed
same-name metadata diagnostics; GEN-27 source-defined type identity; GEN-28 row22/N
and compiled final-consumer mapping roots. These are required normal build/package
consumer cases, not a request for a second runtime mapper.

## Fourth-round usage discovery and generated mapping identity

Add `Discovery/ResultUsageDiscovery.cs`, `Discovery/GenericRowDemandGraph.cs`,
`Discovery/ReferencedMappingResolver.cs` and `Model/MappingIdentity.cs` within this
task's existing generator tree. Execution owns RegisterGenerated and the shared
attributes; do not create generator-private versions of those public contracts.

1. Use a cheap invocation/type-syntax filter followed by exact IOperation/symbol
   matching for Fluent Project/results, compiled terminals, Raw results, Batch
   result declarations and Multi read types. Extract closed generic result symbols.
   Merge them with source DbRow and assembly DbCompileRow inputs.
2. Inspect referenced CompiledRow markers through Roslyn only. Validate closed CLR
   type, public registrar/method, cohort and mapping identity. Prefer an equivalent
   producer mapper; if absent, permit public external DTO construction using the
   same accessibility/constructor/init/required-member algorithm as local DTOs.
3. For source-local generic helpers, record only row-type demands from recognized
   operations. Propagate substitutions through semantically resolved direct calls
   with a visited worklist; stop at a fixed point. An opaque referenced helper or
   a still-open type requires an explicit closed hint or mapper. Do not perform
   reflection, arbitrary call-graph execution or optimistic generic construction.
4. Project symbols to equatable RowPlan data before caching. Compute the precise
   length-prefixed UTF-8 SHA-256 descriptor identity specified in Design generation-
   integration.md, omitting consumer/path/time identities. Emit one mapper/root
   per equivalent descriptor. Conflicting rules for the same T are diagnostics.
5. Emit RegisterGenerated(mapping, identity). Execution atomically accepts an equal
   existing generated entry without replacement; different identities or strict
   handwritten registrations conflict. Keep Register strict and explicit mapper
   terminal overloads available.
6. Emit both strict Fluent Bind and Raw BindRaw using the same immutable CLR member
   plan and Dapper RowFactory base. Raw's actual-reader alias matching and provider
   binder seam are defined by ORM-RAWSQL; no second reflection mapper is permitted.
7. Raw anonymous parameter shapes use the original converted-from IOperation type
   and static generated binder/exemplar mechanism owned by ORM-RAWSQL. This pipeline
   remains active when SQL precompilation is Off and can also serve Batch/Multi.

Add native positive cases for unannotated local and external class/record/struct,
init/required construction, closed generic DTO, local generic helper substitution,
producer-owned registration, two independent equivalent consumers and Raw/Multi
return types. Build two separate libraries that each request a fallback mapper
for the same external DTO. A final Native AOT consumer referencing both must
compile its direct root and observe their one equivalent mapping. Negative cases cover inaccessible construction, ambiguity, missing
open/opaque demand, conflicting fingerprints and wrong registrar signatures.
Exercise concurrent equivalent initialization and verify one immutable winning
entry; ordinary duplicate strict Register must still fail.

Run these through the existing `bash tests/Orm/Generation/check.sh` command and native
consumer fixtures, with Auto and Off. No new start dependency is imposed on Raw
or Multi: develop against C04/C09 fixtures, then use actual modules at the final
integration acceptance dependency. This task stops after its owned generator and
roots pass; it does not implement the compiler host, provider or product migration.

Also consume the Raw-owned CompiledRawBindings registrar/inventory markers. Emit
direct final-consumer EnsureRegistered calls for those parameter registrars; never
name an external anonymous type or scan runtime attributes. The parameter shape
registry remains distinct from the generic DTO Mapping<T> slot.

### A02 integer value carriers

Emit closed A02 integer parameter writers and result readers using declared SQL identity and actual integral wire metadata. Cover widened literal/expression result metadata, typed NULL and range errors for all four profiles.
