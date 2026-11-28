# ORM-NESTED — nested projections and result materialization

Status: `planned_candidate`; product implementation is **not authorized**.

## Fixed outcome and dependencies

Implement explicit nested rows and nested collections without relationship loading,
an identity map, implicit grouping of unrelated result rows or follow-up queries.
Use Design `implementation-spec.md`, `contracts.md`, `mature-execution.md` and
`java-execution-options.md` at the immutable batch revision; consume ORM-C01 and
ORM-C03–ORM-C06. Start: `ORM-FOUNDATION`; acceptance: `ORM-RELATIONAL`,
`ORM-ADVANCED-TYPES`, `ORM-GENERATOR` and `ORM-RENDER`.

The local task accepts neutral descriptors, static decoders and pure SQL fixtures.
Actual dialect/provider behavior belongs to the independent integration lanes.
Do not infer this feature from Dapper's multi-mapping overloads: the selected
Dapper.AOT integration composes an explicit generated RowFactory, and retains the
mature runtime's reader/disposal/async loop unchanged.

## Inherited semantics and exact files

Use jOOQ public commit `3c58109e7ab69772de75e640852935ee7e284177` (3.21.10):

| Source symbol | Fixed adaptation |
| --- | --- |
| `Multiset.acceptDefaultJSONEmulation`, `jsonxArrayaggEmulation` | Positional arrays of arrays, duplicate preservation, explicit collection cardinality and empty collection representation |
| `JSONArray.accept`, `JSONArrayAgg.accept0` | Cell-specific JSON construction and dialect aggregation; keep SQL NULL/JSON null separate |
| `Records.mapping(FunctionN)` | Direct typed constructor invocation in declared ordinal order |
| `Functions.nullOnAllNull`, `nullOnAnyNull` | Explicit policies only; a nullable joined DTO does not silently select one of these policies |
| `DefaultRecordMapper` constructor/member branches | Move known mapping decisions to generation; no runtime reflective constructor search |
| `ListAgg.accept` | Evidence that jOOQ's MySQL/Maria GROUP_CONCAT workaround can prepend/append session SET statements; do not import that behavior into one RenderedTemplate |

Own `src/Orm/Nested/` and `tests/Orm/Nested/`. Required implementation files:

| File / type | Required members |
| --- | --- |
| `AssemblyInfo.cs` | Explicit InternalsVisibleTo for Korda.Orm.Dialects.PostgreSql, Korda.Orm.Dialects.Sqlite, Korda.Orm.Dialects.MySql and Korda.Orm.Dialects.MariaDb; Contracts friendship is not transitive |
| `NestedRow.cs` | readonly `NestedRow<T>` with `HasValue`, guarded `Value`, `None`, `Some(T)` |
| `NestedOptions.cs` | immutable budgets: MaxBytes=1,048,576, MaxItems=10,000, MaxDepth=32; accepted ranges MaxBytes 2..1,048,576, MaxItems 0..10,000, MaxDepth 1..32; template-hash contribution |
| `NestedShape.cs` | `NestedShapeId`, ordered cell descriptors, logical member paths, physical widths, presence policy and static element mapping ID |
| `Nested.cs` | `Row<T>(Projection<T>)`, `Optional<T,TKey>(Projection<T>,Field<TKey> presenceKey)`, `NullOnAllNull<T>(Projection<T>)`, `Collect<T>(Query<T>,NestedOptions?)`, `Multiset<T>(Query<T>,NestedOptions?)` |
| Shared `Contracts/Nodes/Nested.cs` | `NestedRowNode`, `NestedOptionalRowNode`, `NestedMultisetNode`; immutable child/projection/contract-budget fields, coordinated through the contract owner |
| `NestedValidator.cs` | `ValidatePresence`, `ValidateCollectionSource`, `ValidateOrdering`, `ValidateCellEncoding` |
| `NestedProjectionLowering.cs` | `ExpandRow`, `AllocatePhysicalAliases`, `BuildShape`; no SQL string splicing |
| `NestedJsonDecoder.cs` | bounded reader-loop over one JSON value; delegate to generated per-cell readers and constructor calls, not a DbDataReader loop |
| `NestedDiagnostics.cs` | Exact messages below |
| Tests | `PresenceTests`, `OrdinalLayoutTests`, `CollectionDecoderTests`, `EncodingTests`, `BudgetTests`, `NativeConsumer` and four dialect SQL fixture sets |

NestedLowering and its Lower(SqlNode,SqlProfile) method remain internal; do not
make a public method expose internal SqlNode. The four explicit friend assemblies
can invoke it through AssemblyInfo.cs. Shared NestedShape/Budget descriptors
contain only immutable BCL/contract data,
not decoder delegates or references to this assembly. They live with the shared
node records. NestedProjectionLowering is a pure SqlNode-to-SqlNode transformation
and does not reference RenderContext; each explicit IDialectRules.Lower invokes
it before that profile's own lowering. Dialect writers consume the shared descriptors. This prevents a
Contracts/Language/Rendering reverse dependency on runtime decoder implementation.

Row returns a logical `Field<T>` with a nested-row SQL identity. Optional and
NullOnAllNull return `Field<NestedRow<T>>`. Collect and Multiset return
`Field<ImmutableArray<T>>`; their distinct node flags preserve ordered-sequence
versus unordered-bag intent. T is an explicitly generated [DbRow] type, a supported generated Row arity,
or a registered built-in scalar carrier. No runtime type/member discovery is added.

## Exact generator and result-shape seam

The contract owner adds the following pure data declarations in Contracts, with
the same namespace/accessibility policy as ResultShape. ResultShape.Columns is
physical reader columns; ResultShape.Members is the ordered logical projection.
The common CompiledMapping preflight compares DTO logical members against Members,
not against Columns.Length.

