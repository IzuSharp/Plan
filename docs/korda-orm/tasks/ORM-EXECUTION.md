# ORM-EXECUTION — mature runtime adapter and exact invocation lifecycle

Status: `planned_candidate`; product implementation is not authorized by this plan.

## Fixed decision, inputs and dependencies

Implement the graph-pinned Design `implementation-spec.md` section 7 and contracts
ORM-C01/C03/C04/C06/C07/C08/C09 version 0.4.0, using Dapper.AOT **1.1.0** runtime unchanged.
Read `mature-execution.md`, `generation-integration.md` and
`compile-time-design.md` section 5. Do not implement a Korda
ordinary single-command execution loop, ordinary single-result row loop, worker
pool, connection pool, retry policy or reflection mapper. The bounded Batch and
MultipleResults leaves own the reviewed C09 adapter exception described below. Original DynamicParameters interception is a proved
control/optional compatibility route; the default consumes typed layout cells.

Start after ORM-FOUNDATION supplies the declarations and deterministic fakes below.
Acceptance requires ORM-TYPES, ORM-RENDER and ORM-SCHEMA, with the actual frozen
descriptor/value, template/binding and neutral schema contracts. Foundation's
declaration scaffolding permits parallel implementation; it does not replace
those behavioral acceptance dependencies.
Providers and generators develop independently against this packet; a real
provider is not required to run this module's fault/lifetime tests. Integration
later composes all real leaves. Shared signature changes return to Foundation's
contract owner before editing consumers.

## Owned files and exact responsibilities

| File under `src/Orm/Execution/` | Required content |
| --- | --- |
| `Korda.Orm.Execution.csproj` | net11.0/C#15; references Contracts, Types, Language, Rendering, SchemaModel and Dapper.AOT 1.1.0; no provider, Java/C++/Rust or Roslyn reference |
| `CommandOptions.cs` | Immutable timeout record from implementation-spec; validation helper |
| `ProviderServices.cs` | Infrastructure declarations below, provider capability and codec validation boundary |
| `ProviderCodecCatalog.cs`, `ProviderCodecCatalogBuilder.cs`, `ProviderCodecs.cs` | The one immutable execution codec registry and exact closed interfaces below; no parallel registry in Types or AdvancedTypes |
| `AssemblyInfo.cs` | Explicit InternalsVisibleTo for Korda.Orm.PostgreSql, Korda.Orm.Sqlite and Korda.Orm.MySql; no wildcard or friendship granted to consumer-generated assemblies |
| `BoundArguments.cs` | The immutable runtime argument carrier below; no SQL parser or untyped required object[] |
| `LayoutCommandFactory.cs` | One derived Dapper CommandFactory; typed value visitor, exact occurrence binding and defensive local-command cleanup |
| `OrmSession.cs` | Owned/borrowed connection context, immutable provider/profile/options, session lease and disposal |
| `InvocationLease.cs` | Atomic Idle/Active/Disposed state machine; no queue, semaphore wait or scheduler |
| `QueryExecutionExtensions.cs` | Query/BoundCommand/ReturningMutation typed result terminals and explicit mapping overloads below |
| `MutationExecutionExtensions.cs` | Nonquery Mutation/BoundMutation Execute and ExecuteAsync, using the same lease/consumption protocol |
| `MappingAttributes.cs` | Exact DbRow/DbColumn/DbConstructor/DbIgnore/DbCompileRow/CompiledRow/DbNested declarations from generator/nested packets |
| `ScalarCompiledMapping.cs`, `BuiltInMapping.cs`, `RowMappings.cs`, `DynamicRecordCompiledMapping.cs` | Closed scalar, explicit dynamic-record and Row1–22/N registration below |
| `SingleUseStream.cs` | Lazy forwarding wrapper, one enumerator, no overlapping MoveNextAsync, exactly-once forwarded disposal |
| `Mapping.cs` | Generic static registration slot, immutable CompiledMapping and RowMember contracts |
| `Metadata/ISchemaCatalogReader.cs`, `Metadata/SchemaReadOptions.cs` | The schema acquisition interface agreed with ORM-SCHEMA; reference the neutral Schema types without allowing discovery inside the generator |

Own common files immediately under `src/Orm/Execution/`, its `Compiled/` and
`Metadata/` subdirectories, and corresponding `tests/Orm/Execution/` cases. Do not
claim `Execution/Batch/`, `Execution/MultipleResults/` or `Execution/Raw/`, or their
separate `tests/Orm/Batch/`, `tests/Orm/MultipleResults/` and `tests/Orm/RawSql/` roots.
Those independently accepted leaves compile into the same Execution assembly.
Register this task as `orm-execution-core`; `orm-execution` is the aggregate.
Do not use recursive core routing that captures those leaf paths. The foundation/CI owner maintains root
projects and registration files. Do not edit providers, generator emitters,
renderers or historical native engines. The metadata interface adds a real SchemaModel
project dependency; the shared module registry must record it before acceptance.

## Exact infrastructure declarations

These names and signatures are fixed. Constructors that admit executable arguments
are internal where indicated; public infrastructure is exposed for generated and
advanced handwritten static mappings, not required in ordinary application code.

```csharp
namespace Korda.Orm.Execution;

public sealed record ProviderCapabilities(
    bool AsyncIo, bool InFlightCancellation, bool Savepoints);

public sealed record BoundArguments(
    TemplateId TemplateId,
    ImmutableArray<ParameterOccurrence> Occurrences,
    ParameterValues Values);

public sealed record RowMember(int Index, string Alias, Type ClrType,
    bool IsNullable, string? ConversionId = null);

public abstract class ProviderServices
{
    public abstract SqlProfile Profile { get; }
    public abstract ProviderCapabilities Capabilities { get; }
    public abstract void ValidateConnection(DbConnection connection,
        DbTransaction? transaction);
    public abstract Dapper.CommandFactory<BoundArguments> Commands { get; }
    public abstract void ValidateParameter(SqlTypeDescriptor type);
    public abstract void ValidateValue<T>(SqlType<T> type, T value,
        ParameterOccurrence occurrence);
    public abstract void ValidateResult(ResultColumn column, RowMember member);
    public abstract Func<DbDataReader, int, T> BindReader<T>(
        SqlTypeDescriptor sourceType, string? conversionId = null);
    public abstract Func<DbDataReader, int, DynamicCell> BindDynamicReader(
        SqlTypeDescriptor sourceType, string? conversionId = null);
    public abstract Func<DbDataReader, int, DynamicCell> BindRawDynamicReader(
        DbDataReader reader, int ordinal);
    public abstract void ValidateReaderColumn(DbDataReader reader, int ordinal,
        ResultColumn expected, RowMember member);
}

public abstract class ParameterEncoder
{
    public DbParameter Create<T>(DbCommand command, SqlType<T> type,
        T value, ParameterOccurrence occurrence)
        => Create(ParameterTarget.For(command), type, value, occurrence);
    public abstract DbParameter Create<T>(in ParameterTarget target, SqlType<T> type,
        T value, ParameterOccurrence occurrence);
    public abstract DbParameter CreateOutput<T>(in ParameterTarget target, SqlType<T> type,
        ParameterDirection direction, T input, ParameterOccurrence occurrence);
}

public interface IProviderWriteCodec<T>
{
    void ValidateType(SqlTypeDescriptor type);
    void ValidateValue(SqlType<T> type, T value, ParameterOccurrence occurrence);
    DbParameter Create(DbCommand command, SqlType<T> type, T value,
        ParameterOccurrence occurrence)
        => Create(ParameterTarget.For(command), type, value, occurrence);
    DbParameter Create(in ParameterTarget target, SqlType<T> type, T value,
        ParameterOccurrence occurrence);
}

public interface IProviderReadCodec<T>
{
    void ValidateType(SqlTypeDescriptor sourceType);
    void ValidateColumn(DbDataReader reader, int ordinal,
        ResultColumn expected, RowMember member);
    Func<DbDataReader, int, T> Bind(SqlTypeDescriptor sourceType);
}

public sealed class ProviderCodecCatalog
{
    internal ProviderCodecCatalog(
        ImmutableDictionary<SqlTypeId, ImmutableArray<ProviderWriteEntry>> writes,
        ImmutableDictionary<ProviderReadKey, ImmutableArray<ProviderReadEntry>> reads);
}

public sealed class ProviderCodecCatalogBuilder
{
    public ProviderCodecCatalogBuilder(ProviderCodecCatalog? basis = null);
    public ProviderCodecCatalogBuilder AddWrite<T>(SqlTypeId id,
        IProviderWriteCodec<T> codec);
    public ProviderCodecCatalogBuilder AddRead<T>(SqlTypeId id,
        string? conversionId, IProviderReadCodec<T> codec);
    public ProviderCodecCatalog Build();
}

public sealed class LayoutCommandFactory : Dapper.CommandFactory<BoundArguments>
{
    public LayoutCommandFactory(ParameterEncoder encoder, ProviderServices services);
    public override DbCommand GetCommand(DbConnection connection, string sql,
        CommandType commandType, BoundArguments args);
    public override void AddParameters(in Dapper.UnifiedCommand command,
        BoundArguments args);
    public override void UpdateParameters(in Dapper.UnifiedCommand command,
        BoundArguments args);
    public override bool CanPrepare { get; }
    public override bool TryRecycle(DbCommand command);
}

public abstract class CompiledMapping<T>
{
    protected CompiledMapping(ImmutableArray<RowMember> members);
    public ImmutableArray<RowMember> Members { get; }
    public abstract Dapper.RowFactory<T> Bind(
        ResultShape shape, ProviderServices services);
    public abstract Dapper.RowFactory<T> BindRaw(ProviderServices services);
}

public static class Mapping<T>
{
    public static void Register(CompiledMapping<T> mapping);
    public static void RegisterGenerated(CompiledMapping<T> mapping, string mappingIdentity);
    public static CompiledMapping<T> Get();
}
```

The project imports System, System.Data, System.Data.Common,
System.Collections.Generic, System.Collections.Immutable, System.Threading,
System.Threading.Tasks and Korda.Orm. BoundArguments
is constructed internally by the terminal from an already validated BoundCommand.
It is not an alternative public API for bypassing validation. The generic value
visitor is the Contracts-owned `IParameterValueVisitor.Visit<T>(SqlType<T>, T,
ParameterOccurrence)` seam; ParameterValues dispatches a validated occurrence to
its concrete typed cell. Scalar occurrences use ElementIndex=-1; expanded lists use
their zero-based frozen element index. The encoder returns a fully configured,
not-yet-added DbParameter. LayoutCommandFactory adds it once to the command.

