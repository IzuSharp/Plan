# ORM-TYPES: Implement fixed SQL types, value policies and conversions

Status: `planned_candidate`; product implementation remains unauthorized.

Use the immutable Design commit in `../implementation-graph.json`, contracts v0.4.0,
and `docs/korda-orm/implementation-spec.md`. The packet fixes implementation work;
contradictions return to the contract owner before changing an interface or policy.

## Inputs, dependencies and owned files

Start after Foundation. Acceptance requires the actual Foundation contracts, not
providers. Own `src/Orm/Types/` and `tests/Orm/Types/`; shared handles in Contracts
are consumed, not redefined. Inputs: ORM-C01/C03/C06, implementation-spec §§3–5,
`language-model.md`, advanced-type packet and the pinned jOOQ sources below.

| File | Exact responsibility |
| --- | --- |
| `SqlTypes.cs` | Static predefined descriptors and explicit custom/domain creation |
| `SqlType.cs` | Descriptor compatibility, CLR carrier/nullability and facet validation |
| `ValueSnapshots.cs` | Exact typed deep-copy helpers used by Contracts capture through SqlType<T>.Snapshot |
| `StaticConversion.cs`, `ConversionComposition.cs` | Pure typed conversion values/composition; no global or provider registry |
| `LiteralValue.cs` | Typed literal canonical data used by fingerprinting; not bound values |
| `tests/Orm/Types/Program.cs` | Native semantic assertions |
| `tests/Orm/Types/CompileCases/` | Matching/mismatched/nullability generic consumers |
| `tests/Orm/Types/verify.py` | Local compile-negative and native entry |

## Source inheritance

Use jOOQ `DataType`, `AbstractDataType`, `DefaultDataType`, `SQLDataType`, `Val`,
`AbstractParam` and Converter at commit `3c58109e7ab69772de75e640852935ee7e284177`.
Preserve SQL identity/facets/nullability and explicit conversion composition.
Replace Java class/reflection/JDBC state with static CLR carriers and provider-free
metadata. The source paths and symbol explanations are in Design's language map;
record deliberate differences beside their tests.

## Fixed type table

| SQL identity | CLR carrier | Required policy |
| --- | --- | --- |
| int16/int32/int64 | short/int/long; nullable variants | No implicit cross-width operand coercion; explicit Cast required |
| uint64 | ulong / ulong? | MySQL/Maria transport only when the selected profile declares it; other profiles reject or use explicitly declared numeric conversion |
| boolean | bool / bool? | SQL truth/nullability remains distinct from C# control flow |
| float32/float64 | float/double | Preserve supported nonfinite values only on a profile with an explicit literal/transport policy |
| decimal | decimal / decimal? | Precision 1..38 and scale 0..precision in model; provider narrower limits checked separately |
| text/binary | string / byte[] with nullable descriptor variants | Length positive if supplied; text length counts Unicode scalar values, binary length counts bytes; snapshot byte arrays |
| uuid/date/time/timestamp/timestamptz | Guid/DateOnly/TimeOnly/DateTime/DateTimeOffset | Timestamp policies and precision exactly as the advanced packet; no machine-local timezone assumption |
| json/array/range/enum/domain | Declared neutral carrier from advanced packet | Distinct SQL identity even when CLR carrier equals a scalar type |

`SqlType<T>` always has Descriptor.ClrType==typeof(T). CLR nullable value types and
SqlNullability must agree. Reference annotations alone cannot establish SQL
nullability. Unknown nullability cannot be silently promoted to NonNull.

## Exact public construction and static conversion policy