```csharp
public enum ResultMemberKind { Scalar, RequiredRow, OptionalRow, Collection }
public enum NestedPresencePolicy { Required, Key, AllNull }
public sealed record NestedBudget(int MaxBytes, int MaxItems, int MaxDepth);
public sealed record ResultMember(string Name, int FirstOrdinal, int Width,
    ResultMemberKind Kind, SqlTypeDescriptor LogicalType,
    NestedShapeDescriptor? Nested = null);
public sealed record NestedJsonMember(int CellIndex, string Name,
    ResultMemberKind Kind, SqlTypeDescriptor LogicalType,
    NestedShapeDescriptor? Nested = null, string? ConversionId = null);
public sealed record NestedShapeDescriptor(string Id,
    ImmutableArray<ResultColumn> RowColumns,
    ImmutableArray<ResultMember> RowMembers,
    ImmutableArray<NestedJsonMember> JsonMembers,
    NestedPresencePolicy Presence, NestedBudget Budget, string MappingId);
public sealed record ResultShape(ImmutableArray<ResultColumn> Columns,
    ImmutableArray<ResultMember> Members);
```

At the outer ResultShape, FirstOrdinal is absolute. Inside NestedShape.RowColumns
and RowMembers it is relative to that group's physical start. Required row begins
at relative 0. Optional row's presence discriminator is relative 0 and its payload
begins at 1. ReadChild computes absolute ordinal = outer group start + relative
ordinal. A collection's outer physical Width is exactly 1; its element descriptor
is not another DbDataReader column range. JsonMembers.CellIndex is a separate
zero-based JSON element-cell index, and JSON row arity is JsonMembers.Length,
never RowColumns.Length. A nested required row is one recursive JSON-array cell;
an optional row is one `[presence,payload]` cell; neither expands JSON parent arity.

Every physical ResultColumn keeps its physical SQL type/nullability. LogicalType
retains the DTO member's requirement. Optional payload columns are physically
nullable through join extension, while a non-null child member remains logically
non-null. BindReader uses the logical member requirement for its eventual typed
read delegate. ValidateReaderColumn uses the physical descriptor to validate actual
provider representation. Do not globally reject the logical child because the
physical joined column is nullable; only presence=1 reaches that child's non-null
reader and DBNull then fails KORM-MAP-003.

For each physical ordinal, Tokenize uses a leaf-specific synthetic RowMember,
never the enclosing NestedRow<T>/ImmutableArray<T> CLR carrier. A presence leaf is
required Int64/long. A collection payload leaf is required ReadOnlyMemory<byte>
with read conversion ID `nested.payload.utf8`; generated code binds exactly
`services.BindReader<ReadOnlyMemory<byte>>(physical.Type, "nested.payload.utf8")`
for an outer required collection and passes the owned bytes to the fixed decoder.
Inside an optional row, bind with the leaf's logical NonNull carrier descriptor
(same identity/facets/conversion ID), while ValidateColumn still receives the
physical nullable descriptor. Presence=0 skips that payload delegate entirely.
The original collection's logical member remains ImmutableArray<T> and is matched
to the generated child decoder, not to a scalar provider catalog entry.

| Profile | Physical collection SQL identity | Closed payload reader |
| --- | --- | --- |
| PostgreSQL jsonb_agg lowering | pg.jsonb | Native jsonb textual result to owned strict UTF-8; ordinary JsonbText reader unchanged |
| SQLite json_group_array lowering | text | Require TEXT storage on each row, then owned strict UTF-8 |
| MySQL JSON_ARRAYAGG lowering | json | Native JSON textual result to owned strict UTF-8; ordinary JsonText reader unchanged |
| MariaDB JSON_ARRAYAGG lowering | text | Native text result to owned strict UTF-8; no binary-JSON assumption |

Each provider registers that physical identity, `nested.payload.utf8` and closed
ReadOnlyMemory<byte> exactly once in the shared ProviderCodecCatalog. This adapter
checks actual representation, required DBNull and strict UTF-8, but does not parse
JSON, deserialize T or inspect a DTO. Required DBNull is KORM-MAP-003. Nested's
existing decoder enforces the shape/item/byte/depth limits before accepting DTOs;
driver string/field buffering can precede those checks. Do not route this transport
through JsonText.Parse and accidentally substitute its unrelated JSON type budget.

Conversion metadata is not lost at a nesting boundary. Each RowColumns entry keeps
its effective ResultColumn.ConversionId. Each Scalar JsonMember copies the matching
effective expression conversion ID; non-Scalar members require ConversionId=null
and use their child descriptor. Alias/CTE/derived references retain the ID before
this shape is built. The generator binds logical row readers from the physical
column ID plus any declared member conversion using the common effective-conversion
rule. For JSON it selects the fixed scalar wire encoder/reader from LogicalType and
ConversionId together; it does not call a DbDataReader converter against JSON text.

Execution owns the attribute declaration (no reference from Contracts to Nested):

```csharp
[AttributeUsage(AttributeTargets.Property | AttributeTargets.Field |
                AttributeTargets.Parameter, AllowMultiple = false, Inherited = false)]
public sealed class DbNestedAttribute : Attribute
{
    public DbNestedAttribute(ResultMemberKind kind) => Kind = kind;
    public ResultMemberKind Kind { get; }
}
```

Scalar is invalid for this attribute (ORMGEN004). RequiredRow requires a declared
child T; OptionalRow requires NestedRow<T>; Collection requires ImmutableArray<T>.
A record may use `[property: DbNested(ResultMemberKind.Collection)]`. The child must
be a known [DbRow] type or supported Row arity with one fixed constructor/member
plan, or a registered built-in scalar. Scalar collection elements use a one-cell
row array and return the decoded scalar directly; they do not inspect a constructor
or create another global scalar mapper. A cycle or static shape depth >32 is ORMGEN004. A conflicting property and
constructor-parameter annotation is ORMGEN004; matching annotations describe one
member. The generator follows only these explicit type-symbol edges, never an
assembly-wide or runtime member scan.