ProviderCodecCatalog is the only execution registry. Its internal constructor takes
the two already frozen entry maps produced by Build. ProviderWriteEntry and
ProviderReadEntry are the internal abstract closed-wrapper bases in ProviderCodecs.cs;
ProviderReadKey is the internal readonly record struct `(SqlTypeId Id,
string? ConversionId)`. It has no public mutation or
runtime assembly discovery. Builder is single-owner and may be built only once;
Add/Build after Build fails InvalidOperationException carrying KORM-TYPE-001.
An empty/invalid SQL ID, an empty non-null conversion ID, null codec, duplicate
registration or otherwise inconsistent entry fails during construction with
KORM-TYPE-001. Do not replace an existing entry. A basis copies the immutable
entries; it never changes the original catalog or a running session.

Implement write storage as a map from SqlTypeId to an immutable array of closed
entry wrappers, and read storage from `(SqlTypeId, string? ConversionId)` to such
an array; compare ID strings Ordinal. Each AddWrite<T>/AddRead<T> constructs a
closed wrapper and checks existing bucket entries with the invariant matching
generic interface. Register T and Nullable<T> separately when both are supported;
reference nullable annotations share the same runtime T and the codec uses the
descriptor's logical nullability. Each wrapper records typeof(T) solely as declared
carrier metadata and implements its validation/Bind adapters statically. There is
no dictionary keyed by Type, MakeGenericType, assembly scan or untyped value
conversion. A duplicate same-kind `(SQL ID, conversion ID if read, closed T)`
fails even when the codec instance is identical. Build freezes owned arrays/maps;
registered codec objects must themselves be immutable and thread-safe.

The internal wrapper protocol is fixed as follows. Implement sealed WriteEntry<T>
and ReadEntry<T> subclasses with readonly Codec fields/properties; ClrType returns
typeof(T), and ValidateDescriptor/ValidateColumn forward to that closed codec.
ReadEntry<T>.BindDynamic first requires sourceType.ClrType==typeof(T), binds the
typed delegate once, constructs the already validated SqlType<T>, then returns
`(reader,ordinal) => DynamicCells.Create(type,read(reader,ordinal))`.

```csharp
internal readonly record struct ProviderReadKey(SqlTypeId Id, string? ConversionId);
internal interface IWriteEntry<T> { IProviderWriteCodec<T> Codec { get; } }
internal interface IReadEntry<T> { IProviderReadCodec<T> Codec { get; } }
internal abstract class ProviderWriteEntry
{
    internal abstract Type ClrType { get; }
    internal abstract void ValidateDescriptor(SqlTypeDescriptor type);
}
internal abstract class ProviderReadEntry
{
    internal abstract Type ClrType { get; }
    internal abstract void ValidateDescriptor(SqlTypeDescriptor sourceType);
    internal abstract void ValidateColumn(DbDataReader reader, int ordinal,
        ResultColumn expected, RowMember member);
    internal abstract Func<DbDataReader, int, DynamicCell> BindDynamic(
        SqlTypeDescriptor sourceType);
}
```

Add the following exact internal catalog methods: `GetWrite<T>(SqlTypeId)` returns
IProviderWriteCodec<T>; `GetRead<T>(SqlTypeId,string?)` returns
IProviderReadCodec<T>. Both first look up their ID bucket, then accept exactly one
matching invariant IWriteEntry<T>/IReadEntry<T> and return its Codec. Missing write
is BIND-005; missing/wrong-closed read is MAP-002. Also implement non-generic
`GetWrite(SqlTypeDescriptor)` returning ProviderWriteEntry and
`GetRead(ResultColumn,RowMember)` returning ProviderReadEntry: scan the same selected
bucket for its declared ClrType, with the effective read ID rule below. These are
descriptor preflight/Tokenize dispatch helpers, not runtime generic construction.
The three named provider leaves are explicit friend assemblies of Execution;
application-generated factories continue to use
public ProviderServices methods. ValidateParameter/ValidateResult use the same
closed wrappers and their declared carrier metadata before binding; they do not
build another registry. Codecs implement ValidateType/ValidateValue and Bind;
the leaf only supplies driver/family/transaction/profile policy around them.

BindDynamicReader uses the chosen read wrapper's statically constructed dynamic
adapter, admissible only when its closed T equals the scalar descriptor carrier.
It calls the same cached typed read delegate and then DynamicCells.Create with
that typed descriptor. Custom converters to a different DTO carrier are not an
implicit DynamicRecord representation. ValidateReaderColumn dispatches the selected
wrapper's ValidateColumn once per physical ordinal during Tokenize. There is no
registry lookup in per-row Read. SQLite retains its required per-row storage
validation inside the delegate.

Types supplies typed immutable StaticConversion values and explicit Compose;
AdvancedTypes supplies neutral typed value/conversion factories, including its
JsonCodec<T>, and never references Execution's provider-codec interfaces. Provider
leaves wrap those known conversions in their closed execution codecs. Neither
Types nor AdvancedTypes owns another mutable
execution registration table. Provider default catalogs register the documented
closed scalar/nullable/advanced families directly; custom registrars add known
closed instances through this builder. All values reaching a write codec have
already passed the SqlType-attached snapshot policy in Contracts.

Fix the internal Contracts seam as `internal interface IParameterValueVisitor`
with `void Visit<T>(SqlType<T> type, T value, ParameterOccurrence occurrence)`.
ParameterValues exposes `internal void Accept(ParameterOccurrence occurrence,
IParameterValueVisitor visitor)` to the declared friend assemblies. It resolves
SlotId through the frozen lookup, selects the scalar cell or frozen list element,
checks the occurrence's exact descriptor/index, and calls that cell's generic
Accept. Missing/type/index failures retain BIND-001/002/003. This method neither
creates a command nor boxes the stored T into a required object protocol.

CompiledMapping stores immutable member metadata, not a live reader or session.
Manual Register uses Interlocked.CompareExchange against null and remains strict;
a duplicate manual or missing registration is KORM-MAP-001. Generated registration
uses one atomic immutable registration record containing mapping and identity.
RegisterGenerated with the same nonempty canonical identity is idempotent across
assemblies/concurrent callers; a different identity, or collision with an explicit
manual registration, fails KORM-MAP-001. Do not compare registrar class names.
`CompiledRowAttribute(Type rowType, Type registrarType, string mappingIdentity)`
carries the exact generator-owned canonical fingerprint. Manual Register does not
become idempotent. The full identity algorithm is in ORM-GENERATOR and Design
generation-integration. Bind compares the DTO's logical degree/member names
against ResultShape.Members, not the physical Columns length. Match exact aliases,
CLR/nullability and explicit conversion metadata, calling ValidateResult on scalar
leaves. Acquire each known member T's closed BindReader<T> delegate once and store
it in the immutable bound factory. Tokenize validates the entire physical column
count/order/aliases and invokes ValidateReaderColumn once per physical ordinal.
Read calls the stored typed delegates and performs no catalog lookup. Provider
codec entries implement statically closed IProviderReadCodec<T> interfaces indexed
by SQL identity/explicit conversion, with safe generic-interface checks; no runtime
generic type creation is involved. The factory is bound to this projection's
order/provider policy.
No global Type dictionary, assembly scan, MakeGenericType or unbounded shape cache
is allowed. Generated mappings are singletons; bound factories are invocation-local.

Resolve the effective read ConversionId before calling BindReader. If
RowMember.ConversionId is null, use ResultColumn.ConversionId; if the column ID is
null, use the member ID; if both are non-null and Ordinal-equal, use that one ID
once. Two different non-null IDs fail KORM-MAP-002 in Bind before command creation.
There is no implicit composition, override or second execution of equal IDs.
ValidateResult applies this exact rule, and generated/manual scalar, Row, DTO and
dynamic-record factories pass the effective ID to BindReader/BindDynamicReader.
A custom composed codec may be registered under one explicit ID; two independent
metadata IDs never imply such a composition. An expression's built-in aggregate
or cast ID therefore works with an ordinary DTO member that has no attribute ID.
For nested scalar leaves use the logical column assembled by ORM-NESTED while
retaining that leaf's explicit conversion metadata; outer physical validation
continues to inspect the actual column representation.

The nested transport seam is fixed: an optional-row presence column is logical
Int64 and its lowering emits an explicit BIGINT/INTEGER/SIGNED cast for the
profile. Validate it with a synthetic scalar RowMember whose CLR type is long,
not the outer NestedRow<T>. A collection's physical column keeps its actual
profile json/jsonb/text SQL identity and uses the result read ID
`nested.payload.utf8`. Its synthetic RowMember is required ReadOnlyMemory<byte>
with that same ID; the generated factory binds
`BindReader<ReadOnlyMemory<byte>>(physical.Type,"nested.payload.utf8")` once.
The dedicated provider codec returns owned strictly encoded UTF-8 and does not
construct DTOs or change ordinary JSON/JSONB codec acceptance. The generated
bounded decoder then consumes those bytes. Required DBNull is MAP-003, malformed
Unicode conversion is TYPE-005, and malformed JSON/budget/shape errors retain
the exact NESTED diagnostics. MaxBytes limits accepted payload, not an assertion
that the provider avoided buffering the server's larger response beforehand.
Tokenize uses synthetic per-physical-leaf metadata, never an outer collection
or nested-row CLR type as the physical scalar validator member.

The built-in result IDs `cast.int16.checked` and `cast.int32.checked` are fixed
for explicit Cast expressions targeting logical int16/short or int32/int, including
their nullable variants. They are copied from the final CastNode into result
metadata and selected through the rule above. They are not parameter codecs and
do not authorize implicit narrowing of an ordinary column or arithmetic result.
MySQL/MariaDB/SQLite read their declared signed Int64/INTEGER representation and
perform checked Int16/Int32 conversion; PostgreSQL reads the native Smallint/Integer
produced by its SQL cast. A wrong declared ID/T/storage fails MAP-002, a required
DBNull fails MAP-003, and an executed checked overflow fails TYPE-005 with the
original OverflowException. Native server cast errors propagate unchanged.
Promoted arithmetic returns logical Int64/Double/Decimal with null ConversionId
and its ordinary strict reader; it does not acquire a cast narrowing exemption.

Add these overloads to the implementation-spec terminals for a deliberate manual
mapping without modifying Mapping<T>'s registered default:

```csharp
public static List<T> ToList<T>(this BoundCommand<T> command, OrmSession session);
public static List<T> ToList<T>(this BoundCommand<T> command,
    OrmSession session, CompiledMapping<T> mapping);
public static Task<List<T>> ToListAsync<T>(this BoundCommand<T> command,
    OrmSession session, CompiledMapping<T> mapping,
    CancellationToken cancellationToken = default);
public static IAsyncEnumerable<T> StreamAsync<T>(this BoundCommand<T> command,
    OrmSession session, CompiledMapping<T> mapping,
    CancellationToken cancellationToken = default);
```