`SqlTypes.Define<T>(SqlTypeDescriptor):SqlType<T>` validates exact typeof(T), SQL ID,
nullability and facets. The overload `(descriptor, Func<T,T> snapshot)` attaches an
explicit nonnull copy policy; `(descriptor, SqlType<T> snapshotSource)` copies that
source's policy after validating the new descriptor. Unknown/custom descriptors
may be constructed for reading without a policy, but their nonnull input capture
fails KORM-BIND-005. These overloads have the same exact closed T; generated custom
nullable columns provide a matching nullable static binding rather than runtime
class/struct discovery. `Nullable<T>(SqlType<T>) where T:struct` returns SqlType<T?>;
`NullableReference<T>(SqlType<T>) where T:class` returns SqlType<T?> while preserving
the runtime typeof(T). No provider encoding is invented by either factory. Include
Int16/Int32/Int64/UInt64/Boolean/Float32/Float64/Decimal/Text/Binary/Uuid/Date/Time/
Timestamp/TimestampTz static members and their declared nullable variants. The
built-in execution scalar mapping list includes short and ulong, but a mapper does
not grant uint64 transport on an unsupported profile.

Text input length validation uses strict Rune.DecodeFromUtf16 iteration, rejects
an unpaired surrogate and never counts UTF-16 code units as SQL characters. Provider
input Size remains unset/0 after this validation; do not truncate text/binary to
satisfy a facet or let Npgsql's Substring-based Size split a surrogate pair.
Contracts.SqlType<T> owns `internal Func<T,T>? Snapshot { get; }`; its constructor
is `(SqlTypeDescriptor descriptor, Func<T,T>? snapshot = null)`. Types accesses it
through the declared friend seam. Define without an explicit callback installs
identity only for short/int/long/ulong/bool/float/double/decimal/Guid/DateOnly/TimeOnly/
DateTime/DateTimeOffset, their nullable value forms and string; byte[] gets a copy.
Do not use IsValueType, reflected fields or an array's CLR element type to guess a
safe policy. Unknown structs and arrays keep null. Nullable lifts the original
callback with null bypass, and NullableReference preserves it with the same bypass;
if the original callback is null, the lifted callback stays null. Policy delegates
are not part of SQL descriptor equality or fingerprints.

Capture happens at With/Add/Eq-value, before a value crosses an await. Validate
input NULL/facets, invoke its policy once for a nonnull value, validate the returned
value, then store private T. WithList/AddList enumerate once and do this per item.
Required input/output null is BIND-004; absent/throwing policy is BIND-005 with the
original exception. Merge/Bind/RenderAndBind never recopy frozen cells. ParameterValues
has no public value getter. Array helper below allocates one same-length array and
applies the element type's declared policy/null checks in order, including deep
copies for mutable reference elements. Default byte[] copying is a special known
scalar policy, not an arbitrary-array exception.

Converters and snapshots have fixed closed input/output types. Conversion bodies
must be deterministic, pure and free of observable side effects. Preflight and
parameter creation may validate through the same converter; no per-invocation
mutable conversion cache is introduced. A custom mutable input is snapshotted
first, before asynchronous execution or repeated validation. Unsupported source
symbols/declarations fail generation; a codec absent from the selected runtime
provider fails preflight. Do not claim a build-time symbol check proves a runtime
codec registration exists.

### Exact pure helper declarations

The following declarations live in Types under namespace Korda.Orm. They do not
register execution codecs; the sole runtime catalog is the Execution-owned
ProviderCodecCatalog. AdvancedTypes uses these declarations without re-declaring
StaticConversion or NullConversionPolicy.

```csharp
public enum NullConversionPolicy { Reject, Propagate, Invoke }
public static class ValueSnapshots
{
    public static Func<TElement[], TElement[]> Array<TElement>(SqlType<TElement> elementType)
        => throw new NotImplementedException();
}
public sealed class StaticConversion<TStore, TUser>
{
    public string Id { get; }
    public SqlType<TStore> StoreType { get; }
    public SqlType<TUser> UserType { get; }
    public NullConversionPolicy NullPolicy { get; }
    private StaticConversion() => throw new NotImplementedException();
    public static StaticConversion<TStore, TUser> Create(string id,
        SqlType<TStore> storeType, SqlType<TUser> userType,
        Func<TUser, TStore> toStore, Func<TStore, TUser> fromStore,
        NullConversionPolicy nullPolicy = NullConversionPolicy.Reject)
        => throw new NotImplementedException();
    public TStore ConvertToStore(TUser value) => throw new NotImplementedException();
    public TUser ConvertFromStore(TStore value) => throw new NotImplementedException();
}
public static class SqlConversions
{
    public static StaticConversion<TStore, TUser> Compose<TStore, TMiddle, TUser>(
        string id, StaticConversion<TStore, TMiddle> first,
        StaticConversion<TMiddle, TUser> second) => throw new NotImplementedException();
}
```