For nested row reads, generate a private method in the **parent** factory:

```csharp
private static Child ReadChild(DbDataReader reader, ReadOnlySpan<int> tokens,
    int groupStart, ChildReadPlan plan);
```

ChildReadPlan is a generated immutable type with one typed reader delegate and
relative physical offset per cell. ReadChild reads typed cells and calls the known
constructor/init setters. It never calls the child's standalone RowFactory.Tokenize;
only the outer factory tokenizes and checks the whole reader. The child constructor
and setters must be accessible from the parent's generated assembly. Accessible
internal members in that assembly work; inaccessible members of an external child
produce ORMGEN002 even if that external child has its own standalone mapper. This
is the fixed baseline; no cross-assembly reflective/accessibility workaround or
second registry is introduced.

The pure Nested module's JSON decoder seam is:

```csharp
public delegate T NestedElementReader<T>(ref Utf8JsonReader reader,
    NestedReadContext context);
public sealed record NestedReadContext(ReadOnlyMemory<byte> Payload,
    NestedShapeDescriptor Shape, string Path, int RemainingDepth);
public static class NestedJsonDecoder
{
    public static ImmutableArray<T> ReadCollection<T>(ReadOnlyMemory<byte> utf8,
        NestedReadContext context, NestedElementReader<T> readElement);
    public static ImmutableArray<T> ReadCollectionValue<T>(ref Utf8JsonReader reader,
        NestedReadContext context, NestedElementReader<T> readElement);
}
```

These are declaration signatures; method bodies follow the decoder algorithm
below. ReadCollection requires utf8 to be the same payload memory carried in the
context, validates its budget, initializes the one reader and calls ReadCollectionValue.
The value overload starts on an array/root error object and leaves the reader on
its matching end token. NestedReadContext is immutable; a child context keeps the
same Payload, selects its child Shape, appends its logical Path and decreases
RemainingDepth. Root remaining depth equals the configured MaxDepth; nonpositive
child depth fails KORM-NESTED-005. The same reader separately enforces actual JSON
container depth, so a new context cannot reset that limit. Each collection counts
its own MaxItems; the entire encoded subtree shares the root byte budget. Generated code
passes a cached static method group; it does not allocate a closure per element.
ReadCollection positions the reader at each element's StartArray; readElement
consumes exactly that row and returns with the reader on its EndArray. The outer
loop advances next. Recursive generated element readers share the same ref reader
and a child context path/budget; they never create a reader with reset depth limits.
Primitive cell readers are direct typed Utf8JsonReader methods; JSON-value cells
copy the exact source slice between TokenStartIndex and BytesConsumed into owned
JsonText after a bounded TrySkip. Nothing borrowed escapes the decoder call.

## Nested row layout and presence algorithm

A required row flattens its cells depth-first into the outer SELECT projection.
An optional row adds one physical Int64 discriminator immediately before that
row's flattened payload. Physical result ordinals are consecutive. Use aliases
`__korda_n{nodeIndex}_p` for presence and `__korda_n{nodeIndex}_c{cellIndex}` for
payload, reserving these names against user output aliases. Node indices are
assigned in final projection traversal order and included in the result shape.
The logical DTO member path remains in NestedShape; it is not reconstructed by
splitting a returned SQL alias on dots.

`Optional(child,presenceKey)` requires a key proven non-null in the child relation
before outer-join null extension. A base primary/unique non-null column qualifies;
a nullable expression or an arbitrary COALESCE does not. It must belong to the
same nullable relation scope as the child payload. Emit
`CAST(CASE WHEN key IS NULL THEN 0 ELSE 1 END AS <int64-type>)` for the discriminator,
where int64-type is BIGINT on PG, INTEGER on SQLite and SIGNED on MySQL/Maria.
The explicit cast makes the physical reader's long carrier unambiguous. A present child
whose projected nullable values are all NULL still has discriminator 1.

`NullOnAllNull(child)` is a separate explicit policy. Emit discriminator 0 only
when every flattened child value is SQL NULL, otherwise 1. Require stable cells
under the shared expression-stability rule because the SQL null tests repeat the
payload expressions. It intentionally treats a present all-null payload as absent;
callers choosing it accept that meaning. Do not infer it from T's CLR nullability.
Cast this policy's CASE discriminator to the same profile Int64 type as well.

The generated row-factory recipe is fixed:

1. Tokenize validates the complete physical field count, aliases and accepted
   provider/SQL representations before materializing the first row. It binds
   presence/payload ordinals from the invocation's expected result shape. Empty
   outer results follow Dapper's no-Tokenize behavior and do not promise a schema
   drift exception without a row.
2. Read discriminator with a non-null typed Int64 getter. Values other than 0/1
   fail `KORM-NESTED-002`.
3. For 0, assign NestedRow<T>.None and skip reading/constructing that child payload.
   This prevents non-nullable child members from throwing on an absent join row.
4. For 1, read cells in declared ordinal order, enforce each child's own null and
   conversion contract, call its generated constructor/init assignments, then
   wrap Some(value). Required row omits steps 2/3 and constructs directly.
5. Do not instantiate absent objects, group by aliases, deduplicate keys or retain
   a DbDataReader reference. The generated mapping method is called by the mature
   Dapper.AOT RowFactory.Read, never by a second execution loop.

Physical payload descriptors account for outer-join null extension. Logical
non-null child members are checked conditionally when presence=1; declaring every
child member nullable to work around an absent join is not the implementation.

## Collection source composition and order contract