Diagnostic classification is exact: an unavailable parameter codec is BIND-005;
an unavailable result codec, unknown read ConversionId or wrong closed result T
is MAP-002. A known conversion that executes and fails (including checked result
overflow) is TYPE-005. A required DBNull is MAP-003. Unsupported pure advanced SQL
operations are TYPE-004. Do not select whichever error code is convenient.

The reader delegate is the sole DBNull/null-conversion owner. It checks IsDBNull,
uses the validated logical nullability and explicit conversion policy, returns the
closed nullable T or fails MAP-003 for a required value. Generated Read does not
repeat a second IsDBNull/default-value policy. For optional nested rows, physical
payload columns are nullable but the logical child need not be: presence0 skips
its getters entirely; presence1 invokes the child's strict logical delegates.
Only the outer factory Tokenize checks the full physical reader. Nested group
relative offsets, width and collection JSON-cell arity follow ORM-NESTED's exact
ResultMember/NestedShapeDescriptor declarations; no child standalone factory
retokenizes that reader.

### Scalar and typed-row registration

The initial built-in scalar family is bool, short, int, long, ulong, float, double, decimal,
string, byte[], Guid, DateOnly, TimeOnly, DateTime and DateTimeOffset, plus Nullable<T>
for those value types. Recognition alone does not assert provider support: the
chosen SQL descriptor/codec must still validate. Unsupported CLR T has no implicit
scalar mapper. ScalarCompiledMapping<T>.Members is Empty as the one explicit
exception to DTO degree matching. Its Bind requires exactly one logical Scalar
member with physical width1, takes that invocation's actual alias, creates a
RowMember(0,alias,typeof(T),canAcceptNull) and follows ValidateResult/BindReader.
Value-type nullability is fixed by closed T; string/byte[] nullable annotations are
runtime-erased, so their scalar nullability follows the declared Field/ResultMember
SQL nullability. No fixed alias named Value is invented.

Mapping<T>.Get first returns an already registered mapping. Otherwise it accesses
BuiltInMapping<T>.Instance through an explicit static constructor, testing T only
against the fixed typeof(...) whitelist and DynamicRecord. The known scalar branch
constructs ScalarCompiledMapping<T>; the DynamicRecord branch selects the fixed
DynamicRecordCompiledMapping. Publish the default with Interlocked.CompareExchange,
retaining an already manually registered mapping rather than overwriting it.
Unknown T remains MAP-001. This is a statically reachable generic path for a
no-generator consumer, not an Execution-assembly module initializer or runtime
member/type discovery. Explicit Register still rejects a duplicate registration.

DynamicRecord is the deliberate runtime-selected-field output from Contracts.
DynamicRecordCompiledMapping.Bind admits only scalar logical members, each width1,
with contiguous complete physical coverage and exact declared aliases. It creates
one RowMember per descriptor and prebinds BindDynamicReader for each column. Each
provider implements that method by a closed scalar codec entry producing a typed
DynamicCell<T>; an unsupported result SQL/CLR cell fails MAP-002 before execution.
No runtime-created CLR record type or required object[] protocol appears. Tokenize
uses the same physical shape/storage validation. Read invokes the cached delegates,
constructs one owned DynamicCell array and freezes it into DynamicRecord with its
immutable shape. Nested dynamic members are outside this initial entry and fail
explicitly. The same mature Dapper row loop executes it.

Known Row arities1–22 have `RowMappings<T1,...,TN>.EnsureRegistered()`. A single
static constructor for each closed helper calls Mapping<Row<...>>.Register once;
EnsureRegistered triggers it and is otherwise empty. Consumer generated module
initializers call these helpers, allowing the same Row closure in several consumer
assemblies without competing duplicate registrations. A handwritten no-generator
consumer can call the same helper. Ordinary DTO registration remains strict and a
duplicate still fails MAP-001. The generator discovers closed Row shapes or the
explicit assembly DbCompileRow hint; it never scans assemblies at runtime. The
final consumer generator emits direct EnsureRegistered calls for required Row
closures and for known DTO registrar symbols from referenced CompiledRow metadata.
A library module initializer alone is not sufficient Native AOT rooting; the
consumer's explicit static call path must survive trimming. Do not use
RuntimeHelpers.RunModuleConstructor as a substitute. Follow the generator packet's
exact input-hint/output-marker/registrar declarations.

### Schema acquisition interface

`Metadata/ISchemaCatalogReader.cs` and `Metadata/SchemaReadOptions.cs` contain the
following exact declarations. They import Korda.Orm.Schema's portable model types;
selection/override application is SchemaSnapshotTransform.Apply once, not a second
provider-specific interpretation.

```csharp
namespace Korda.Orm.Execution.Metadata;

public sealed record SchemaReadOptions(SqlProfile Profile,
    ImmutableArray<SchemaNameFilter> Includes,
    ImmutableArray<SchemaNameFilter> Excludes,
    SchemaGenerationOptions Generation,
    ImmutableArray<SchemaOverride> Overrides,
    UnresolvedTypePolicy UnresolvedTypes = UnresolvedTypePolicy.Error);
public interface ISchemaCatalogReader
{
    Task<SchemaSnapshot> ReadAsync(DbConnection connection,
        SchemaReadOptions options, CancellationToken cancellationToken = default);
}
```

The caller supplies an open connection with no concurrent operation or caller
transaction. The adapter borrows it and reads catalogs only; it cannot Open/Close,
attach databases, issue DDL/SET, begin/commit/rollback a transaction or acquire
credentials. SchemaTool owns explicit connection opening and atomic file output.
Provider packets fix catalog SQL and ORMSCHEMA008 coherence behavior. This shared
interface is in Execution because its signature is ADO.NET, while SchemaModel
remains portable and provider/ADO-free.

Transactions are explicit provider/ADO.NET objects. The baseline introduces no
Korda transaction engine: callers begin/commit/rollback/savepoints on their driver
transaction and pass it to Borrow. Own does not infer an ambient transaction.

## Parameter adapter algorithm

Use the upstream [CommandFactory](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT/CommandFactory.cs)
factory protocol and [Command<T>.GetCommand](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT/CommandT.cs),
with the following exact adaptation:

1. Reject a non-Text command type before CreateCommand. The public infrastructure
   constructor is `LayoutCommandFactory(ParameterEncoder
   encoder, ProviderServices services)`. Store those immutable references; do not keep a live command, visitor
   or per-command mutable state on the factory singleton.
2. GetCommand creates `connection.CreateCommand()` into a local variable. Inside
   try, assign SQL and CommandType.Text, then call `Bind(DbCommand, BoundArguments)`.
3. Bind iterates Occurrences in ascending contiguous Ordinal. Visit each logical
   typed cell (or frozen list element) and call encoder.Create<T>. Add the returned
   parameter exactly once. Repeated logical slots create repeated physical
   parameters according to the final template; never deduplicate by label or scan
   SQL. PG names are empty and positional; other provider names are p0 onward.
4. Catch an initialization exception, attempt Dispose on the locally owned
   command, retain a second cleanup exception in `primary.Data["KordaCleanupException"]`,
   and rethrow the primary with its original stack. A failing Dispose must not
   replace the binding failure. Do not include parameter values in diagnostic data.
5. AddParameters(in UnifiedCommand, args) selects its public Command or
   BatchCommand and forwards through the C09 ParameterTarget overload. Neither
   case dereferences Command! blindly. The ordinary Runtime call keeps its
   original path; the explicit native coordinator invokes the same target binder
   directly. UnifiedCommand constructors remain internal and are never called.
6. No command caching in this baseline: CanPrepare=false and TryRecycle=false.
   UpdateParameters clears the collection and calls Bind; do not promise an
   in-place update optimization that has not been measured and accepted.

`Bind(DbCommand command, BoundArguments args)` creates one private sealed
`BinderVisitor(command, encoder)` for this invocation and calls
`args.Values.Accept(occurrence, visitor)` for each occurrence. BinderVisitor stores
only that command/encoder; its generic Visit calls
`command.Parameters.Add(encoder.Create(command,type,value,occurrence))`.
The preflight counterpart stores only ProviderServices and calls ValidateParameter
then ValidateValue<T> with the same occurrence. Neither visitor is shared between
invocations. In the cleanup catch, attaching a second Dispose exception is
best-effort: if `primary.Data` itself rejects the attachment, keep the original
binding exception and stack rather than replacing it with that metadata failure.

Pure Bind validation precedes this provider visitor. Preserve the five-argument
ParameterOccurrence constructor and its additional init Constraint metadata.
Use the Contracts-owned ParameterConstraintValidator.Validate<T>(SqlType<T>, T,
ParameterOccurrence); do not copy its rules into Execution or providers. None
adds no value restriction. NonNegativeInt64 applies only to the marked direct
frame parameter occurrence: a negative value is BIND-005, an unknown constraint
or incompatible carrier/descriptor is BIND-002. The same slot may also occur
without that constraint. No snapshot, conversion, codec or user callback runs in
this pure check. Ordinary Bind runs it at the original binding boundary;
execution/provider checks may repeat it defensively but cannot become its first
later validation point.

The catch covers failures inside LayoutCommandFactory.GetCommand only. Upstream
Command<T>.GetCommand subsequently sets Connection, Transaction and CommandTimeout
before handing ownership to its query state; a failure in those later setters is
outside this catch. The declared drivers use fresh commands, validated association/
timeout values and no external concurrent connection mutation. Do not claim
arbitrary adversarial DbCommand setter cleanup is repaired, add a command proxy or
fork the execution loop to broaden that statement without a separate contract.

StaticConversion and codec validation/conversion callbacks must be pure,
deterministic and side-effect-free. Mutable custom values are snapshotted before
this phase. ValidateValue and defensive Create validation may call the same pure
helper more than once; no mutable pre-encoding cache or guessed effectful callback
protocol is introduced.

The selected typed-cell → generic-visitor → provider-encoder seam is statically
reachable. Provider leaf implementations create typed NpgsqlParameter<T> or normal
ADO.NET parameters; normal Value assignment may box T. Do not introduce dynamic
IL or runtime generic construction to avoid boxing.

## Terminal and session state machine