Create requires a nonempty ID, nonnull descriptors/delegates and a defined policy.
Propagate and Invoke require nullable store and user descriptors/carriers; Reject
permits nullable descriptors but fails on an actual NULL. A nullable reference
annotation is not proof of SQL nullability. ConvertToStore validates the user
input, applies the fixed null policy, calls toStore and validates the resulting
store value; ConvertFromStore does the reverse. Propagate bypasses callbacks on
NULL. Invoke passes NULL through the declared nullable closed type. Reject fails
before calling the callback. Invalid declarations fail TYPE-001; actual conversion
failures fail TYPE-005 with ID and original exception. Runtime provider adapters
add parameter/column context without including payloads.

Compose requires first.UserType.Descriptor to equal second.StoreType.Descriptor
by SQL identity/CLR/nullability/facets, and both null policies to match. Failure is
TYPE-001 at composition. Its resulting endpoints are first.StoreType and
second.UserType. Write order is second.ConvertToStore then first.ConvertToStore;
read order is first.ConvertFromStore then second.ConvertFromStore. The result has
the one explicit supplied ID and never registers itself. Binding two different
member/projection IDs does not implicitly invoke this composition; that conflict
is MAP-002. ProviderCodecCatalogBuilder.AddRead/AddWrite installs a deliberate
closed codec that invokes the specified conversion.

Advanced JsonCodec<T>.Snapshot uses metadata-taking serialize and deserialize to
create a private T graph; provider transport serializes that graph again. The
snapshot is not misrepresented as JsonText stored inside BoundValue<T>. The extra
capture/transport work belongs in the actual public-path performance measurements.
Known immutable JSON/array/range wrappers receive explicit static identity policies
from their typed factories, outside Define's BCL whitelist.

## Ordered implementation

1. Validate the descriptor and facet combinations before constructing SqlType<T>.
   Empty SQL IDs, negative length, scale without precision, invalid decimal facets
   and an array without an element identity fail KORM-TYPE-001.
2. Build the static predefined table once. Descriptor equality includes SQL identity,
   nullability and facets; it never uses only typeof(T). Read conversion IDs belong
   to ResultColumn/RowMember and are compared separately. Write codecs are unique
   for the explicitly registered (SqlTypeId, closed T) pair.
3. Implement compatibility as exact SQL type identity/facets unless an explicit
   conversion edge is declared. Cast nodes represent SQL casts; a CLR codec alone
   does not change SQL comparison semantics.
4. Implement the exact pure StaticConversion and SqlConversions helpers above.
   Conversion values retain closed delegates and typed endpoints; only the
   Execution-owned provider catalog registers codecs. Apply the specified write/
   read composition order and matching-policy/endpoint checks, without a Types
   global registry or an automatic member/projection ID chain.
5. Required input NULL fails KORM-BIND-004. Nullable input NULL retains declared SQL
   type and bypasses non-null converter bodies unless their explicit policy says
   otherwise. Required result NULL is KORM-MAP-003, not a default value.
6. Attach the fixed snapshot policies and implement ValueSnapshots.Array. Contracts
   invokes them once when capturing a cell. Keep unknown custom types without a
   policy usable only for results until the caller supplies an explicit policy;
   do not copy the same frozen cell again during binding or conversion.
7. Implement explicit typed-literal encoding for the canonical fingerprint, using
   invariant UTF-8/decimal/numeric/date representations. Driver-specific SQL literal
   spelling remains a dialect responsibility. Distinguish Literal(1) from Literal(2).