The direct aggregate recipe below first handles a SELECT with fixed typed
projection, FROM/joins, WHERE/correlation and optional ORDER BY. Contract 0.3 also
requires the complete-source wrapper in the following subsection for DISTINCT,
GROUP BY/HAVING, set operations, windows and LIMIT/OFFSET. These clauses must not
be dropped or rejected merely because the initial direct recipe cannot absorb
them. Parent queries retain their independently supported SQL families.

Collect requires a nonempty explicit stable ORDER BY. Preserve the requested
sort-tuple order; ties have the SQL query's ordinary unspecified relative order.
A caller needing reproducible order across equal keys must supply a unique tie
breaker explicitly. The renderer does not invent such a key or require optional
schema metadata to infer one. A projection may omit order-key columns from its
transported DTO. Multiset accepts no order guarantee; if its source explicitly
contains an order, preserve it through the same ordered lowering. Tests compare
unordered output as a bag with counts, never as a set that erases duplicates.
The canonical ordered fixture uses id,seq to make its exact result reproducible.

All cell and sort expressions must be stable under the shared rule (columns,
parameters, literals and registered deterministic compositions). This permits
MariaDB's guard to evaluate the row JSON expression twice without changing
meaning. Volatile/unknown functions fail before rendering; no hidden materialized
query is invented. Correlation is an explicit outer relation reference in the
source WHERE and follows the common lexical scope validator.

### Complete-source wrapper and exact capability boundary

Follow jOOQ Multiset.acceptDefaultJSONEmulation's derived-input branch, while
explicitly reapplying collection ordering at the final JSON aggregate/window.
The pinned source itself has a TODO for that derived-table ordering; copied inner
ORDER BY is not a proof that an outer aggregate receives the requested order.
Implement this algorithm in `NestedCollectionInput.cs`:

1. Validate the original query with the shared scope/type/profile rules and retain
   its complete SELECT/set/CTE tree as S. Shared expansion runs before the dialect's
   NestedLowering; QUALIFY/DISTINCT ON in S therefore already have their accepted
   semantic graph. Do not reset DISTINCT, GROUP BY, HAVING, windows, set kinds,
   limits, offsets, conversion IDs or lexical references.
2. Give S's outputs collision-free internal ordinal aliases and build a derived
   relation D with the same declared output descriptors/conversion IDs. Preserve
   the alias/RelationId mapping; do not re-resolve textual names in an outer scope.
   Build each encoded row R from D's output columns, not by copying the original
   scalar expressions into the JSON constructor.
3. Rebind the requested order O to D. Reuse projected sort expressions by semantic
   expression identity. A hidden sort projection may be added to an ordinary
   non-DISTINCT, non-set SELECT when shared grouping validation permits it and its
   stable expression cannot alter cardinality. For DISTINCT/set outputs, require
   each sort key to be an output column or an expression reconstructible entirely
   from output columns; adding a hidden DISTINCT key would change the result and
   is forbidden. Missing representable order is KORM-NESTED-004 with reason
   `collection.order-not-projectable`, not silently unspecified ordering.
4. Keep source ORDER/LIMIT/OFFSET together inside S so row selection remains
   unchanged. Apply O again to the final collection aggregate/window; inner order
   alone is never relied upon. Use the four exact JSON encoders below with F=D
   and no additional filter: PG jsonb_agg, SQLite json_group_array, MySQL's full-
   frame JSON_ARRAYAGG window plus outer LIMIT1, or MariaDB's byte-budget guard.
   Project only logical cells into R; hidden order columns never leak into DTOs.
5. Preserve correlation to an ancestor query by RelationId. PostgreSQL, SQLite
   and MySQL 8.4 accept this correlated-derived form. MariaDB 11.8 does not: an
   S needing an ancestor reference inside D receives the exact
   `collection.correlated-derived` profile restriction. MariaDB still accepts an
   uncorrelated complete-source wrapper and the existing direct correlated recipe.
   A caller's static precomputed CTE/derived relation with correlation only in
   the immediate aggregate WHERE also remains admissible. Do not pretend this
   engine restriction is unknown C# construction or invent a session/temp-table
   execution sequence to bypass it.
6. Scalar subquery cells use their normal scalar cardinality/nullability and
   stability rules; they are not categorically forbidden. A lock stays on its
   original SELECT block and must pass that profile's native lock/context rules;
   never move it onto the aggregation query. A data-modifying CTE retains the
   shared top-level/context restriction and explicit command effect. This
   wrapper cannot hoist a mutation to a different scope or add a second command.
7. Apply the same stable-expression rule to the source and any encoder/guard that
   can duplicate evaluation. The wrapper does not promise optimizer
   materialization of volatile or potentially failing expressions. Keep exact
   per-operation failure/effect guards from the shared catalogue.

This closes the broad source-clause limitation for the three admitting profiles
and uncorrelated MariaDB sources. A MariaDB correlated source that requires the
derived layer has an explicit unsupported combination with its negative fixture;
it is not marked deferred or accepted through plain SQL. The ledger distinguishes
this profile combination from each independently supported SQL family.