OrmSession stores the borrowed/owned connection, optional caller transaction,
profile, provider services and validated CommandOptions. Own/Borrow call
services.ValidateConnection(connection,transaction) during construction; terminal
preflight calls it again to detect a completed/reassociated transaction. Each leaf
uses a static `is` check for its driver connection/transaction and same-instance
Transaction.Connection; no driver reference is added to Execution. A wrong driver,
completed transaction (Connection=null) or association fails EXEC-001 before a
DbCommand is created. Its state is one integer:
0=Idle, 1=Active, 2=Disposed. `TryEnter` uses CompareExchange(0→1); state 1 fails
KORM-EXEC-002 and state 2 fails ObjectDisposedException. Release changes 1→0.
DisposeAsync changes 0→2; state 1 fails KORM-EXEC-003 without changing it. On a
successful 0→2 transition dispose the connection only when owned. Never dispose
a caller transaction.

Expose the pure generated-code dispatch predicate
`public static bool OrmSession.MatchesCompiledProfile(OrmSession? session, SqlProfile candidate)`
from the existing session owner. Compare the complete immutable metadata and the
two non-null provider rules by reference. Return false on a missing session or
missing rules. Do not invoke service getters or the terminal preflight from this
predicate. Cover independently built equivalent factory profiles, different
settings, metadata-only profiles and rules from a different provider. The
predicate may return a metadata match for a disposed session; the selected
terminal performs its ordinary disposal/cancellation checks.

Each BoundCommand and BoundMutation has one private, shared InvocationState with atomic unused=0,
consumed=1; it is a class, not a publicly cloneable record. A template can Bind
again to create a fresh invocation. Profile compatibility compares family, version interval and placeholder style,
then Settings sorted by StringComparer.Ordinal and compared key/value by Ordinal.
Never use record/default ImmutableDictionary reference equality for profiles.
Semantically identical independently constructed profiles must match. The terminal
sequence is fixed:

1. Validate non-null public arguments and session not disposed; throw on a
   pre-cancelled caller token without consuming the invocation.
2. For Query<T> or ReturningMutation<T>, RenderAndBind using the session profile
   and captured/explicit values. For BoundCommand<T>, use its existing immutable template unchanged.
3. Validate profile/version/settings and basic immutable metadata. Complete the
   pure binding phase before resolving/preparing codecs or result mapping: check
   every template.ListParameters shape first, including Count=0, then scalar and
   element occurrences with their Constraint metadata. Check slots/types, exact
   list counts and nullable/facet policies. A typed visitor then walks the
   validated occurrence layout and calls
   services.ValidateParameter(type.Descriptor), then ValidateValue<T>(type,value,
   occurrence) before admission/CreateCommand. Each provider shares its closed
   codec validation helper with Create<T>; this adds no SQL scan or command.
   Validate the connection/transaction association and bind the explicit/default
   CompiledMapping to the result descriptor.
4. Acquire the session lease. TryConsume the BoundCommand once. If consumption
   fails, release the session lease and throw KORM-EXEC-006; never retry or silently
   recreate the invocation. Errors before admission leave an unused command usable.
5. Create BoundArguments and call
   `DapperAotExtensions.Command(connection, transaction, sql, CommandType.Text,
   timeout, services.Commands)`. Map null timeout to -1, explicit 0 to unlimited,
   positive values unchanged; negative public values are KORM-EXEC-001.
6. Buffered sync invokes QueryBuffered(args, boundFactory); async invokes
   QueryBufferedAsync(args, boundFactory, cancellationToken: token). Await the
   upstream operation without replacing its loop. Release the session lease in
   finally after the runtime has cleaned up its operation.

An explicit source Bind or RenderAndBind has already performed its pure list and
occurrence checks before any later terminal argument/session expression. Preserve
that earlier exception boundary. TerminalInternalBind retains the sequence above,
including session/disposed/pre-cancel checks before its pure validation. These
are different source boundaries; moving all validation to one late provider call
does not preserve them.

ListParameterShape(Slot, ElementType, Count) is retained by every rendered/static
template even when lowering an empty list removes every SQL placeholder. Its
ListParameters array and each occurrence Constraint participate in layout identity,
FromCompiled metadata and template hashing. BoundArguments still receives the
already validated physical occurrences/values; do not invent an empty-list
DbParameter or infer required list presence only from physical occurrences.

Passing a transaction associated with another connection is KORM-EXEC-001 before
command creation. Provider exceptions propagate unchanged unless a specified
Korda shape/conversion failure adds safe context with the original InnerException.
A timeout is not caller cancellation; a successful command after a cancellation
race remains a successful provider outcome, not proof that the request had no effect.

### Lazy streaming wrapper

Constructing StreamAsync acquires no connection/command/session lease. Its first
GetAsyncEnumerator atomically claims the wrapper (another claim fails KORM-EXEC-004)
and retains the method token plus enumerator token. If both are cancellable and
different, create one linked CancellationTokenSource owned by this enumerator;
otherwise forward the effective token without a linked source.

On first MoveNextAsync run the terminal preflight/admission sequence, then obtain
the upstream QueryUnbufferedAsync enumerator. Use a separate atomic move flag to
reject overlap with KORM-EXEC-005. Await/forward MoveNextAsync and Current; reset
the move flag in finally. Do not copy or prefetch rows, queue work, or implement a
replacement read loop. At EOF, failure or DisposeAsync, forward upstream disposal
once, release the session lease once, and dispose the linked token source once.
Dispose before the first move acquires no command and consumes no BoundCommand.
Concurrent Dispose while a move is outstanding fails KORM-EXEC-005; the caller must
await the move then dispose. Disposal is idempotent after successful terminal cleanup.

### Declared SQL without Fluent composition

The Rendering-owned SqlTemplates.Declare<T>(sql,profile,occurrences,result) and
DeclareMutation(sql,profile,occurrences), plus the exact overloads accepting
listParameters after occurrences, supply validated value-free templates to these
same endpoints. The original overloads pass an empty ListParameters array; list
occurrences require an explicit matching shape, including zero arity. They
validate structural layout/profile/list-shape/result metadata;
the exact SQL text is a caller-declared escape and is not parsed or claimed to
match its placeholder/statement semantics. The declared-sql-v2 fingerprint domain
includes exact SQL bytes, profile, layout, ListParameters, each occurrence's
Constraint and result metadata. A no-Fluent/no-generator consumer can Bind such a
template and pass a deliberate handwritten CompiledMapping to ToList/ToListAsync/
StreamAsync. The fourth-round Raw leaf adds the separate caller-text facade and static
argument-capture front end, then joins this same typed codec/session/factory seam.
It does not fabricate a Fluent AST or bypass the session lease.

### Nonquery mutations

Mutation is the shared abstract handle, implemented by InsertBuilder/UpdateBuilder/
DeleteBuilder. A nonquery render produces RenderedMutationTemplate; binding returns
BoundMutation with the same private one-use state. Implement the fixed terminals
`Execute(this Mutation, OrmSession) : int`,
`ExecuteAsync(this Mutation, OrmSession, CancellationToken=default) : Task<int>`,
and the corresponding two overloads for BoundMutation. Use the exact pre-cancel,
validation, lease, consumption and finally order above, omitting result mapping.
Then call upstream `Command<BoundArguments>.Execute(args)` or
`ExecuteAsync(args, cancellationToken)`. Return its affected count unchanged; no
implicit generated-key SELECT, count reinterpretation or automatic retry.

ReturningMutation<T> is a separate typed result handle. Its renderer produces the
ordinary RenderedTemplate<T>/BoundCommand<T> and ToList/ToListAsync/StreamAsync
follow the same generated mapping path as Query<T>. A returning statement does
not also invoke Execute or confuse affected count with returned row count.

The generated RowFactory validates actual count/order/aliases/types in Tokenize
before its first materialized row. Empty results skip Tokenize in the upstream
runtime and return empty. Do not add a hidden schema-only query or alter the mature
loop to make a different empty-result promise.

## Exact execution diagnostics

Use the shared exception/data contract and these fixed messages. Replace only
quoted metadata placeholders; never insert SQL parameter values or credentials.

| Code / reason | Message |
| --- | --- |
| EXEC-001 | `Execution profile, provider, transaction, or timeout is incompatible with this invocation.` |
| EXEC-002 | `The session already has an active operation.` |
| EXEC-003 | `The session cannot be disposed while an operation is active.` |
| EXEC-004 | `This stream can be enumerated only once.` |
| EXEC-005 | `Stream operations cannot overlap.` |
| EXEC-006 | `This bound invocation has already been consumed. Bind the template again.` |
| MAP-001 missing | `No compiled mapping is registered for '{type}'.` |
| MAP-001 duplicate | `A compiled mapping is already registered for '{type}'.` |
| MAP-002 | `Result member '{alias}' at ordinal {ordinal} does not match the declared shape.` |
| MAP-003 | `Column '{alias}' at ordinal {ordinal} cannot produce required type '{type}'.` |

The full stored codes have the `KORM-` prefix. Public null/negative argument
errors remain ArgumentException/ArgumentOutOfRangeException with the corresponding
code in Data["KordaCode"]. Cancellation remains OperationCanceledException; do not
convert it into one of these generic errors. Conversion diagnostics retain their
more specific TYPE/NESTED code where their owning contract defines one.

## Deterministic acceptance cases

Use the actual Dapper runtime with tracking ADO.NET fakes; they must exercise its
real public methods, not a fake copy of Dapper. Also publish/run the fake consumer
as Native AOT, because typed visitors and generic registration are part of the seam.

| Case | Required exact assertion |
| --- | --- |
| EX01 | Missing slot→BIND-001; conflict/type→BIND-002; arity→BIND-003; required null→BIND-004; missing codec/snapshot→BIND-005; CreateCommand count remains zero |
| EX02 | Same slot twice creates two parameters with equal typed values; distinct same-label slots preserve different values; order equals occurrence ordinal |
| EX03 | Scalar ElementIndex=-1 and list 0..n-1 visit the correct typed cells; long/string/long?/array closures compile/run natively |
| EX04 | Timeout null leaves fake default 30; 0 sets 0; 7 sets 7; negative fails before creation |
| EX05 | Base upstream binding fault reproduces its pre-handoff gap; adapted GetCommand disposes once and rethrows original; second Dispose fault is attached without replacing it |
| EX06 | Reader failure, Tokenize failure, required NULL and conversion failure invoke normal runtime cleanup; verify real provider behavior separately for any cleanup failure during that phase |
| EX07 | Borrowed open/closed and owned connection behavior matches the state machine; no caller transaction is disposed |
| EX08 | Busy session→EXEC-002, active Dispose→EXEC-003, repeated enumerator→EXEC-004, overlapping MoveNext/Dispose→EXEC-005, repeated BoundCommand→EXEC-006 |
| EX09 | Pre-cancel leaves command unused; early break consumes it and releases the session; rebinding the same template creates a new executable invocation |
| EX10 | Duplicate/missing Mapping<T>→MAP-001; reordered valid projection binds its own factory; width/alias/type mismatch→MAP-002 before wrong row; required NULL→MAP-003; column cast/aggregate ID is used without a member ID, equal IDs run once, different non-null IDs fail MAP-002 before CreateCommand |
| EX11 | Stream never enumerated/disposed before first move: zero CreateCommand; complete/early/error streams release exactly once and permit next fresh invocation |
| EX12 | Assembly references contain no provider driver, generator/Roslyn runtime, old native engine or reflection fallback |
| EX13 | Mutation/BoundMutation Execute and ExecuteAsync invoke actual mature nonquery runtime, preserve affected count/transaction and consume once; ReturningMutation uses the typed query path only |
| EX14 | Scalar alias follows ResultShape; nullable scalar NULL remains NULL; unsupported T fails; two assemblies EnsureRegistered for the same Row closure succeed once while duplicate DTO Register fails |
| EX15 | DynamicRecord with runtime-selected known scalar columns uses typed cells and strict alias/order; unsupported cell/nested shape fails; one logical nested member spans several physical columns; optional presence0 skips strict child getter, presence1 required NULL fails MAP-003; collection physical width1 differs from JSON element arity |