8. Add the public XML and positive/negative type consumer cases together. Keep
   NpgsqlDbType, SqliteType, MySqlDbType, DbConnection and Dapper out of this project.

## Required fixtures and expected results

| ID | Case | Expected |
| --- | --- | --- |
| TYP-01 | int32 field vs string param | Compile failure |
| TYP-02 | int32 field vs int64 param | Compile failure without explicit cast |
| TYP-03 | Two text domains with same CLR string | Different SQL identities; no automatic interchange |
| TYP-04 | decimal(12,2), decimal(2,12), length=-1 | First valid; others KORM-TYPE-001 |
| TYP-05 | Nullable Int64 bound NULL | Declared int64/null type preserved; no integer zero |
| TYP-06 | Required text bound null | KORM-BIND-004 before command creation |
| TYP-07 | Converter A→B→C and C→B→A | Exact ordered calls; no converter invoked on bypassed NULL |
| TYP-08 | Byte array mutated after capture | Bound snapshot unchanged |
| TYP-09 | Culture tr-TR/fr-FR vs invariant | Same identity/facets/canonical literal bytes |
| TYP-10 | SqlType<T> descriptor with wrong ClrType | Reject before usable descriptor |
| TYP-11 | Custom struct containing a mutable List with no explicit policy | Result-only descriptor allowed; nonnull input capture fails BIND-005, never shallow identity |
| TYP-12 | Explicit mutable DTO copier; capture, mutate source, Merge/Bind/render | Frozen private graph unchanged; callback called once per captured nonnull value |
| TYP-13 | Nullable lifting, accepted NULL, missing policy, callback returning invalid NULL | NULL bypasses; missing policy remains missing for nonnull capture; required returned NULL fails BIND-004 |
| TYP-14 | Array helper with mutable T[] elements; separately pass a one-shot IEnumerable to WithList/AddList | Ordered deep element copies; list path enumerates once; later caller mutations do not change frozen values; no new IEnumerable array-helper overload |
| TYP-15 | Define(descriptor,snapshotSource) with matching T but changed valid facets | Policy retained, new facets enforced; a missing source policy is not invented |
| TYP-16 | Compose mismatched middle facets/policies or bind two different nonnull read IDs | TYPE-001 at composition; MAP-002 at Bind; one explicitly composed codec ID is the supported route |

## Validation and stop

`python3 tests/Orm/Types/verify.py` compiles both positive and negative fixtures,
publishes the native console consumer, runs its assertions and checks pure
reference closure. Register module `orm-types` with dependency `orm-contracts`;
no database service is installed for these checks. Return the accepted descriptor
and converter fixtures to language/render/provider owners. Stop after this module's
reviewed implementation; no provider codec, query executor or product switch.


## Portable metadata identity and one capture implementation

Implement compile-time-design section3 exactly. SqlTypeDescriptor has semantic
ClrIdentity and optional non-semantic RuntimeClrType, uses explicit equality/hash,
and overrides ToString so metadata-only instances never access ClrType. Runtime
SqlType<T> still verifies exact typeof(T). Nullable lifting creates a new matching
runtime descriptor; it must not mutate a cached portable identity independently.
The frozen platform alias table and symbol/runtime framing have one owner and one
set of golden vectors, including public forwarded and internal unregistered types.

ParameterCapture.Capture<T> owns the existing null/facet/snapshot/null sequence;
BoundValue<T>, Add/With and list capture call it. Generated CapturedParameter<T>
uses the same algorithm and exposes no value getter. Default token is BIND-001,
conflicting token descriptor BIND-002, null BIND-004, missing/throwing policy or
invalid facet BIND-005. Render/Bind/provider execution never invoke the snapshot
again. Metadata-only descriptors describe a type without pretending a snapshot
callback or custom provider codec exists in the host.