The 2026-11-28 SQL probe used PostgreSQL 18.7, SQLite 3.53.4 and MySQL 8.4.11 and
verified correlated wrappers containing LIMIT, GROUP/HAVING, windows, DISTINCT,
UNION ALL and scalar-subquery cells. All preserved the expected duplicate/empty
parent results. MariaDB 11.8.10 rejected the same correlated-derived forms with
1054/42S22 and accepted the uncorrelated LIMIT wrapper. This is source-rule SQL
evidence, not a generated/Native compiler acceptance claim. The boundary agrees
with pinned [DerivedTable](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/DerivedTable.java),
[MySQL derived-table rules](https://dev.mysql.com/doc/refman/8.4/en/derived-tables.html)
and [MariaDB subquery restrictions](https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/selecting-data/subqueries/subquery-limitations).

## Fixed wire encoding and lossless cell codecs

A collection is one SQL result column containing a JSON array of row arrays.
An empty child result is `[]`, a one-row result is `[[cells...]]`, and duplicate
rows are repeated entries. The collection itself is non-null. A server SQL NULL
payload outside an explicitly nullable cell is a failure, not an empty collection.
A row array's arity is exactly NestedShape.JsonMembers.Length; object-member aliases
never participate in positional decoding.

| Cell type | Wire representation and read algorithm |
| --- | --- |
| Int16/Int32/Int64 | JSON integer token; TryGetInt64 then checked Int16/Int32 narrowing, or TryGetInt32/TryGetInt64 as appropriate; never convert through Double |
| Boolean | JSON true/false; Use the explicit 0/1-to-JSON-Boolean construction below for SQLite/MySQL/Maria; PG keeps its native Boolean |
| Text | JSON string; decode JSON escapes, including Unicode/embedded NUL, into an owned string |
| Decimal | Invariant decimal string in every dialect; parse checked decimal without exponent/thousands separators, then enforce p/s only when declared; an arithmetic/aggregate descriptor may have no p/s |
| UUID | Lowercase canonical D-format string; parse exact D form |
| Binary | Uppercase hexadecimal string; even-length and valid-digit checks, then owned bytes |
| Date/time/instant | Fixed ISO string from the registered advanced codec; enforce declared precision and temporal kind, never local-time parsing |
| SQL NULL | JSON null only for a nullable ordinary scalar cell |
| JSON / JSONB | Two-item cell envelope `[present,value]`: `[0,null]` is SQL NULL; `[1,null]` is JSON literal null; `[1,"null"]` is JSON string "null"; present value is embedded JSON, not JSON-quoted text |
| Nested optional row cell | `[presence,[child cells]]`; when presence=0 child payload is null, when 1 it has exact arity |
| Nested collection cell | The same array-of-row-arrays recursively; no double-encoded JSON string |

SQL writers use JSON constructors, not hand-escaped SQL concatenation. Decimal/
UUID/binary/temporal casts are explicit provider-approved lossless expressions;
an unsupported cell/profile pair fails `KORM-NESTED-006`. PG JSONB aggregation may
normalize JSON formatting/key order without changing values. SQLite/MySQL/Maria
must explicitly re-tag nested JSON after CASE/subquery boundaries: SQLite
`json(value)`, MySQL `CAST(value AS JSON)`, MariaDB `JSON_EXTRACT(value,'$')`.
Do not rely on an optimizer preserving a transient JSON subtype.

### Exact scalar encoder choices

For each nullable cell, retain SQL NULL with an outer CASE/null-preserving native
function. In particular SQLite hex(NULL) must not become an empty byte string.
The following table fixes the encoder; it is not an invitation to pick an
implementation at integration time.

| Value | PostgreSQL | SQLite | MySQL / MariaDB |
| --- | --- | --- | --- |
| Decimal | `CAST(x AS text)` | Existing validated decimal TEXT x; the explicit aggregate.int-sum.decimal variant uses `CAST(x AS TEXT)` from native INTEGER; other NUMERIC/REAL-backed sources rejected | `CAST(x AS CHAR CHARACTER SET utf8mb4)` |
| Binary | `upper(encode(x,'hex'))` | `CASE WHEN x IS NULL THEN NULL ELSE hex(x) END` | `HEX(x)` |
| UUID | `lower(CAST(x AS text))` | `lower(x)` for declared canonical UUID TEXT | `lower(x)` for declared CHAR(36) transport; binary UUID cell encoding is outside this baseline |
| Date | `to_char(x,'YYYY-MM-DD')` | Canonical date TEXT x | `DATE_FORMAT(x,'%Y-%m-%d')` |
| Time | `to_char(x,'HH24:MI:SS.US')` | Canonical time TEXT x | `TIME_FORMAT(x,'%H:%i:%s.%f')` |
| Local timestamp | `to_char(x,'YYYY-MM-DD"T"HH24:MI:SS.US')` | Canonical local timestamp TEXT x | `DATE_FORMAT(x,'%Y-%m-%dT%H:%i:%s.%f')` |
| UTC instant | `to_char(x AT TIME ZONE 'UTC','YYYY-MM-DD"T"HH24:MI:SS.US"Z"')` | Canonical UTC TEXT ending Z | `DATE_FORMAT(x,'%Y-%m-%dT%H:%i:%s.%fZ')` under the verified UTC session |

Canonical temporal strings contain exactly six fractional digits in nested
transport (zero-pad lower precision), date-only has none; decode to the declared
p<=6 precision and reject nonzero discarded digits. SQLite provider storage for
these nested-enabled identities uses that exact canonical text convention.
Do not route arbitrary legacy timestamp strings through this identity.

The initial nonidentity scalar JSON conversion set is closed: cast.int16.checked,
cast.int32.checked and the four aggregate conversion IDs fixed in ORM-EXPRESSIONS.
Cast IDs encode a JSON integer and decode with the target's checked integral range;
overflow is KORM-TYPE-005 with the conversion ID/path. The three decimal aggregate
IDs use the decimal-string rule; aggregate.floating.double requires a finite JSON
number and TryGetDouble. A nonnumber token is KORM-NESTED-003; a numeric token that
overflows the finite Double contract is KORM-TYPE-005. A native server JSON encoding
error remains that server error; nonfinite values never become an accepted DTO.
A different/custom ID
without a statically supplied encoding in this baseline fails KORM-NESTED-006 in
shape preflight, never a guessed ordinary-type decoder. Required JSON null/wrong
token/arity still follows KORM-NESTED-003; physical required DBNull remains MAP-003.
The known cast/aggregate conversion exception keeps TYPE-005 instead of being
rewrapped as a generic cell error. An aggregate directly in the source projection
uses the complete-source wrapper and keeps its effective conversion ID at D's
output column. A typed CTE/derived relation likewise retains an already computed
aggregate's conversion ID. Never nest a scalar aggregate expression illegally
inside the same-level JSON aggregate or erase its conversion metadata to avoid
that error.

For SQLite/MySQL/Maria Boolean x, build a JSON fragment from
`CASE WHEN x=0 THEN 'false' WHEN x=1 THEN 'true' ELSE
'{"$korda_invalid_boolean":true}' END`, then tag with SQLite json, MySQL CAST AS
JSON, or MariaDB JSON_EXTRACT(...,'$'). Apply an outer SQL-null branch when x is
NULL. The invalid object deliberately fails the Boolean token decoder instead of
coercing an arbitrary nonzero integer to true. PG's typed Boolean column has no
integer-coercion branch. For JSON cell envelopes use the same dialect tagging on
the original JSON payload and the explicit SQL-NULL presence bit.

## Four exact SQL lowerings

Let R be the dialect JSON constructor for the row's encoded cells, O the checked
sort list, F the source FROM/joins and W its WHERE including parent correlation.
Emit complete expressions from nodes; the symbols below describe the algorithm.
There is no additional round trip or per-parent query.

| Profile | Fixed correlated scalar expression |
| --- | --- |
| PostgreSQL | `COALESCE((SELECT jsonb_agg(R ORDER BY O) FROM F WHERE W), '[]'::jsonb)`; use jsonb_build_array for R |
| SQLite >=3.45 | `(SELECT json_group_array(R ORDER BY O) FROM F WHERE W)`; use json_array for R; native empty aggregate is `[]` |
| MySQL 8.4 | `COALESCE((SELECT JSON_ARRAYAGG(R) OVER (ORDER BY O ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) FROM F WHERE W LIMIT 1), JSON_ARRAY())` |
| MariaDB 11.8 | The guarded native aggregate CASE below; use JSON_ARRAY for R and JSON_ARRAYAGG with ORDER BY O |

For an unordered Multiset, omit aggregate ORDER BY on PG/SQLite/Maria; MySQL uses
ordinary JSON_ARRAYAGG without the window/LIMIT wrapper. MySQL's plain aggregate
order is unspecified, so it is never selected for Collect. The full window frame
is mandatory: its default frame could produce a prefix instead of the complete
collection. LIMIT 1 selects one identical full-frame result, not one child row
before the window operation.

MariaDB's exact single-statement CASE is:

```sql
SELECT CASE
  WHEN COUNT(*) = 0 THEN JSON_ARRAY()
  WHEN SUM(OCTET_LENGTH(R)) + COUNT(*) + 1
       > LEAST(B, @@session.group_concat_max_len)
    THEN JSON_OBJECT('$korda_error', 'nested-budget')
  ELSE JSON_ARRAYAGG(R ORDER BY O)
END
FROM F
WHERE W
```

B is the validated MaxBytes shape constant (at least 2), rendered as an invariant
integer and included in the template fingerprint. JSON_ARRAYAGG combines N encoded
row values using N-1 commas and two brackets; the sum of the UTF-8 row byte lengths
plus N+1 is the required upper bound. The actual constructor output is the measured
input to OCTET_LENGTH, so JSON escapes and multi-byte characters are counted after
encoding. The empty branch avoids SUM(NULL) and distinguishes no rows from an
aggregate failure. Do not replace the ELSE result's unexpected NULL with `[]`.
Each appearance of a parameter inside R is a separate final parameter occurrence.

The guard rejects before a truncated payload is accepted even if a truncated value
would parse as JSON. It does not promise MariaDB never allocates/intermediately
computes the aggregate; the contract is result integrity and bounded client
materialization. It issues no SET. The reserved error object cannot collide with
a valid collection because valid collections have an array root. Recognize its
exact key/value as `KORM-NESTED-005`; any other root object is `KORM-NESTED-003`.

## Generated decoder algorithm and ownership

The provider's static JSON codec supplies owned UTF-8 for one column. The generated
RowFactory calls the known NestedJsonDecoder.ReadCollection<T> and known static element reader;
no reflected generic construction, dynamic JSON mapping, serializer discovery or
callback per database row is introduced.

1. Check the payload byte count <= MaxBytes before allocating any child DTO/list.
   Configure Utf8JsonReader with MaxDepth and strict JSON settings. Validate the
   reserved error object first; otherwise require StartArray.
2. For each element require StartArray, check the next item count <= MaxItems, and
   read exactly JsonMembers.Length cells using generated typed methods. Each
   nullable cell tests JSON null explicitly; a non-nullable cell rejects it.
3. Read integer/decimal/text/JSON envelopes as specified above. Recursive shapes
   share a decreasing depth budget and the parent payload byte budget; they cannot
   reset limits by constructing another reader with default options.
4. Require EndArray after the last cell. Call the known DTO constructor and init
   setters in generated order, append to the local ImmutableArray builder, then
   advance to the next child. No all-null child row is dropped from a collection.
5. Require the outer EndArray and only trailing whitespace. Freeze to an owned
   ImmutableArray<T>. On failure discard the builder/temporary payload; allow the
   mature runtime's finally/disposal path to close reader/command.

No span, pooled byte buffer, JsonDocument element, provider buffer or reader state
escapes into a returned DTO. A provider can buffer a field before its typed codec
sees it; these limits are accepted-payload/object-count bounds, not a promise that
all driver/server allocations stop at MaxBytes. A streaming outer query still buffers each one nested
field. MaxBytes bounds encoded payload and MaxItems bounds object count; these are
not an exact managed-RSS or database working-memory promise. The template and
nested shape are reusable; decoder builders and payloads are invocation-local.

## Contract 0.3 compiler and complete-catalogue integration

Consume ORM-C07/C08 and Design's compiler/coverage specifications. N01 includes
Row/TableAsField/MULTISET/MULTISET_AGG and their existing typed result semantics;
this packet's first direct JSON recipe is not its final query-family whitelist.
Language Expansion owns the additional public SQL grammar and catalogue rows;
Nested owns the result shape, pure nesting transform and generated JSON decoder
contract. Keep existing dependencies and let Coverage accept the combined result;
do not add a reverse dependency on Coverage/Frontend.

Implement these additional steps:

1. Register every Nested.Row/Optional/NullOnAllNull/Collect/Multiset overload by
   exact symbol, including generated row degrees 1..22 and descriptor-based
   projections. The receiver/query/projection/presence arguments are SqlChild or
   ResultShapeReference; NestedOptions and presence policy are structural data.
   Runtime bytes/items/depth options cannot be reclassified as SQL parameters.
   Every statically chosen budget participates in the same shape/fingerprint.
2. Add `NestedSemanticRecipes.cs` as the module-side adapter to Language's shared
   SqlSemanticBuilder. Contribute pure node construction/shape-reference rules
   through the Language owner, using only Contracts node/descriptor data. The
   builder never references Nested decoder implementation; the adapter calls the
   builder and merges existing captured sidecars. Both runtime and compiler
   therefore create the same nested node, and deeper profile transformations
   still run once in the existing pure NestedLowering.
3. Consume portable ResultShape/NestedShapeDescriptor, MappingId, conversion IDs,
   presence and budget metadata under the normal mapping generator's versioned
   contract. Do not execute Projection or user DTO constructors to discover
   members. Reconstruct each physical leaf's own descriptor, preserve the logical
   member and bind the exact existing `nested.payload.utf8` codec. An optional
   child's physical nullable columns do not rewrite its logical non-null fields.
4. Analyze every nested query's full receiver/argument graph and lexical outer
   references. Preserve runtime input evaluation, snapshot and guard order across
   outer/nested source positions; final SQL occurrence order can differ. A value
   captured in a nested predicate is ordinary typed runtime data. Different
   nested source evaluations cannot be merged merely because their SQL matches.
5. Run common ExpansionLowering.BeforeDialect, the profile's
   NestedLowering/own-lowering stages and ExpansionLowering.AfterDialect in the
   fixed common pipeline. NestedCollectionInput builds the complete-source
   wrapper above. Nested receives Contracts profile data and uses its pure known
   profile rules; it never calls Rendering or Compiler and never starts execution.
   Reject an undeclared lowering output under the shared phase-closure check.
6. Freeze the complete physical/logical result shape into the compiled plan.
   The ordinary generated RowFactory still tokenizes the one DbDataReader and
   calls the existing typed nested decoders. Precompilation adds no custom reader
   loop, query-per-parent execution, object[] materializer, dynamic serializer or
   reflected DTO constructor. Build-time inputs contain MappingId/descriptor
   data, while generated runtime source statically references the concrete DTO
   and mapping factory selected by the ordinary generator.
7. Supply catalogue profile rows for each source/encoding/ordering combination.
   Unknown construction, unsupported correlated-derived grammar, unavailable cell
   codec, invalid presence proof and budget overflow keep distinct reasons/tests.
   None is a reason to erase the entire containing SQL family from the static
   language catalogue. Register additional conversion/cell encodings only as
   closed lossless rules with their own fixture; never infer one from CLR type.

Add `NestedCompilerMetadataTests` and these fixed corpus cases, using the existing
parents/children below. The wrapper examples project `[id,seq]` unless noted;
every asserted ordered sequence has explicit ORDER BY id,seq or its renamed
output equivalent:

| Case | Exact assertion |
| --- | --- |
| NESTPC-01 Static/ordinary shape parity | Row, Optional, Collect and Multiset produce identical normalized nodes, physical leaves, logical members, MappingId, conversion IDs, budgets, SQL/layout and fingerprints through both frontends. |
| NESTPC-02 Presence and decoder | A present child with nullable payload entirely NULL remains Some; an absent join key skips non-null child reads. Presence=2 fails KORM-NESTED-002, not absent. Results remain owned after reader/session disposal. |
| NESTPC-03 Runtime nested captures | Change a nested score threshold through two values and retain one SQL/shape; capture logs preserve outer/nested source order and shared Param identity even when SQL repeats that slot in JSON encoding/guards. |
| NESTPC-04 LIMIT/OFFSET source | Source ORDER BY id,seq LIMIT2 yields parent1 `[[1,1],[1,2]]`, parent2 `[]`; OFFSET1 LIMIT1 yields `[[1,2]]`. PG/SQLite/MySQL admit the correlated wrapper; Maria rejects that exact wrapper and accepts the uncorrelated source form. |
| NESTPC-05 GROUP/HAVING source | Project id,COUNT(*) grouped by id with HAVING COUNT(*)>1: parent1 `[[1,2]]`, parent2 `[]`. Preserve aggregate conversion metadata at the derived output. Maria's correlated-derived restriction is separate from its supported ordinary grouping family. |
| NESTPC-06 Window source | Project id,ROW_NUMBER() OVER(ORDER BY id,seq): parent1 `[[1,1],[1,2],[3,3]]`, parent2 `[]` on PG/SQLite/MySQL; window computation precedes collection aggregation. |
| NESTPC-07 DISTINCT source | DISTINCT id plus literal0 yields parent1 `[[1,0],[3,0]]`; no hidden order key changes DISTINCT cardinality. A request to sort by an unavailable source seq fails collection.order-not-projectable. |
| NESTPC-08 Set source | UNION ALL the correlated source with its id=3 branch: parent1 `[[1,1],[1,2],[3,0],[3,0]]`; retain both id3 occurrences. UNION DISTINCT has its separately reduced bag. |
| NESTPC-09 Scalar-subquery cell | Per child, a scalar COUNT over children with equal id yields parent1 `[[1,2],[1,2],[3,1]]`. Admit the direct stable-cell form on all four profiles; illegal scalar cardinality/nullability and volatile cells retain their precise failures. |
| NESTPC-10 Scope/CTE/phase | Read a static CTE in the nested source and retain its lexical identity; QUALIFY/DISTINCT ON apply before nesting. A source-local modifying CTE illegal in that profile/context fails rather than being hoisted into a new command. |
| NESTPC-11 Full-degree mappings | Typed rows9/22 and a 23-member declared DTO projection retain all cells in order with the existing normal generator. No hidden order/discriminator column becomes a DTO member; degree mismatch fails before dispatch. |
| NESTPC-12 Budget and transport | Defaults and a second known budget give their distinct fingerprints; runtime unknown budget is dynamic structure. Existing Maria 46/45-byte and 88/87-byte boundaries, nested depth/items, UTF-8 and SQL-null/JSON-null envelope cases run unchanged through generated plans. |

The local packet gate uses portable descriptors and shared semantic recipes with
the normal mapping generator; it does not pretend a small test adapter is the
production C# frontend. Integration repeats these cases with real source rewrite,
runtime AST/render/layout fault guards, Dapper.AOT execution and four-profile
outcomes. Representative probe results do not replace that final gate.

## Exact fixtures, diagnostics and acceptance

Use parents `(1),(2)` and children `(seq,id,parent,name,score)`:
`(0,3,1,'z',30)`, `(1,1,1,'a',NULL)`, `(2,1,1,'a',NULL)`. Total order is id,seq.
Collect for parent1 must return exactly `[[1,"a",null],[1,"a",null],[3,"z",30]]`;
parent2 returns `[]`. The repeated row remains twice. A nullable optional address
fixture has non-null key but all nullable projected fields NULL; it is present.
A missing key under left join is absent, even when child fields are non-nullable.

| Code | Fixed message and fixture |
| --- | --- |
| `KORM-NESTED-001` | `Nested row '{path}' has no valid presence proof.` Nullable/mismatched relation key |
| `KORM-NESTED-002` | `Nested presence at '{path}' must be 0 or 1.` NULL/-1/2 discriminator |
| `KORM-NESTED-003` | `Nested payload at '{path}' does not match shape '{shape}'.` Wrong arity, root token, cell kind or unexpected SQL NULL |
| `KORM-NESTED-004` | `Nested query feature '{feature}' has no accepted lowering for '{profile}'.` Missing requested order, volatile cell, unsupported source clause |
| `KORM-NESTED-005` | `Nested payload at '{path}' exceeds its declared item/byte/depth budget.` Local decoder overflow or Maria sentinel |
| `KORM-NESTED-006` | `Nested cell '{type}' has no lossless encoding for '{profile}'.` Unsupported scalar/profile conversion |

Mandatory decoder cases: zero/one/many, duplicate rows, reordered/missing/extra
cells, Int64 9,007,199,254,740,993 and extrema, decimal limits, embedded NUL/Unicode,
SQL NULL versus JSON-null envelopes, malformed UTF-8/JSON, arrays at every depth,
MaxItems+1, MaxBytes+1 and MaxDepth+1. A present invalid child must throw, not become
absent. Independently verify outputs after the outer reader/session is disposed.

The local 2026-11-28 research probe ran the ordered correlated SQL on PostgreSQL
18.7, MySQL 8.4.11 and MariaDB 11.8.10, preserving duplicates/nulls/empty parents.
A separate MariaDB guard probe used three rows including a multi-byte `猫`: sum
bound and actual payload were both 46 bytes; cap=budget=46 returned full data,
cap45 or budget45 returned the error object, and empty input with cap4/budget2
returned `[]`. These are evidence for the selected lowering, not product acceptance.
A second seven-value witness included empty text, double quote, backslash,
newline, NUL, emoji+CJK and text "null"; bound and actual were 88 bytes, cap 88
preserved all values and cap 87 returned the error object. Future implementation
must repeat these boundaries through actual generated parameter/layout paths on
every accepted build.

Run pure shape/generator fixtures and a driver-free Native AOT decoder consumer.
Integration separately runs actual SQL/provider layouts, nested errors during
streaming, early outer disposal and ordinary transaction/cancellation ownership.
Retain Dapper's execution loop; the only generated work is typed cell/DTO decoding.
Stop at the reviewed task PR, without product authorization, publication, merge,
legacy removal or implicit relationship loading.

Primary sources: [jOOQ Multiset](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/Multiset.java),
[JSONArrayAgg](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/JSONArrayAgg.java),
[MySQL aggregate/window semantics](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html),
[MariaDB aggregate limit](https://mariadb.com/docs/server/reference/sql-functions/aggregate-functions/json_arrayagg),
[SQLite JSON](https://www.sqlite.org/json1.html).

## Exact local runner contract

This task owns `tests/Orm/Nested/verify.py`,
`tests/Orm/Nested/Korda.Orm.Nested.Tests.csproj` and its Program/fixture files.
The CI command, from repository root with no additional flags, is:

```sh
python3 tests/Orm/Nested/verify.py
```

The runner compiles the packet's positive/negative declaration cases, publishes
its actual consumer with `dotnet publish tests/Orm/Nested/Korda.Orm.Nested.Tests.csproj -c Release -r linux-x64 -p:PublishAot=true`,
then executes that native consumer and asserts RuntimeFeature.IsDynamicCodeSupported
is false. Use the repository's pinned SDK/restore settings; place outputs under
artifacts, never beside source. Run this packet's enumerated pure fixtures and
report individual case failures with nonzero exit. The runner does not start a
database, accept an absent peer as a passing stub, or claim live SQL correctness.
Real four-server rows, faults and SQL execution remain ORM-INTEGRATION's gate.