EX01/EX03 also cover catalog construction: duplicate write/read closed entries
fail TYPE-001; short and short? entries coexist; a wrong closed read T fails
MAP-002 rather than falling back; a derived catalog leaves its basis unchanged;
Build consumes the builder; configured callbacks remain static known generic
closures in the native consumer. These cases do not create a second execution
registry in the test harness.

## Commands, routing and stop

Create `tests/Orm/Execution/Korda.Orm.Execution.Tests.csproj` as an executable
contract/fault runner and `tests/Orm/Execution/check.py` accepting `--mode managed`
and `--mode native`. Both modes run all cases specified here, including EX01–EX15,
EX24–EX40; native publishes net11.0/linux-x64 with
PublishAot and warnings-as-errors, runs the produced executable and asserts dynamic
code is unsupported. `--mode managed` supports fast local development; it is not
substituted for native acceptance.

```sh
python3 tests/Orm/Execution/check.py --mode managed
python3 tests/Orm/Execution/check.py --mode native
python3 eng/ci/impact.py origin/main --output artifacts/plan.json
```

Register module `orm-execution-core` with its nonoverlapping source/test roots and project/link
inputs. Source changes select generator/provider/integration/package consumers;
its own fake tests start no database. Packet changes in Plan select document-link
checks only. Product compilation never moves into document CI.

Stop after the specified adapter, generic mapping, lifecycle and fault gates pass.
Do not introduce an alternative execution engine, publish packages, cut over or
remove historical code. A contradiction in the shared interface is a contract
change, not permission for an implementer to redesign a parallel module.


## Compiled argument factories and common execution lifecycle

Implement the exact compile-time-design section5 declarations under
src/Orm/Execution/Compiled/: PreparedParameterWriter.cs,
CompiledArgumentValidator.cs, CompiledArgumentFactory.cs, CompiledQuery.cs, CompiledCommand.cs and
CompiledPreparedEntry.cs. Add ProviderServices.PrepareWriter<T>(SqlType<T>) and
its existing-catalog resolution seam. The compiler emits subclasses through public
APIs; consumer friendship is forbidden. These are closed adapters to original
Dapper.AOT, not a new execution loop.

Prepared writers consume private CapturedParameter<T> through Execution's existing
Contracts friendship. Default token BIND-001, descriptor conflict BIND-002, missing
codec BIND-005; all direct Validate calls precede session admission/CreateCommand.
PreparedParameterWriter.Validate calls public ParameterCapture.Validate(in token,
occurrence) before its closed codec's ValidateValue. That helper delegates to the
same pure constraint validator used by ordinary Bind. It never captures again.
Add creates one parameter per fixed occurrence without resnapshotting. The factory
base reuses the local GetCommand cleanup, selects public UnifiedCommand.Command
or BatchCommand through ParameterTarget without calling its internal constructor,
and keeps CanPrepare/TryRecycle false. PreparedParameterWriter.Add retains its
DbCommand overload as a forwarder to the new in-ParameterTarget overload.

OrmSession owns the exact weak-key compiled-plan metadata cache in the Design.
Keys identify the actual immutable profile/layout plan and services/catalog, never
TArgs alone. Prepared entries retain no request values/reader/command. A metadata
lock serializes cache preparation only; database concurrency still fails at the
existing lease, with no new queue. Disposal drops the table.

Implement the exact public delegate
`CompiledArgumentValidator<TArgs>(in TArgs args) where TArgs : struct`.
CompiledQuery's constructor is `(template, validateArguments, createFactory,
mapping = null)` and CompiledCommand's is `(template, validateArguments,
createFactory)`, with the exact types from Design. The generated static validator
contains only pure typed-token/occurrence checks; it requires no ProviderServices.
After session/disposed/pre-cancel checks, profile selection and basic metadata,
invoke it before any prepared-entry cache/factory/mapper preparation. Only then
resolve prepared writers, bind mapping and call the factory's provider validation,
followed by admission. A missing codec must not outrank an earlier pure Bind
constraint failure. The plan retains the static delegate, never invocation values.

For explicit Param/ListParam inputs, consume the public frozen-cell API at the
original binding point: ParameterValues.GetCaptured<T>(Param<T>),
GetCapturedElement<T>(ListParam<T>, expectedCount, elementIndex), and
ValidateCapturedList<T>(ListParam<T>, ListParameterShape). The shape overload
checks the template's ElementType as well as exact frozen count; its normalized
shape.Slot is not the caller lookup key. Always retain and use the original
handle.Id. The count-only ValidateCapturedList overload remains public, but
generated binding uses the shape overload. Missing/type/count failures retain
BIND-001/002/003. Count=0 still requires a present frozen empty list and performs
no element read. No method exposes raw T, enumerates again or snapshots again.

Only a proved complete single-use binding region can replace an original
BoundCommand/BoundMutation with the compiled endpoint's fresh private invocation.
Escaped, reused or unproved ownership retains the original bound object and its
EXEC-006 consumption semantics; Auto records ORMPC003 and Require rejects it.
Execution must not provide a shortcut that silently grants those objects a fresh
invocation. The source boundary's earlier pure checks may repeat later because
they are side-effect-free; snapshot/user callbacks may not repeat.

Both ordinary and compiled buffered/nonquery Task facades use a non-async outer validation/admission
method and one shared async completion helper. Capture/preflight exceptions remain
synchronous; the returned Task covers upstream asynchronous completion and finally
cleanup. Buffered compiled calls have a fresh private invocation. Streaming keeps
lazy first-MoveNext admission, frozen tokens, one enumerator, overlap rejection,
linked cancellation and exactly-once forwarded cleanup.

Add DdlExecutionExtensions.Execute/ExecuteAsync for DdlCommand using the existing
nonrow template/bound command contract; CompiledCommand is its generated endpoint.
Return the driver's nonquery integer/sentinel unchanged. Extend closed Row1–22/N
mapping as the coverage contract requires, without changing DTO reflection policy.

Add EX24 public generated factory consumer signatures; EX25 default/mismatched
capture before CreateCommand; EX26 profile/layout/catalog cache separation;
EX27 no captured-value retention; EX28 compiled and ordinary synchronous preflight
versus async completion failures; EX29 compiled lazy stream lifetime/overlap;
EX30 original command-initialization/Dispose fault through the compiled factory;
EX31 DDL sentinel; EX32 no runtime AST/render/layout discovery in a compiled call.
Accept the runtime infrastructure with real Types/Rendering/Schema, not a dependency
on the completed compiler frontend; compiler integration joins in its own tasks.

| Added case | Required observation |
| --- | --- |
| EX33 | Direct frame Param=-1 fails BIND-005 during pure binding before codec preparation or CreateCommand; unknown/wrong-carrier Constraint fails BIND-002; the same value with Constraint=None remains ordinarily valid |
| EX34 | Prepared writer and ordinary typed Bind use the shared pure validator; repeated pure checks run no snapshot/conversion/codec callback |
| EX35 | GetCaptured/GetCapturedElement reuse existing frozen tokens; original handles identify cells, repeated SQL occurrences retain one snapshot, mutation of original source does not change stored data |
| EX36 | ListParameters Count=0 requires a present correctly typed frozen empty list even when Parameters is empty; missing/type/nonempty actual count fail BIND-001/002/003 before provider preparation |
| EX37 | Shape-overload ElementType mismatch fails BIND-002 despite matching list count; normalized template Slot is never used to look up the original caller cell |
| EX38 | Explicit Bind/RenderAndBind failure prevents a later side-effectful session argument from running; TerminalInternalBind keeps its original pre-cancel-before-bind order |
| EX39 | Pure validator failure precedes a missing/throwing codec factory; result mapper/cache preparation and command count stay zero |
| EX40 | Reusing/aliasing/escaping a BoundCommand cannot gain fresh ownership through compilation; original second consumption fails EXEC-006, and only proved single-use regions may eliminate its wrapper |

These are new implementation acceptance obligations. They were not executed by
the bounded research prototype's previously recorded 210 Native assertions.

### Fixed transport identity in template preflight

MySQL/Maria profiles require the literal setting
`command_transport=mysqlconnector.text` together with `rules_version=0.3.0`.
The existing immutable SqlProfile carries it through normal and compiled templates;
no new template member or runtime dialect dependency is introduced. Validate the
complete profile and the provider's fixed fresh-command/CanPrepare=false contract
before admission, connection command creation or parameter writes. Missing or
changed transport is KORM-EXEC-001. Add positive runtime/compiled frame-parameter
fixtures and negative missing/changed-setting fixtures with command-create count
zero. A caller cannot enable Prepare while retaining the same accepted profile.


## Fourth-round C09 shared infrastructure — exact owner

This section is the authoritative complete shared seam for Batch, MultipleResults
and Raw. They are directories in the same `Korda.Orm.Execution` assembly, with
independent CI modules and tests; do not create new public product packages or
circular project references. Core accepts Types/Rendering/Schema; Batch accepts
Core/Types/Rendering; MultipleResults accepts Core/Batch; Raw accepts Core and
MultipleResults for its grid conveniences. Each new leaf can start with Foundation
contracts/fakes. BatchPlan is `public sealed partial class BatchPlan`: Batch owns
its nonquery engine and unmapped reader acquisition; MultipleResults owns
`MultipleResults/BatchPlan.Results.cs`. `ExecutionCommand.QueryMultiple` is an
extension in `MultipleResults/ExecutionResultExtensions.cs`. Core never calls a
leaf during ordinary Query/Execute. Raw argument classes implement the internal
closed interface below; Batch has no dependency on RawParameterBindings.

### Common entry, target and provider capability declarations

```csharp
public readonly struct ParameterTarget
{
    public static ParameterTarget For(DbCommand command);
    public static ParameterTarget For(DbBatchCommand command, ProviderServices services);
    public DbParameterCollection Parameters { get; }
    public DbParameter CreateParameter();
}