Add TYP-17 runtime identity codec versus the frozen canonical portable golden
vectors; it does not depend on the later Roslyn frontend adapter. Real ITypeSymbol
versus runtime Type parity belongs to Frontend/Verify after both exist. TYP-18 checks metadata-only
semantic validation with a throwing runtime-Type getter; TYP-19 record equality,
with-copy/hash/ToString equivalence; TYP-20 snapshot failure before a later source
value expression; TYP-21 unknown/custom/internal platform type distinction; and
TYP-22 row9–22/N descriptor/conversion identity. The final compiler conformance
consumer uses these real contracts, not a compiler-private type system.

### Frozen explicit values and occurrence constraints

Use Contracts' exact ParameterValues.GetCaptured<T>(Param<T>),
GetCapturedElement<T>(ListParam<T>,int expectedCount,int elementIndex), and
ValidateCapturedList<T> overloads for int count or ListParameterShape. Their full
semantics are compile-time-design section5.4. Return an initialized opaque token
from the stored typed scalar/list cell; never expose T, call a snapshot again,
re-enumerate a list or treat a normalized generated slot as the caller's ID.
Missing/type/count failures retain BIND-001/002/003. The shape overload validates
the template element descriptor even for zero items, while looking up the original
slot handle's ID. The zero-count list is real frozen input, not a missing value.

ParameterCapture.Validate<T>(in token,occurrence) is pure public infrastructure.
It validates initialization/descriptor then calls the one internal
ParameterConstraintValidator.Validate<T>(type,value,occurrence). None is a no-op
value constraint. NonNegativeInt64 is valid only on the declared nonnullable long
scalar occurrence and rejects negative data with BIND-005. Use a proven exact
closed long branch and Unsafe.As only after checking typeof(T)==typeof(long),
without boxing/reflection; never infer SQL representation from a runtime value.
This use-site guard is not a mutable TypeFacets range and cannot affect another
occurrence of the same parameter. Provider validation remains separate.

Add TYP-23 frozen scalar/list token identity and zero repeat snapshots; TYP-24
missing/type/count/list-index errors and zero-length shape validation; TYP-25
direct long constraint -1/0, None and invalid enum/carrier; TYP-26 original slot ID
lookup versus generated local ID and a wrong descriptor in a zero-count shape.
These are pure data/helper tests, without a compiler, provider or database dependency.

### E05 offset-time integration

For E05, implement the timetz SQL identity, OffsetTime/NullableOffsetTime descriptors, exact precision-0–9 capture and the two-component portable literal specified in Design precompile-coverage §2.1. Verify SQL NULL, midnight, the end-of-day endpoint, signed second offsets and failure on precision loss.
Require exact carrier and facets at definition, including absent scale/length. Test precision enforcement before and after snapshot, immutable identity and its nullable lift, and the closed OffsetTimeValue encoding against the Design byte goldens.

### E05 elapsed day-to-second intervals

Define DayToSecond and its nullable lift for interval-day-second / TimeSpan, p0–7 with default 6. Test the existing tag-12 literal, exact signed tick quantum before and after snapshot, zero, NULL, min/max and precision loss.

### A02 integer value carriers

Add the fixed int8, uint8, uint16, uint32 and decimal-integer identities, exact CLR carriers, their Nullable-prefixed variants and closed identity snapshots specified in the Design precompile-coverage section A02 integer value carriers. Use the existing structural integer tags for small carriers and new canonical tag 16 for BigInteger. Verify source type, SQL facet identity, nullable propagation, sign-extension boundaries and frozen typed values. The exact CLR carrier allowlist in this packet is extended by these five immutable carriers.

### Q03 PostgreSQL tuple identifiers

Consume the foundation-owned SqlTupleId and TypedLiteral.TupleIdValue to define the closed Types TupleId/NullableTupleId descriptors for postgresql.tid per Design §2.1. Verify scalar/list snapshots, typed NULL, all 48 bits, exact carrier and facet rejection, and tag 17 little-endian structural goldens. Keep PostgreSQL driver libraries outside this node.