public sealed record ParameterNameRules(bool Named, bool Positional, StringComparer Comparer);

public sealed record ProviderExecutionCapabilities(
    bool NativeBatch, bool MultipleResults, bool StoredProcedures,
    bool OutputParameters, bool InputOutputParameters,
    bool PerCommandRecordsAffected);

// Add to ProviderServices, retaining all existing members:
public abstract ParameterEncoder Parameters { get; }
public abstract ParameterNameRules GetParameterNameRules(CommandType commandType);
public abstract ProviderExecutionCapabilities GetExecutionCapabilities(DbConnection connection);
public abstract int GetDefaultCommandTimeout(DbConnection connection);
public abstract DbParameter CreateBatchParameter(DbBatchCommand command);
public abstract void ValidateOutput<T>(SqlType<T> type, ParameterDirection direction);
public abstract T ReadOutput<T>(DbParameter parameter, SqlType<T> type);
public abstract Func<DbDataReader, int, T> BindRawReader<T>(
    DbDataReader reader, int ordinal, RowMember member);
public abstract Func<DbDataReader, int, DynamicCell> BindRawDynamicReader(
    DbDataReader reader, int ordinal);

public sealed class ExecutionCommand
{
    internal ExecutionCommand(string sql, SqlProfile profile, CommandType commandType,
        CommandOptions options, IExecutionArguments arguments, ExecutionResultContract result);
    public string Sql { get; }
    public SqlProfile Profile { get; }
    public CommandType CommandType { get; }
    public CommandOptions Options { get; }
    public ResultShape? DeclaredResult { get; }
    internal IExecutionArguments Arguments { get; }
    internal ExecutionResultContract Result { get; }
    internal bool TryClaim();
    internal void MarkCompleted();
    internal void MarkFailed();
}

public static class ExecutionCommandExtensions
{
    public static ExecutionCommand AsCommand(this BoundMutation command,
        CommandOptions? options = null);
    public static ExecutionCommand AsCommand<T>(this BoundCommand<T> command,
        CommandOptions? options = null, CompiledMapping<T>? mapping = null);
    public static int Execute(this ExecutionCommand command, OrmSession session);
    public static Task<int> ExecuteAsync(this ExecutionCommand command,
        OrmSession session, CancellationToken cancellationToken = default);
}
```

ParameterTarget stores exactly one command reference; its batch form additionally
stores the immutable ProviderServices reference. Default/null/invalid targets fail
before accessing a provider. CreateParameter is fixed: DbCommand.CreateParameter
for a command; DbBatchCommand.CreateParameter when CanCreateParameter is true;
otherwise call services.CreateBatchParameter on that batch command. That hook
performs a closed provider type check and returns a fresh unattached parameter
from the provider's public constructor. Npgsql returns NpgsqlParameter, MySQL
returns MySqlParameter; SQLite rejects batch construction. An unsupported custom
provider fails preflight, not a guessed temporary command. No attached parameter
is moved, and all parameters are added once by the caller.

The LayoutCommandFactory constructor is now exactly (ParameterEncoder encoder,
ProviderServices services); each provider constructs it with its encoder and this.
The compiled factory likewise has a protected ProviderServices constructor. Both
can select ParameterTarget.For(batchCommand, services) without a hidden lookup.

GetExecutionCapabilities validates the concrete connection and reflects both the
reviewed driver capabilities and connection.CanCreateBatch. NativeBatch is not a
one-round-trip or wire-protocol claim. GetDefaultCommandTimeout returns the
connection's configured nonnegative command default without creating a command;
MySQL reads the public connection-string builder setting with the driver's range
clamp, PostgreSQL its configured CommandTimeout, SQLite its DefaultTimeout.
GetParameterNameRules supplies provider-owned style/equivalence metadata without
referencing Raw types: Text uses (true,true,OrdinalIgnoreCase) for PostgreSQL/MySQL
and (true,false,Ordinal) for SQLite. The common StoredProcedure subset requires
named parameters on PostgreSQL/MySQL, and SQLite rejects it. Raw checks canonical
duplicate names using that comparer and rejects mixed/gapped/unsupported styles
before command creation. The shared codec assigns ParameterName=occurrence.Name;
Fluent PostgreSQL occurrences already have empty Name, other rendered occurrences
have pN, and Raw supplies canonical prefix-free names or empty positional names.
There is no SQL scan, post-add parameter renaming or driver switch in Raw.
Commands/procedures and all directions are validated before acquisition/creation.
ReturnValue remains unsupported in the common C09 surface.

ExecutionCommand freezes only metadata and already captured typed inputs. It has
no connection/session owner, no public constructor, no global cache and no runtime
member inspection. Raw Command uses the calling session only to snapshot profile
and effective command options; a compatible later session may execute the entry.
AsCommand has no session argument because the bound template already owns its
profile. It validates options and pure arguments, preserves an optional explicit
mapping, and allocates the entry before the final nonthrowing CAS
that transfers the bound invocation's consumption state. CAS failure throws
EXEC-006; failures before it leave the original usable. After success, both the
original and any competing aliases cannot execute it. The new entry starts Fresh.

Claim/complete/fail state is shared reference state, not copied by a record. An
entry's ordinary Execute uses the same C04 preflight/admission/cleanup order and
original typed Dapper.AOT nonquery call. It does not invoke Batch or allocate a
one-item plan. Ordinary Fluent/Raw single calls need not allocate ExecutionCommand.

### Typed binding and output codec additions

```csharp
// ParameterEncoder: preserve the old overload as this concrete forwarder.
public DbParameter Create<T>(DbCommand command, SqlType<T> type, T value,
    ParameterOccurrence occurrence)
    => Create(ParameterTarget.For(command), type, value, occurrence);
public abstract DbParameter Create<T>(in ParameterTarget target, SqlType<T> type,
    T value, ParameterOccurrence occurrence);
public abstract DbParameter CreateOutput<T>(in ParameterTarget target, SqlType<T> type,
    ParameterDirection direction, T input, ParameterOccurrence occurrence);

// IProviderWriteCodec<T>: old DbCommand overload forwards identically.
DbParameter Create(in ParameterTarget target, SqlType<T> type, T value,
    ParameterOccurrence occurrence);

// Optional closed interface on that SAME registered write-codec object.
public interface IProviderOutputCodec<T>
{
    void ValidateDirection(SqlType<T> type, ParameterDirection direction);
    DbParameter CreateOutput(in ParameterTarget target, SqlType<T> type,
        ParameterDirection direction, T input, ParameterOccurrence occurrence);
    T ReadOutput(DbParameter parameter, SqlType<T> type);
}

// PreparedParameterWriter<T>, in addition to its existing DbCommand Add:
public void Add(in ParameterTarget target, in CapturedParameter<T> value,
    ParameterOccurrence occurrence);
```

Do not add another registry. The existing GetWrite<T> lookup returns the registered
closed codec; output validation/creation/decoding additionally requires it to
implement IProviderOutputCodec<T>. Only Output and InputOutput are accepted by
that interface. For InputOutput validate/copy the already frozen input exactly as
an ordinary input; for Output ignore the input argument and initialize the
parameter with its declared type plus DBNull. Required NULL is evaluated on
returned output decoding, not by pretending an output-only slot has an input.
Direction and unsupported provider/type failures occur in preflight. Decoding
uses closed provider type checks/conversion delegates, never Convert.ChangeType,
reflection, dynamic generics or mutation of an anonymous argument object.

### Internal argument and completion protocol

```csharp
internal readonly record struct SingleExecutionContext(
    DbConnection Connection, DbTransaction? Transaction, string Sql,
    CommandType CommandType, int TimeoutSeconds, ProviderServices Services,
    PendingOutputValues Outputs);

internal interface IExecutionArguments
{
    ImmutableArray<IOutputSlot> OutputSlots { get; }
    void Preflight(ProviderServices services, CommandType commandType);
    void Bind(in ParameterTarget target, ProviderServices services);
    void CaptureOutputs(in ParameterTarget target, ProviderServices services,
        PendingOutputValues pending);
    DbCommand CreateCommand(in SingleExecutionContext context);
    int ExecuteOriginal(in SingleExecutionContext context);
    Task<int> ExecuteOriginalAsync(SingleExecutionContext context,
        CancellationToken cancellationToken);
}

public sealed class OutputValue<T>
{
    public OutputValue();
    public bool IsAvailable { get; }
    public T Value { get; }
    public bool TryGetValue(out T value);
}

internal interface IOutputSlot
{
    bool TryClaim();
    void FailClaimed();
}

internal sealed class PendingOutputValues
{
    internal void AddClaim(IOutputSlot slot);
    internal void Stage<T>(OutputValue<T> slot, T value);
    internal void Publish();
    internal void Discard();
}
```

Use one immutable closed implementation per input family: runtime BoundArguments,
compiled TArgs and Raw's frozen typed cells. Preflight performs complete pure/type/
provider validation with no command/parameter creation or getter/snapshot repeat.
Bind writes the already validated ordered cells to either target. CaptureOutputs
uses that same immutable layout's exact ordinals and closed output codecs while
the provider parameters are alive, then calls pending.Stage<T>. All three methods
are statically implemented; there is no object-array fallback or MakeGenericType.

CreateCommand calls the appropriate public typed CommandFactory.GetCommand with
its closed arguments, assigns the validated connection/transaction/timeout inside
a local cleanup guard, and returns ownership only when initialization succeeds.
The direct reader adapter uses that method. Native Batch calls Bind directly on
each provider BatchCommand. ExecuteOriginal/Async dispatch to the original
DapperAotExtensions.Command<TArgs>(...).Execute/ExecuteAsync with a statically
closed adapter. The arguments interface is internal: generated application code
continues to use the existing public compiled factories and Raw binding registrar.

For outputs on original single/sequential execution, use an invocation-local
CommandFactory<TArgs> decorator. It forwards GetCommand/Add/Update and, in
PostProcess, forwards the original callback then CaptureOutputs using the public
UnifiedCommand target. The original runtime calls PostProcess before disposing
its command. The decorator stages values only: it never publishes them and never
stores state on a global factory. Set CanPrepare/TryRecycle=false and preserve
RequirePostProcess=true for an output-bearing decorator. No-output calls may use
the original factory directly. A disposal failure makes the outer operation fail
and discard staged outputs. This does not repair arbitrary original-runtime
exception precedence; the stronger primary+all-cleanup guarantee applies to the
new direct reader/native batch lease whose resources the adapter owns.

OutputValue<T> internally implements IOutputSlot and transitions Fresh→Claimed→
Published or Failed. A failed/claimed/published slot cannot be reset or claimed
again. Detect duplicate slot reference identity across entries during deterministic
preflight. After plan/entry claim, claim that entry's slots in their frozen order
and record each successful claim with AddClaim. On a race, the claimed entry and
already claimed slots remain consumed, unclaimed suffix stays fresh, no command
is sent, and only this operation's owned claims are marked Failed. Never mark a
slot owned by a competing invocation as failed.

Stage stores closed typed value/slot pairs privately. Decode and validate every
output before publication. Publish is an internal nonthrowing assignment loop
that runs only after successful full execution, exact grid-arity validation,
reader/command cleanup and owned transaction commit/cleanup/connection restoration.
No application callback runs during Publish; Volatile publication makes the value
visible before IsAvailable becomes true. A consumer must not infer cross-slot
atomic visibility from concurrent polling. Discard clears staged values and marks
this operation's claims failed. Value before successful publication throws
KORM-EXEC-OUTPUT; TryGetValue returns false/default. Early grid disposal, cancellation,
shape error, missing/extra results, provider failure, cleanup failure or uncertain
commit always discard. Input/output source values were captured before admission.

### Core verification additions and boundary corrections

Add deterministic core cases for target union/default/closed fallback creation,
input versus output NULL handling, duplicate/cross-session output slot claims,
AsCommand allocation/validation/CAS boundaries, generated-registration idempotence
and conflict, original PostProcess staging before disposal, disposal failure after
staging, and unavailable output values before/after early disposal. Keep old
strict Bind tests alongside BindRaw's static-plan reader-name tests in the Raw
packet. Add First/FirstOrDefault/Single/SingleOrDefault sync/async facades using the
original Dapper.AOT methods, including empty/many/required-NULL distinctions and
the identical C04 lease/claim order. Raw ExecuteScalar uses its explicit declared
scalar policy; do not equate no row, database NULL and failed conversion.

Existing C04 EX01–EX40 cases and performance budgets remain required. The initial
fourth-round research Native slice is evidence for selected mechanisms, not a
claim that this full interface or every added task is implemented. Batch/Grid
fault and database acceptance belongs to their independent packets. Do not add
recursive core ownership, new packages, dynamic parameter discovery, whole-runtime
forks or changes to the Korda product during this documentation task.


### Unmapped reader acquisition lease

```csharp
internal interface IExecutionReaderLease : IDisposable, IAsyncDisposable
{
    DbDataReader? Reader { get; }
    void FinishCurrent();
    ValueTask FinishCurrentAsync();
    bool OpenNextCommand();
    ValueTask<bool> OpenNextCommandAsync(CancellationToken cancellationToken);
    void Complete();
    ValueTask CompleteAsync(CancellationToken cancellationToken);
    void Abort(Exception? primary);
    ValueTask AbortAsync(Exception? primary);
}
```

Reader is null only for an empty/no-current-command lease. The interface is shared
core infrastructure and contains no ResultReader/BatchPlan type. Batch supplies
its native/sequential implementation; MultipleResults supplies the single-command
implementation using ExecutionCommand.Arguments.CreateCommand. ResultReader owns
all rowset navigation. It calls FinishCurrent exactly once after the provider
reader reports no more results; this stages outputs and releases reader/command
resources while retaining session/transaction ownership. OpenNextCommand is legal
only after FinishCurrent and returns false when no command remains. Native and
single-command sources always return false. Sequential Batch dispatches its next
already claimed/prevalidated entry and retains the same lease/transaction.

Complete is legal only after all sources exhaust; it commits an owned transaction,
finishes cleanup and publishes staged outputs. Abort with a primary exception
preserves that object and attempts every remaining cleanup, attaching secondary
failures; with no primary it throws the first cleanup failure after trying all.
Dispose is idempotent Abort(null), never implicit Complete. Finalization releases
the session/connection resources at most once. No provider-reader proxy is needed,
so the rejected WrappedDbDataReader net11 annotation issue is not inherited.


### Result contract discriminant and preserved explicit mapping

```csharp
internal enum ExecutionResultKind { UnknownRaw, NonQuery, DeclaredSingle }

internal sealed class ExecutionResultContract
{
    internal static ExecutionResultContract UnknownRaw { get; }
    internal static ExecutionResultContract NonQuery { get; }
    internal static ExecutionResultContract Single<T>(ResultShape shape,
        CompiledMapping<T>? mapping = null);
    internal ExecutionResultKind Kind { get; }
    internal DeclaredExecutionResult? Declared { get; }
}

internal abstract class DeclaredExecutionResult
{
    internal abstract ResultShape Shape { get; }
    internal abstract Type ResultClrType { get; }
}
internal interface IDeclaredExecutionResult<T>
{
    Dapper.RowFactory<T> Bind(ProviderServices services);
}
internal sealed class DeclaredExecutionResult<T> : DeclaredExecutionResult,
    IDeclaredExecutionResult<T>
{
    internal DeclaredExecutionResult(ResultShape shape, CompiledMapping<T>? mapping);
    internal override ResultShape Shape { get; }
    internal override Type ResultClrType { get; }
    public Dapper.RowFactory<T> Bind(ProviderServices services);
}
```

UnknownRaw means unknown zero/many rowsets. NonQuery asserts exactly zero rowsets.
DeclaredSingle asserts one typed rowset and carries its shape plus optional
explicit mapping. Only Single<T> creates the latter; its closed carrier uses the
supplied mapping or Mapping<T>.Get and strict Bind. There is no new registry.
ExecutionCommand.DeclaredResult is the nullable projection of Result.Declared.Shape,
not the source of truth for result-kind classification. BindMutation/Ddl/compiled
nonquery entries use NonQuery; Raw text/procedure use UnknownRaw; bound/compiled
queries use Single<T>. A user-declared SQL template is a caller semantic assertion,
not parser proof. A contradiction is a result-contract error.

AsCommand<T>(bound, options, mapping) retains the explicit mapping. CompiledQuery's
constructor-supplied mapping survives its AsCommand path. A Read<T> uses the closed
IDeclaredExecutionResult<T> check; a different requested T fails rather than being
remapped permissively. ResultClrType is diagnostic/preflight metadata only, never
a reflection factory key. A sequence containing UnknownRaw and DeclaredSingle
fails mixed-grid preflight. Known-zero entries do not themselves cause ambiguity;
UnknownRaw plus NonQuery can use Raw result binding, and all NonQuery requires
zero rowsets. Public nullable DeclaredResult alone cannot make these decisions.

The untyped QueryMultiple facade does not know a future Read<T>'s DTO. All available
entry/profile/input/output/result-kind checks occur before dispatch; its later
requested-T mapping/registration check happens in Read<T> before reading a row,
with a provider reader already acquired. Such a failure aborts the operation and
publishes no outputs; do not promise it sent no SQL. Typed two-/three-result helpers
know every T in advance and bind their requested factories before dispatch. Known
DeclaredSingle mappings are also available for deterministic preflight.

### Compiled factory and entry additions (one C07/C09 bridge)

```csharp
// Replace the old DbCommand-only generated Add body, do not duplicate it.
public abstract class CompiledArgumentFactory<TArgs> : Dapper.CommandFactory<TArgs>
    where TArgs : struct
{
    protected CompiledArgumentFactory(ProviderServices services);
    public abstract void Validate(in TArgs args);
    protected abstract void Add(in ParameterTarget target, in TArgs args);
    internal void BindTarget(in ParameterTarget target, in TArgs args);
    // Existing sealed GetCommand/AddParameters/UpdateParameters/CanPrepare/TryRecycle remain.
}
// Add to CompiledQuery<TArgs,TResult> and CompiledCommand<TArgs>:
public ExecutionCommand AsCommand(in TArgs args, CommandOptions? options = null);
```

The base stores the immutable ProviderServices. GetCommand creates a command and
calls Add with ParameterTarget.For(command) under the existing local cleanup
guard; AddParameters/UpdateParameters use public UnifiedCommand.Command or
BatchCommand and the appropriate target factory. BindTarget forwards to that same
generated Add body. Each generated factory constructor calls base(services).
PreparedParameterWriter's old DbCommand Add forwards to its target Add. No
consumer friendship, runtime generic construction or duplicate write protocol is
introduced. The generator emits only the target-aware Add body.

AsCommand validates options and invokes the existing pure CompiledArgumentValidator
before copying the already captured struct into a fresh closed entry adapter. It
never snapshots again, prepares a provider factory or acquires a session. The
reusable compiled plan and its explicit mapping are retained by reference; request
values occur only in the invocation entry. Provider preparation happens at entry
execution against its actual compatible session/services. Each call creates one
fresh single-use entry. Source lowering may use it only where the original bound
region is proved single-use; escaped/aliased original bounds retain EXEC-006.

CompiledQuery adds First, FirstOrDefault, Single and SingleOrDefault with
`(OrmSession session, in TArgs args)`, and corresponding Task<T>/Task<T?> Async
methods with `(OrmSession session, TArgs args, CancellationToken cancellationToken
= default)`. Use TResult for those exact return types. The original QueryFirst/
QuerySingle Runtime methods, generated RowFactory, pure-validator order and C04
ownership rules remain unchanged. The complete public declarations are repeated
in compile-time-design section 5.2 and tested by the API fixture; this packet and
that section must agree before implementation begins.


### Exact Fluent cardinality extension signatures

Add the following members to QueryExecutionExtensions. Query/ReturningMutation
terminals use their already captured values and the session's CommandOptions.
There is no new terminal ParameterValues or CommandOptions overload: explicitly
bind a rendered template when supplying an external ParameterValues collection.
BoundCommand's explicit mapping overload is the deliberate override; no default
registration is mutated. Synchronous preflight/admission and Async completion
boundaries remain identical to ToList/ToListAsync.

```csharp
public static T First<T>(this Query<T> query, OrmSession session);
public static Task<T> FirstAsync<T>(this Query<T> query,
    OrmSession session, CancellationToken cancellationToken = default);
public static T? FirstOrDefault<T>(this Query<T> query, OrmSession session);
public static Task<T?> FirstOrDefaultAsync<T>(this Query<T> query,
    OrmSession session, CancellationToken cancellationToken = default);
public static T Single<T>(this Query<T> query, OrmSession session);
public static Task<T> SingleAsync<T>(this Query<T> query,
    OrmSession session, CancellationToken cancellationToken = default);
public static T? SingleOrDefault<T>(this Query<T> query, OrmSession session);
public static Task<T?> SingleOrDefaultAsync<T>(this Query<T> query,
    OrmSession session, CancellationToken cancellationToken = default);
public static T First<T>(this ReturningMutation<T> mutation, OrmSession session);
public static Task<T> FirstAsync<T>(this ReturningMutation<T> mutation,
    OrmSession session, CancellationToken cancellationToken = default);
public static T? FirstOrDefault<T>(this ReturningMutation<T> mutation, OrmSession session);
public static Task<T?> FirstOrDefaultAsync<T>(this ReturningMutation<T> mutation,
    OrmSession session, CancellationToken cancellationToken = default);
public static T Single<T>(this ReturningMutation<T> mutation, OrmSession session);
public static Task<T> SingleAsync<T>(this ReturningMutation<T> mutation,
    OrmSession session, CancellationToken cancellationToken = default);
public static T? SingleOrDefault<T>(this ReturningMutation<T> mutation, OrmSession session);
public static Task<T?> SingleOrDefaultAsync<T>(this ReturningMutation<T> mutation,
    OrmSession session, CancellationToken cancellationToken = default);
public static T First<T>(this BoundCommand<T> command, OrmSession session);
public static Task<T> FirstAsync<T>(this BoundCommand<T> command,
    OrmSession session, CancellationToken cancellationToken = default);
public static T? FirstOrDefault<T>(this BoundCommand<T> command, OrmSession session);
public static Task<T?> FirstOrDefaultAsync<T>(this BoundCommand<T> command,
    OrmSession session, CancellationToken cancellationToken = default);
public static T Single<T>(this BoundCommand<T> command, OrmSession session);
public static Task<T> SingleAsync<T>(this BoundCommand<T> command,
    OrmSession session, CancellationToken cancellationToken = default);
public static T? SingleOrDefault<T>(this BoundCommand<T> command, OrmSession session);
public static Task<T?> SingleOrDefaultAsync<T>(this BoundCommand<T> command,
    OrmSession session, CancellationToken cancellationToken = default);
public static T First<T>(this BoundCommand<T> command,
    OrmSession session, CompiledMapping<T> mapping);
public static Task<T> FirstAsync<T>(this BoundCommand<T> command,
    OrmSession session, CompiledMapping<T> mapping,
    CancellationToken cancellationToken = default);
public static T? FirstOrDefault<T>(this BoundCommand<T> command,
    OrmSession session, CompiledMapping<T> mapping);
public static Task<T?> FirstOrDefaultAsync<T>(this BoundCommand<T> command,
    OrmSession session, CompiledMapping<T> mapping,
    CancellationToken cancellationToken = default);
public static T Single<T>(this BoundCommand<T> command,
    OrmSession session, CompiledMapping<T> mapping);
public static Task<T> SingleAsync<T>(this BoundCommand<T> command,
    OrmSession session, CompiledMapping<T> mapping,
    CancellationToken cancellationToken = default);
public static T? SingleOrDefault<T>(this BoundCommand<T> command,
    OrmSession session, CompiledMapping<T> mapping);
public static Task<T?> SingleOrDefaultAsync<T>(this BoundCommand<T> command,
    OrmSession session, CompiledMapping<T> mapping,
    CancellationToken cancellationToken = default);
```

Required one-row variants use original QueryFirst/QuerySingle; OrDefault uses the
matching Runtime variant. Tokenize/typed required-NULL checks remain those of the
same RowFactory. Empty nonnullable value T returns default(T) only for OrDefault;
Single rejects a second row; First permits one. All source-generated cardinality
calls retain earlier pure binding and once-only captured business expressions.


### Raw scalar and DynamicRecord mapping — complete special cases

ScalarCompiledMapping<T>.Members remains Empty; its BindRaw override must not run
the ordinary DTO alias/member-matching algorithm. With no first row, preserve the
mature no-Tokenize empty-result behavior. On a rowful result, require exactly one
physical column and use ordinal0 with its actual reader alias, not a synthetic
Value alias. Construct the closed scalar RowMember and call BindRawReader<T>
once. Nonnullable/nullable value T retains its closed generic null policy. Raw
string/byte[] scalars have no declared SQL nullability and use nullable reference
semantics; a caller requiring strict SQL NonNull uses an explicit declared shape
or explicit mapping. Extra columns fail MAP-002 for Query<T>/Grid Read<T> scalar
mapping. Raw ExecuteScalar is a separate first-column terminal and may ignore
extra columns/rows under its already specified policy.

Raw DynamicRecord uses the exact ProviderServices.BindRawDynamicReader signature
above. It returns a closed typed cell reader selected from the existing immutable
codec catalog using the actual provider reader metadata. There is no parallel
registry, runtime generic construction, delegate.Target inspection, object-cell
fallback, GetSchema discovery command or extra schema query.

DynamicRecordCompiledMapping.BindRaw uses this fixed algorithm:

1. Tokenize records each actual alias in order; require nonempty aliases unique
   under OrdinalIgnoreCase for Raw. It calls BindRawDynamicReader(reader, ordinal)
   once per physical column and stores the resulting delegates in invocation-local
   state. It does not decode values just to discover a shape.
2. The first Read invokes those delegates once to obtain owned DynamicCell values.
   Construct one ResultShape.Flat from each cell.Type plus its retained alias and
   ordinal, then cache that immutable shape in the factory's invocation-local
   state. Shape construction uses those explicit descriptors, never reflection.
3. Each subsequent Read invokes the same delegates and checks complete descriptor
   equality against that shape. A type/nullability/facet/conversion mismatch is
   MAP-002; do not mutate the cached shape or silently choose a new column carrier.
   Return an owned immutable cell array with the same shape. No request state is
   shared across grids, sessions or globally cached factories.
4. Without declared schema nullability, Raw dynamic descriptors are nullable:
   value families use the statically known nullable T closure and reference
   families their nullable descriptor. Both NULL and non-NULL values therefore
   have the same descriptor. Numeric precision/length facets are never inferred
   from one observed value. A NULL lacking enough metadata to select a supported
   closed descriptor is MAP-002 and requires an explicit declaration; it is not
   silently an object or Text cell.
5. PostgreSQL/MySQL use their stable wire type/identity/signedness metadata and
   the leaf's fixed canonical closed codec rules. SQLite additionally validates
   actual non-NULL storage on every row; a later change is MAP-002, not implicit
   numeric/text conversion. Its first NULL may use a known unambiguous declared
   storage descriptor; an untyped NULL expression with none fails MAP-002. The
   SQLite pin reports BLOB/byte[] for an undeclared NULL, so its Raw dynamic NULL
   fallback admits only proven INTEGER/REAL/TEXT declarations; an ambiguous first
   NULL including BLOB metadata requires Declare. An empty result still never
   tokenizes and cannot certify a runtime shape.

The initial Raw dynamic classifier admits only provider metadata for which the
provider packet defines an unambiguous canonical existing scalar codec. Do not
infer Boolean from arbitrary integers, UUID/date/decimal/JSON from ordinary text,
or domain/enum/array/range/composite intent from an arbitrary type name. Those
values require a supported explicit DTO/conversion/declaration unless the leaf
explicitly supplies a fixed supported raw metadata classification. This is a
closed provider policy, not a claim that the database lacks those types.

Closed Row<T1,...,TN> Raw mapping keeps the existing Value1...ValueN member aliases
and static member/null policies; it is not an implicit ordinal-only mapper for
arbitrarily named columns. All these paths preserve strict Fluent Bind unchanged.

Add core/driver protocol acceptance cases: scalar alias freedom with one column;
scalar extra-column rejection versus ExecuteScalar's separate policy; required
versus nullable value/reference NULL; DynamicRecord first-row flat-shape creation
from typed cells without a second decode; stable descriptors across NULL/non-NULL;
nonempty/unique Raw aliases; no delegate-target reflection; unknown storage and
untyped first NULL rejection; SQLite later storage change rejection; and continued
strict declared Bind behavior. Use deterministic fake readers/closed codec fakes
at core acceptance, and the actual native provider fixtures downstream. These
are required implementation tests, not additional assertions in research125.


Raw ExecuteScalar<T>/Async implements its strict first-cell policy using the
original `Command<TArgs>.QueryFirstOrDefault`/`QueryFirstOrDefaultAsync` plus a
small static first-cell RowFactory<T>. On a rowful result that factory requires
FieldCount>=1, binds ordinal0 once with the actual alias and the common scalar
nullable policy, and ignores other columns. No row returns default(T); required
SQL NULL still fails. Do not call original generic ExecuteScalar<T> and assume
it has this policy: the pinned CommandUtils.As<T> conversion includes
Convert.ChangeType. This first-cell adapter adds neither a new execution loop nor
an extra query; ordinary Runtime still owns execution/materialization iteration.

### Routine metadata and typed statement integration

Apply Design precompile-coverage §4.1 statement admission to SqlStatement Execute/ExecuteAsync, bound/compiled commands and every AsCommand/batch preflight. Use an active caller transaction for native savepoint SQL and retain the driver's original nonquery integer. Exercise driver-owned Begin/Commit/full Rollback, the [1,2] recovery vector, SET LOCAL rollback, nested block admission, and a rejected pipeline without partial consumption. Existing Own/Borrow, lease/CAS, cancellation, cleanup and transaction-association rules continue to apply.

### X01 declared result queries

Verify a declared whole-query projection through the existing reader preparation and static mapping path. Actual metadata/codec mismatch uses KORM-MAP-002 and required NULL uses KORM-MAP-003. SQL declaration gives no proof of physical column metadata or database effects.

### X01 declared commands, storage and parts

Verify the distinct zero-rowset result contract of the declared nonreturning command against the actual provider protocol and affected-row count. An unexpected result set must fail the declared result contract. Keep session raw SQL and the explicit terminal declaration on their established binding and execution paths.

### A02 integer value carriers

Implement checked closed scalar readers and exact provider codecs for the five A02 integer carriers per the Design section A02 integer value carriers. Preserve logical widths while using the defined per-profile physical ranges. Validate bind ranges before acquiring a connection, preserve NULL and fail checked result conversion for fractional or out-of-domain values. Static registration and provider driver proofs belong to their normal owners.

Exercise mixed bound, structural and typed-NULL projections whose physical wire is wider than the declared CLR carrier. Check actual integral wire kind, signedness and range before narrowing or materialization.

### Q03 PostgreSQL tuple identifiers

Prepare the registered postgresql.tid.exact.v1 (or a declared closed alternate conversion) before a tuple-id projection or parameter is executed. Test typed nullable readers, foreign descriptor rejection, slot/result metadata and frozen replay. Preserve source profile and conversion identity; no loader discovery through reflection.
