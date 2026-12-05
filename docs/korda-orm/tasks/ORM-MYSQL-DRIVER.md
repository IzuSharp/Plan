# ORM-MYSQL-DRIVER — exact MySqlConnector transport and two server profiles

Status: `planned_candidate`; product implementation is **not authorized**.

## Fixed outcome and dependencies

Use MySqlConnector **3.0.0**, source commit
`95875a195369f0dd804f63ded2f95da3fed59ec2`, and the unchanged Dapper.AOT 1.1.0
runtime through ORM-EXECUTION's typed layout factory. MySQL `mysql-8.4`
[8.4.0,8.5.0) and MariaDB `mariadb-11.8` [11.8.0,11.9.0) are distinct mandatory
profiles. One driver does not imply equal SQL or metadata semantics. The research
servers were MySQL 8.4.11 and MariaDB 11.8.10.

Read the graph-pinned implementation-spec, mature-execution, generation-integration
and contracts ORM-C01/C03–C06, plus the two pure dialect packets and
ORM-ADVANCED-TYPES/ORM-NESTED. Start after ORM-FOUNDATION; acceptance requires
ORM-EXECUTION, ORM-BATCH, ORM-MULTIRESULT, ORM-SCHEMA, ORM-ADVANCED-TYPES, ORM-MYSQL-DIALECT and
ORM-MARIADB-DIALECT. Scalar work can
start from shared fixtures without waiting for another provider.

## Files, public endpoints and source reuse

Own `src/Orm/Providers/MySql/` and `tests/Orm/Providers/MySql/`.
The project is `Korda.Orm.MySql.csproj`, namespace `Korda.Orm.MySql`, referencing
Execution, SchemaModel, AdvancedTypes, both pure MySQL/MariaDB dialects and
MySqlConnector. Foundation/CI own root/project registration. Add these exact files:

| File / type | Required implementation |
| --- | --- |
| `SessionFactory.cs` / `MySqlSession` | The explicit-family OpenAsync/BorrowAsync below |
| `ProviderServices.cs` / `MySqlServices` | Verified immutable family/profile, `(true,true,true)` capabilities, codec catalog and LayoutCommandFactory |
| `ParameterCodec.cs` / `MySqlParameterEncoder` | Create<T>; explicit MySqlDbType, Direction=Input, validated facets and storage value |
| `ReaderCodec.cs` | Closed typed getter/conversion delegates; family-specific storage checks |
| `Codecs/ScalarCodecs.cs`, `JsonCodec.cs`, `TemporalCodecs.cs` | Exact declared support and validation tables below |
| `ServerProfile.cs` | Family/version/mode/client-option verification; never issue SET |
| `MetadataReader.cs` / `MySqlCatalogReader` | Borrowed read-only acquisition, full-pass comparison and shared transform |
| `Metadata/CatalogQueries.cs` | Fixed table/column/key/FK queries, with explicit family-specific projection where necessary |
| `Metadata/DdlScanner.cs` | Bounded SHOW CREATE column/default/generated/JSON recognition; no arbitrary SQL execution |
| `Metadata/TypeDecoder.cs` | Signedness/facets/charset/collation/native JSON versus MariaDB text distinctions |

```csharp
public static class MySqlSession
{
    public static Task<OrmSession> OpenAsync(MySqlDataSource dataSource,
        DatabaseFamily family, CommandOptions? options = null,
        CancellationToken cancellationToken = default);
    public static Task<OrmSession> BorrowAsync(MySqlConnection connection,
        DatabaseFamily family, MySqlTransaction? transaction = null,
        CommandOptions? options = null,
        CancellationToken cancellationToken = default);
}
public sealed class MySqlCatalogReader : ISchemaCatalogReader
{
    public Task<SchemaSnapshot> ReadAsync(DbConnection connection,
        SchemaReadOptions options, CancellationToken cancellationToken = default);
}
public sealed class MySqlServices : ProviderServices
{
    public static ProviderCodecCatalog DefaultCodecs(DatabaseFamily family);
    public MySqlServices(SqlProfile profile, ProviderCodecCatalog codecs);
    // Implement every ProviderServices abstract member exactly as ORM-EXECUTION.
}
```

DefaultCodecs accepts only MySql/MariaDb and returns that family's immutable closed
catalog; OpenAsync/BorrowAsync pass it to MySqlServices. The infrastructure
constructor accepts an already verified profile plus a complete catalog, checks
family/settings structurally and performs no I/O. Advanced callers copy the
matching DefaultCodecs(family) into ProviderCodecCatalogBuilder, add known closed
instances, Build once and use OrmSession.Own/Borrow with the same verified profile.
Defaults cannot be overwritten. The encoder/read services consume only this
injected registry and Execution's exact write/read codec interfaces. Do not reuse
the other family's catalog merely because both services wrap MySqlConnection.

The only admitted family arguments are MySql and MariaDb. Missing/other family is
an argument error carrying KORM-EXEC-001; do not infer it solely from the driver
class. The catalog reader takes the explicit family from options.Profile.

| Mature source symbol | Local use |
| --- | --- |
| [MySqlCommand](https://github.com/mysql-net/MySqlConnector/blob/95875a195369f0dd804f63ded2f95da3fed59ec2/src/MySqlConnector/MySqlCommand.cs) | Real sync/async execution, command timeout, cancellation, transaction association |
| [MySqlParameter](https://github.com/mysql-net/MySqlConnector/blob/95875a195369f0dd804f63ded2f95da3fed59ec2/src/MySqlConnector/MySqlParameter.cs) | Explicit MySqlDbType before Value prevents unintentional inference; retain mature text/binary protocol serialization |
| [MySqlDataReader](https://github.com/mysql-net/MySqlConnector/blob/95875a195369f0dd804f63ded2f95da3fed59ec2/src/MySqlConnector/MySqlDataReader.cs) | Typed values, result metadata and ownership |
| [MySqlConnectionStringBuilder](https://github.com/mysql-net/MySqlConnector/blob/95875a195369f0dd804f63ded2f95da3fed59ec2/src/MySqlConnector/MySqlConnectionStringBuilder.cs) | Named conversion-related options; never dump connection strings |
| jOOQ MySQLDatabase/MariaDBDatabase at the pinned 3.21.10 source | Catalog semantics and family distinctions; no port of JDBC execution/pooling |

## Opening, borrowing and compatibility verification

1. Validate public arguments, family, timeout and pre-cancellation. OpenAsync gets
   one connection from the caller-owned data source and owns only that connection.
   BorrowAsync requires it already open and verifies same-instance transaction
   association. Both must be called without another active operation on that
   connection; the returned session subsequently enforces its own operation lease.
2. Inspect only the named client conversion settings using the driver's builder:
   TreatTinyAsBoolean=false, GuidFormat=None, DateTimeKind=Unspecified,
   AllowZeroDateTime=false, ConvertZeroDateTime=false, IgnoreCommandTransaction=false,
   NoBackslashEscapes=true. MySqlConnector's text serializer reads the client
   option independently of the session SQL mode. Both must agree to preserve
   bound text and binary values.
   Reject mismatch with EXEC-001. Do not change these settings or silently coerce
   all CHAR(36) to Guid or TINYINT(1) to bool. The application configures its source.
3. Execute one read-only command, associated with the supplied transaction:

```sql
SELECT VERSION(), @@version_comment, @@session.sql_mode,
       @@session.character_set_connection, @@lower_case_table_names,
       @@session.time_zone, @@session.group_concat_max_len;
```

4. Parse the actual product version: a MariaDB marker must match family MariaDb;
   parse its actual 11.8 version rather than a compatibility prefix such as 5.5.5.
   MySql requires a MySQL 8.4 server, with no MariaDB marker. Reject another product
   or interval. Split sql_mode on commas using ordinal case-insensitive keyword
   comparison; require NO_BACKSLASH_ESCAPES, ONLY_FULL_GROUP_BY and STRICT_TRANS_TABLES.
   Both families reject HIGH_NOT_PRECEDENCE. MariaDB additionally rejects ORACLE,
   SIMULTANEOUS_ASSIGNMENT and EMPTY_STRING_IS_NULL modes in this profile. Require utf8mb4 and time_zone=`+00:00`; an unexpanded `SYSTEM` value is
   not proof of the required timezone. Keep the observed lower_case_table_names
   value 0/1/2 in the immutable profile.
5. Retain group_concat_max_len as a verified MariaDB nested-transport limit; never
   raise it with SET. The ORM-NESTED SQL guard returns its dedicated error envelope
   when actual bytes exceed either that limit or the declared payload budget.
   Treat the setting as semantic metadata for the relevant nested profile; never
   infer successful complete JSON solely because the command returned a string.
6. Construct services and return Own/Borrow. On failure dispose an acquired
   connection while preserving the primary exception, and leave borrowed resources
   untouched. The session never disposes the caller data source/transaction,
   commits, retries, enables automatic prepare or manages a private pool.

The pure profiles and templates include semantic mode/timezone settings. A caller
changing them on the underlying connection must create a newly verified session;
mutating a profile or template in place is forbidden. Do not add a verification
round trip before every application query. Sources on which these constraints
cannot be established fail closed rather than selecting a guessed profile.

## Exact codecs and binding sequence

ProviderServices.ValidateConnection(DbConnection,DbTransaction?) performs static
`is` checks for MySqlConnection/MySqlTransaction and checks an optional transaction's
Connection is non-null and ReferenceEquals the supplied connection. Own/Borrow and
terminal preflight call it; mismatch/completed transaction is EXEC-001 before any
command. It performs no hidden network/settings query.

Codec diagnostics are fixed: missing parameter codec BIND-005; missing result
codec/unknown read conversion/wrong closed T MAP-002; known conversion failure or
checked result overflow TYPE-005; required DBNull MAP-003. Pure unsupported
advanced SQL operations retain TYPE-004. Lookup failure occurs before command
creation and never enables a runtime fallback.

BindDynamicReader(SqlTypeDescriptor,string?) selects only a statically closed
scalar read codec and wraps its typed result in DynamicCell<T>. It is prebound once
per declared dynamic-record column; no per-row type lookup, CLR type synthesis or
provider-specific dynamic mapper is permitted. Unsupported cells fail before
execution. BindReader/BindDynamicReader share DBNull, conversion and storage policy.

ProviderServices.ValidateValue<T>(SqlType<T>,T,ParameterOccurrence) uses the same
closed codec validation helper before session admission and command creation.
The ordinary typed-value path and defensive Create first use the Contracts-owned
ParameterConstraintValidator.Validate<T>(SqlType<T>, T, ParameterOccurrence).
PreparedParameterWriter uses public ParameterCapture.Validate(in token, occurrence)
to reach that same rule before codec validation. Do not implement a provider copy
or turn the occurrence constraint into a global SqlType restriction. None permits
ordinary values; direct-frame NonNegativeInt64 rejects a negative value with
BIND-005, and an unknown constraint or incompatible carrier/descriptor with
BIND-002. The pure helper invokes no codec, conversion, snapshot or user callback.
The closed codec checks the actual immutable value against provider range/precision/storage
requirements, with diagnostics containing type/facet context rather than values.
Create<T> calls the same helper defensively; it never discovers layout or selects
an unregistered fallback. Capture/freeze still owns mutable-value snapshotting.

Create<T> requires the admitted MySQL command or batch-command target. Resolve a statically registered codec by SQL type
identity/nullability and any explicit conversion ID. Run source validation,
ToStore, store validation, then create MySqlParameter. Assign ParameterName
from occurrence.Name (rendered pN, canonical Raw name or empty Raw position), MySqlDbType before Value, Direction=Input and validated precision/
scale. Leave input text/binary Size at its default0; validate length without using
parameter Size as a truncation mechanism. A
nullable SQL value uses DBNull.Value with that same explicit type. The caller adds
the parameter exactly once. Size/precision/scale never silently truncate or round.
The driver's object Value boundary boxes value types; no no-boxing claim is made.

| Identity / CLR | MySqlDbType / transport | Closed read/validation |
| --- | --- | --- |
| int16 / short | Int16 | GetInt16; no implicit narrowing |
| int32 / int | Int32 | GetInt32; signed Int64 narrowing needs an explicit checked conversion |
| int64 / long | Int64 | GetInt64, exact signed range |
| declared uint64 / ulong | UInt64 | GetFieldValue<ulong>; 2^63 is not silently read as negative Int64 |
| boolean / bool | Byte, stored sbyte 0/1 | Read the declared integral storage and require 0/1; TINYINT(1) alone is not metadata proof of Boolean intent |
| text / string | VarChar or Text according to declared type/length | GetString, validated character length and charset; do not infer Guid |
| binary / byte[] | VarBinary/Blob according to descriptor | Owned byte[]; no text conversion |
| decimal(p,s) / decimal | NewDecimal | GetMySqlDecimal().ToString plus the exact checked parse below; p<=28 and exact p/s fit for declared facets; unknown-result facets do not permit rounding |
| float32 / float; float64 / double | Float; Double | Closed typed getter for declared floating identity only |
| UUID / Guid | String transport of canonical lowercase D text into CHAR(36) | GetString then ParseExact D; binary UUID/byte-order variants outside this baseline |
| JSON / JsonText on MySQL | JSON, validated string transport | Read JSON text and validate neutral JsonText; compare decoded structure |
| JSON / JsonText on MariaDB | JSON parameter with validated text storage | Do not claim MySQL binary JSON storage; retain MariaDB catalog representation |
| date / DateOnly | Date | Exact supported calendar range; zero/invalid date fails |
| local time / TimeOnly | Time | [00:00,24:00), p<=6; negative or >=24h TIME needs a separate duration identity and is rejected |
| local timestamp / DateTime | DateTime | Kind=Unspecified; year1000..9999 and exact fractional precision |
| instant / UTC DateTime or zero-offset DateTimeOffset | Timestamp, explicit UTC store conversion | Session +00:00 required; reject offsets/kinds/ranges outside the declared baseline |

Register the built-in result codecs `cast.int16.checked` and
`cast.int32.checked`. The first accepts only logical int16 with short/short?, the
second only int32 with int/int?. The expression/dialect emits CAST AS SIGNED;
MySQL exposes its result as signed Int64. MariaDB 11.8 exposes signed INT or
BIGINT according to the operand, including signed INT for CAST(32767 AS SIGNED). ValidateResult uses Execution's
effective read-ID rule, so a member without an attribute consumes the column ID.
ValidateReaderColumn checks the family-specific signed wire representation for these
explicit IDs, and BindReader returns one cached delegate that applies DBNull
policy, calls GetInt64, then `checked((short)value)` or `checked((int)value)`.
Overflow is TYPE-005 retaining OverflowException; required DBNull is MAP-003;
unsigned, decimal, floating/text storage, wrong logical ID/T or conflicting
member/column conversion IDs are MAP-002. Do not use Convert.ChangeType or a
driver getter that silently changes the allowed native representation.

Ordinary int16/int32 column codecs continue to require their declared native
signed integer width. These cast codecs do not make an arbitrary BIGINT projection
compatible with a short/int DTO. Promoted arithmetic uses its Int64/Double/Decimal
descriptor and null ConversionId, never either narrowing ID. Native server errors
from the SQL cast propagate unchanged.

Run the exact same fixtures on both families: CAST(32767 AS SIGNED) and
CAST(-32768 AS SIGNED) to short, CAST(2147483647 AS SIGNED) to int, nullable NULL
to int?, and 32768/-32769/2147483648 under the corresponding declared cast ID.
Boundary values pass; the three out-of-range results fail TYPE-005. A plain BIGINT
column mapped as short without the explicit cast ID fails MAP-002, even when its
current value would fit. Equal member/column IDs execute the conversion once;
different non-null IDs fail before CreateCommand.

Each family's default catalog also registers `nested.payload.utf8` closed over
ReadOnlyMemory<byte> for its declared physical collection identity: native JSON
for MySQL and the declared text/JSON-alias transport for MariaDB. ValidateColumn
uses the actual family representation, never the outer ImmutableArray<T> member.
The delegate requires non-DBNull, gets the provider JSON text, strictly encodes
with `new UTF8Encoding(false,true)` into newly owned bytes and returns their
ReadOnlyMemory<byte>. Required DBNull is MAP-003, wrong storage MAP-002 and invalid
Unicode conversion TYPE-005; the generated bounded decoder owns JSON shape and
budget errors. Ordinary JSON/text mappings are unchanged. Optional presence is
explicitly CAST AS SIGNED with logical Int64, so its synthetic member uses the
ordinary Int64 reader without an Int32 conversion. MaxBytes constrains accepted
payload and does not promise no larger intermediate provider buffer.

Decimal result descriptors from promoted arithmetic have no inferred p/s. Do not
copy operand facets or emit a lossy default CAST AS DECIMAL to manufacture them.
The pinned driver's DecimalColumnReader uses Utf8Parser.TryParse into decimal;
successful parsing alone cannot certify that every original digit survived.
Fix the scalar and aggregate/arithmetic decimal read path as follows, retaining
the mature public MySqlDataReader.GetMySqlDecimal transport:

1. After the single DBNull policy and native DECIMAL representation check, call
   `GetMySqlDecimal(ordinal).ToString()` for the original value text. Do not call
   MySqlDecimal.Value or GetDecimal and treat its result as proof of exactness.
2. Admit exactly ASCII `-?[0-9]+(\.[0-9]+)?`. No exponent, plus sign, grouping,
   whitespace, missing integer/fraction digits, NaN or Infinity is accepted. Reject
   any other grammar with TYPE-005; never pass through float/double.
3. Canonicalize the original text by removing leading integer zeroes (leaving one
   zero), removing trailing fractional zeroes and an empty decimal point, and
   removing a negative sign when both portions are zero. Preserve every other
   digit and the sign. This normalization does not round or truncate a nonzero
   digit.
4. Parse with decimal.Parse and exactly NumberStyles.AllowLeadingSign |
   NumberStyles.AllowDecimalPoint, CultureInfo.InvariantCulture. Format the parsed
   value with `"0.############################"` and the same culture, normalize
   zero, and require Ordinal equality with step3's canonical original. A range
   failure or unequal text is TYPE-005, retaining the underlying exception or a
   deliberate precision-loss exception without including the value in its message.
5. Apply declared p/s validation when present; absent result facets add no guessed
   constraint. Return that exact decimal/decimal? value. Unknown facets do not grant
   arbitrary-precision representation or relax input facet checks.

Add fixtures with exact text1.2300→decimal1.23 and negative/leading-zero
normalization; decimal.MaxValue and1e-28 expressed in plain decimal syntax pass
when the descriptor has no facets. The plain decimal
`0.123456789012345678901234567891` must fail TYPE-005 if parsing would round it.
An exponent-form raw string is a negative helper fixture, not a new accepted
MySQL numeric wire form. PG/MySQL/Maria server arithmetic behavior remains native;
this read check prevents a second silent CLR precision loss after the server result.

The common portable instant baseline is 1970-01-01T00:00:01Z through
2038-01-19T03:14:07.499999Z, subject to declared precision. MariaDB may support a
wider native range; this profile does not silently widen a portable descriptor.
The local DATETIME baseline likewise caps its final day at
9999-12-31T23:59:59.499999, following the documented supported fractional range.
Zero dates and automatic MinValue conversion are prohibited. Required/nullable
and conversion NULL policy are applied by the typed reader delegate exactly once.
A false precision claim is rejected before send even if the server could round it.

BindReader<T> returns a closed getter/conversion delegate during mapping Bind;
Read invokes the cached delegate without a per-row catalog lookup. Tokenize calls
ValidateReaderColumn once for each actual ordinal/type/name. A decoder encountering
invalid data or a required NULL produces MAP-003 for required NULL or TYPE-005 for a failed known conversion with safe ordinal/type
context and the original exception. An absent codec is BIND-005 for parameter-codec lookup, never
reflection mapping. Arrays/ranges/pg.jsonb/composites and arbitrary native enum/
domain codecs are unsupported here; an explicit portable text conversion is a
separate declared representation.

Timestamp reading uses GetDateTime under the required Unspecified driver setting,
then DateTime.SpecifyKind(value,Utc) (or its zero-offset DateTimeOffset) only for
the explicit instant descriptor and verified +00:00 session. Local DATETIME stays
Unspecified. This reattaches the known storage timezone; it never guesses the
application machine's local timezone. Supported boundary references are the
[MySQL 8.4 date/time ranges](https://dev.mysql.com/doc/refman/8.4/en/datetime.html).

Aggregate IDs `aggregate.int-sum.decimal`, `aggregate.decimal-sum.decimal` and
`aggregate.numeric-avg.decimal` read the native exact decimal result into checked
decimal?, preserving empty NULL and rejecting values outside the CLR subset.
`aggregate.floating.double` reads the native approximate result. No CAST AS SIGNED
or Convert.ChangeType narrows a SUM merely to share an Int64 DTO. These are explicit
result conversions and do not weaken ordinary parameter/storage identity checks.

## Read-only catalog acquisition and coherent model construction

ReadAsync requires an open MySqlConnection, explicit profile and no active caller
operation/transaction. The tool owns the open connection; the adapter never opens,
closes, starts/commits a transaction, issues SET, DDL or samples application rows.
Use only metadata visible to the caller. Retain TABLE_CATALOG (normally `def`) in
stable identities and TABLE_SCHEMA as the database/schema name. Generated SQL
qualification is schema+local name, not catalog.schema.local. Case behavior is
validated against lower_case_table_names; never apply universal lowercase to IDs.

Verify admission under the ordinary metadata account on each engine. Acquire a
valid catalog at idle. Repeat after ADO.NET BeginTransaction, SQL-issued START
TRANSACTION READ ONLY and START TRANSACTION READ WRITE. Each active case must
reject acquisition, keep an earlier caller savepoint and a subsequent rollback
usable, and allow the idle acquisition to succeed afterward. Exercise an active
reader and confirm that it can continue reading after rejection.

Observe the current state without changing the caller's transaction. MariaDB
exposes its session in_transaction flag. MySQL requires a reviewed same-session
observation that works with normal catalog privileges and performance_schema
disabled. Absence of rows or counters interpreted as transaction state cannot
establish admission. Keep this acceptance condition open until both the idle
and active cases pass on the approved driver. [Design decision](https://github.com/IzuSharp/Korda-Design/blob/9bd9fee63d5cb55f89644517773b045f11db2af4/docs/korda-orm/dialects-and-generation.md#mysql-family-catalog-transaction-admission)

Execute the following fixed queries for every complete catalog pass. All collect
the same selected user-schema set conservatively; shared filtering is performed
later. No include/exclude pattern becomes an SQL fragment.

```sql
SELECT TABLE_CATALOG,TABLE_SCHEMA,TABLE_NAME,TABLE_TYPE,ENGINE
FROM information_schema.TABLES
WHERE TABLE_SCHEMA NOT IN ('mysql','information_schema','performance_schema','sys')
ORDER BY TABLE_SCHEMA,TABLE_NAME;

SELECT TABLE_CATALOG,TABLE_SCHEMA,TABLE_NAME,COLUMN_NAME,ORDINAL_POSITION,
       COLUMN_DEFAULT,IS_NULLABLE,DATA_TYPE,COLUMN_TYPE,
       CHARACTER_MAXIMUM_LENGTH,NUMERIC_PRECISION,NUMERIC_SCALE,
       DATETIME_PRECISION,CHARACTER_SET_NAME,COLLATION_NAME,
       EXTRA,GENERATION_EXPRESSION
FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA NOT IN ('mysql','information_schema','performance_schema','sys')
ORDER BY TABLE_SCHEMA,TABLE_NAME,ORDINAL_POSITION;

SELECT tc.CONSTRAINT_CATALOG,tc.CONSTRAINT_SCHEMA,tc.TABLE_NAME,
       tc.CONSTRAINT_NAME,tc.CONSTRAINT_TYPE,kcu.ORDINAL_POSITION,
       kcu.COLUMN_NAME,kcu.REFERENCED_TABLE_SCHEMA,kcu.REFERENCED_TABLE_NAME,
       kcu.REFERENCED_COLUMN_NAME,kcu.POSITION_IN_UNIQUE_CONSTRAINT
FROM information_schema.TABLE_CONSTRAINTS tc
JOIN information_schema.KEY_COLUMN_USAGE kcu
  ON tc.CONSTRAINT_CATALOG=kcu.CONSTRAINT_CATALOG
 AND tc.CONSTRAINT_SCHEMA=kcu.CONSTRAINT_SCHEMA
 AND tc.TABLE_NAME=kcu.TABLE_NAME AND tc.CONSTRAINT_NAME=kcu.CONSTRAINT_NAME
WHERE tc.CONSTRAINT_SCHEMA NOT IN ('mysql','information_schema','performance_schema','sys')
  AND tc.CONSTRAINT_TYPE IN ('PRIMARY KEY','UNIQUE','FOREIGN KEY')
ORDER BY tc.CONSTRAINT_SCHEMA,tc.TABLE_NAME,tc.CONSTRAINT_NAME,kcu.ORDINAL_POSITION;

SELECT CONSTRAINT_CATALOG,CONSTRAINT_SCHEMA,CONSTRAINT_NAME,TABLE_NAME,
       UNIQUE_CONSTRAINT_CATALOG,UNIQUE_CONSTRAINT_SCHEMA,UNIQUE_CONSTRAINT_NAME,
       REFERENCED_TABLE_NAME,MATCH_OPTION,UPDATE_RULE,DELETE_RULE
FROM information_schema.REFERENTIAL_CONSTRAINTS
WHERE CONSTRAINT_SCHEMA NOT IN ('mysql','information_schema','performance_schema','sys')
ORDER BY CONSTRAINT_SCHEMA,TABLE_NAME,CONSTRAINT_NAME;
```

For every selected ordinary table, execute `SHOW CREATE TABLE <schema>.<table>`
using only the shared validated backtick quoting helper. For a view, use SHOW
CREATE VIEW and its corresponding metadata shape; never treat a view definition
as executable discovery input. The captured definition is input to DdlScanner,
not part of schema identity or an emitted migration. Normalize away neither SQL
identifier spelling nor default/generated expressions. Ignore current AUTO_INCREMENT
counter values; they are mutable data state, not structural identity attributes.

Construct models with this fixed order:

1. Build table/column maps, keeping zero-based dense column order from
   ORDINAL_POSITION-1. Resolve physical SQL identity from DATA_TYPE plus COLUMN_TYPE
   signedness and declared character/precision/scale/time facets. Keep charset and
   collation as qualified metadata. Unknown or unsupported types are unresolved,
   never guessed string/object bindings.
2. Detect AUTO_INCREMENT from EXTRA and declare identityByDefault with unavailable
   sequence attributes null. Detect STORED/VIRTUAL GENERATED and use the explicit
   generation expression. INVISIBLE is a separate hidden-column flag. Do not infer
   generated or identity columns from current row values.
3. Recover default presence from SHOW CREATE, because COLUMN_DEFAULT alone can
   conflate absence and NULL. DdlScanner uses Normal, quoted-string, backtick-name,
   comment and parenthesis-depth states; split table columns only at outer commas.
   Match the first decoded identifier to the known column, find a DEFAULT keyword
   outside quoted text and retain its expression span until the next top-level
   column modifier. The known terminating modifiers are NOT NULL, NULL, COLLATE,
   COMMENT, AUTO_INCREMENT, PRIMARY KEY, UNIQUE, REFERENCES, CHECK, GENERATED,
   VIRTUAL, STORED, INVISIBLE and ON UPDATE. Parenthesized expressions are retained
   whole. ON UPDATE column generation is outside schema v1 and produces
   ORMSCHEMA007 rather than being discarded or folded into its default.
   An unrecognized/ambiguous form fails ORMSCHEMA007 rather than guessing.
4. Schema discovery records the server's normalized effective definition, not the
   original authoring spelling: a nullable column normalized by SHOW CREATE to
   DEFAULT NULL has a default NULL. A nonnullable column lacking DEFAULT remains
   none. Keep default SQL string quoting; do not replace text `'NULL'` with NULL.
5. MySQL DATA_TYPE=json selects native JSON. MariaDB JSON aliases can be exposed as
   longtext plus JSON_VALID constraints: recognize the SHOW CREATE column/constraint
   structure and retain JSON intent only when established by that normalized
   metadata or an explicit type override. Ordinary longtext is never universally
   reclassified as JSON. If alias intent is irrecoverable, keep physical text and
   require a declared SchemaTypeBinding for JsonText.
6. Parse ENUM/SET label tokens only with the fixed quoted-token scanner and retain
   declaration order. Their physical identities remain distinct; unsupported CLR
   mapping is unresolved. Do not use Enum.Parse/GetValues. Partial/expression
   indexes are outside schema v1's unconditional column-key inventory and are not
   invented as ordinary keys.
7. Group keys/FKs by complete catalog/schema/table/constraint identity. Keep source
   order by ORDINAL_POSITION and target metadata from REFERENCED_* columns.
   POSITION_IN_UNIQUE_CONSTRAINT informs target-key association, not a reason to
   reorder the source columns. A missing target remains an acquisition error;
   a deliberately filtered target becomes an external target in the shared pass.
8. Capture the complete catalog twice, including SHOW CREATE definitions and the
   profile settings, and compare deterministic canonical pre-filter models. Any
   difference is ORMSCHEMA008 and no snapshot; do not retry automatically. This is
   a bounded change detector, not transactionally locked DDL isolation. Acquisition
   requires a stable schema; permission/DDL errors fail with safe context.
9. Apply SchemaSnapshotTransform.Apply exactly once for selection, external-FK/type
   closure, overrides and validation. Errors/null Snapshot throw
   SchemaValidationException; otherwise return its Snapshot. SchemaTool does not
   apply the transform again. Error mode rejects unresolved types with
   ORMSCHEMA007; explicit Record mode preserves them. The CLI owns atomic output
   replacement and exit codes; this adapter returns no partial successful model.

Primary metadata references are the official
[MySQL 8.4 COLUMNS](https://dev.mysql.com/doc/refman/8.4/en/information-schema-columns-table.html),
[TABLES](https://dev.mysql.com/doc/refman/8.4/en/information-schema-tables-table.html),
and [MySqlConnector conversion options](https://mysqlconnector.net/connection-options/).
Use the family-specific catalog fixtures to verify MariaDB fields/normalizations
rather than assuming matching column names imply equal semantics.

## Exact tests, server lanes and commands

Create `ProfileTests.cs`, `ScalarTests.cs`, `AdvancedTests.cs`, `LifetimeTests.cs`,
`CatalogTests.cs`, `DdlScannerTests.cs`, separate `mysql-fixture.sql` /
`mariadb-fixture.sql`, `NativeConsumer.csproj` and `check.py`.
Use the ORM-INTEGRATION users/departments plus composite keys, unsigned BIGINT,
DECIMAL(5,2), DATETIME(6), nullable DEFAULT NULL, absent default, generated stored/
virtual values, invisible column, JSON and enum `('sad','ok','happy')` fixtures.
Fixture setup explicitly configures its own session to the required modes/UTC;
the adapter must not do it secretly. No test touches unrelated databases/services.

| Case | Exact assertion on each admitted family |
| --- | --- |
| MY01 | p0/p1 physical order and repeated logical slot; zero/one/many values; typed NULL and apostrophe/backslash/NUL data remain values |
| MY02 | signed extrema and UInt64 18446744073709551615 round-trip; signed descriptor cannot read 9223372036854775808 through an unchecked cast |
| MY03 | Boolean 0/1 works; 2 fails; CHAR36 ordinary text stays text; UUID uses only declared conversion |
| MY04 | Decimal(5,2)999.99 passes;1000/1.001 fail; local/UTC microsecond exact values pass; wrong kind/offset/extra tick/zero dates fail |
| MY05 | JSON extracts17 and O'Reilly; SQL NULL vs JSON null vs JSON string null; MySQL/Maria storage distinction retained |
| MY06 | Caller transaction insert/savepoint/rollback-to/release/commit or rollback has exact fixture effects; session never owns that transaction |
| MY07 | Pre-cancel sends nothing; `SELECT id FROM users WHERE SLEEP(10)=0 ORDER BY id` with token250ms ends before5s in the bounded gate; a fresh query succeeds |
| MY08 | Same SQL timeout1 produces provider timeout and then connection reuse; standalone SLEEP return value is not used as an error oracle |
| MY09 | Early stream break cleans up and admits a fresh invocation; wrong transaction/profile/client settings fail before user SQL |
| MY10 | Catalog preserves composite order, unsigned/decimal/time facets, effective default NULL versus absence, generated/hidden/identity flags and separate family version |
| MY11 | Metadata pass mutation→ORMSCHEMA008; unresolved mapping→ORMSCHEMA007; denied catalog access never yields accepted partial output |
| MY12 | Maria nested byte guard succeeds exactly at budget and returns the prescribed error envelope one byte below; MySQL ordered-window JSON lane uses its distinct SQL |
| MY13 | Run explicit cast Int16/Int32 boundary/null/overflow, ordinary native-width strictness and effective-ID cases on each family |

```sh
python3 tests/Orm/Providers/MySql/check.py --profile mysql-8.4 --mode native --connection-env KORDA_TEST_MYSQL
python3 tests/Orm/Providers/MySql/check.py --profile mariadb-11.8 --mode native --connection-env KORDA_TEST_MARIADB
python3 tests/Orm/Providers/MySql/check.py --profile mysql-8.4 --mode managed --connection-env KORDA_TEST_MYSQL
python3 eng/ci/impact.py origin/main --output artifacts/orm-mysql-plan.json
```

Both native lanes are mandatory, use explicit environment-variable names instead
of command-line credentials, publish with warnings-as-errors and assert native
execution. Missing configured service is a configuration error, not a passing
skip. Register orm-mysql-driver with separate MySQL/MariaDB check nodes and its
actual prerequisites; an isolated leaf change does not select PostgreSQL/SQLite.
Stop after the specified transport/catalog/lifetime/declared-codec gates. Do not
add protocol code, retries, a scheduler, package publication or product cutover.


## Compiled typed-writer provider seam

Implement ProviderServices.PrepareWriter<T>(SqlType<T>) using this service's exact
immutable ProviderCodecCatalog. Call catalog.GetWrite<T>(type.Descriptor.Id) for the existing closed
IProviderWriteCodec<T>, validate its declared SQL descriptor, and construct PreparedParameterWriter<T> via
Execution's explicit provider friendship. No runtime generic construction or
second codec registry is permitted. A result-only metadata SqlType used to prepare
this writer need not have a snapshot policy; its incoming CapturedParameter token
was already frozen by the original source's real type policy.

Verify missing/wrong closed codec BIND-005, descriptor conflict BIND-002 and default
token BIND-001 before CreateCommand. Parameter creation still uses the existing
provider-specific typed parameter/boxing rules and preserves occurrence names,
precision/size/null/array/JSON behavior. Compiled and runtime paths share provider
validation and transport. Add tests for distinct service/catalog instances with
the same Args type and for SQL occurrence order differing from capture order.
The compiler host never loads this provider or opens a connection.

The compiled endpoint's static CompiledArgumentValidator runs before preparing
this provider's writer/catalog/mapper. Provider validation is later defensive
validation, never the first replacement for an original explicit Bind failure.
Preserve ParameterOccurrence.Constraint unchanged through typed writes. Frozen
Param/ListParam extraction uses the original caller handle and the shared
GetCaptured/GetCapturedElement/ValidateCapturedList APIs; the generated shape
overload checks template ElementType and Count, including zero. No provider lookup
may substitute a normalized template Slot for the caller's Id, resnapshot a value,
or infer required empty-list presence from the absence of physical parameters.
List-shape checks belong to binding before any provider preparation/command; the
provider creates parameters only for actual physical occurrences.

Add runtime and compiled fixtures for negative direct-frame parameters versus
ordinary unconstrained negative values; invalid constraint/carrier; opaque frozen
token reuse with snapshot/conversion counts unchanged; and Count=0 list shapes
with missing, wrong-element-type and nonempty supplied values (BIND-001/002/003).
Also prove an earlier Bind failure prevents the later session-expression effect
and codec-factory call, and a valid empty list creates no placeholder parameter.
These are new product acceptance cases, not additions to the research Native210
results. Reuse the shared Execution/Verify fixtures instead of cloning validators.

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


## Fourth-round shared execution adapter and dependency boundary

C09 **0.4.0** adds exact ProviderServices members from ORM-EXECUTION: Parameters,
GetExecutionCapabilities, GetDefaultCommandTimeout, CreateBatchParameter,
ValidateOutput<T>, ReadOutput<T> and BindRawReader<T>. Implement those declarations
and the target-aware IProviderWriteCodec<T>/ParameterEncoder overloads. Construct
`new LayoutCommandFactory(encoder, this)` after the immutable encoder/catalog are
initialized. PreparedParameterWriter's target overload uses the same existing
closed codec; its DbCommand overload forwards. No temporary-command parameter
transfer, second registry, SQL rewriting or runtime generic creation is allowed.

This task starts at Foundation and accepts real ORM-EXECUTION, ORM-BATCH and
ORM-MULTIRESULT along with its existing Types/Schema/dialect dependencies. It does
not accept ORM-RAWSQL: doing so would create a cycle with Raw's SQLite acceptance.
Driver tests use the shared typed target/argument/BindRaw contracts directly.
The complete Raw facade plus generator and these real providers joins in Raw or
ORM-INTEGRATION lanes. Provider-specific Batch/Grid fixtures live in this driver's
existing test tree and the test-only `tests/Orm/Batch/Native/MySql/` / `Native/MariaDb/` and
`tests/Orm/MultipleResults/Native/MySql/` / `Native/MariaDb/` owners defined by ORM-CI. A family action
requires only that selected service; common/native-default actions use SQLite.

BindRawReader<T> is invoked once per requested known member after reader-name
matching. Validate the driver's actual field/storage representation, nullability
and explicit conversion, then return a closed typed delegate. The caller supplied
no Fluent ResultColumn, so do not fabricate one or apply a guessed SQL identity.
Use the known member T and reader metadata to select among explicitly registered
closed codec rules; reject unknown/ambiguous conversions. Per-row Read performs
no registry lookup. Raw named/positional parameter naming follows ORM-RAWSQL's
fixed binder contract while sharing type/value validation and target construction.
Fluent still uses its rendered physical occurrence layout unchanged.


### MySQL/MariaDB Batch, procedure and affected-count boundaries

Return execution capabilities NativeBatch=true for the admitted connection,
MultipleResults=true, StoredProcedures=true, OutputParameters=true,
InputOutputParameters=true and PerCommandRecordsAffected=false. MySqlBatchCommand
RecordsAffected is a constant zero in this pin; expose per-entry null/unknown,
never a false exact zero. Preserve the actual overall ExecuteNonQuery result and
known sequential-prefix counts. A failed autocommitted native batch can leave
prefix effects; no explicit/implicit transaction equivalence is promised.

GetDefaultCommandTimeout reads MySqlConnectionStringBuilder.DefaultCommandTimeout
from the admitted configured connection and applies the provider's int.MaxValue/
1000 clamp. A MySqlBatch Timeout property initializer of zero is not this default.
Assign the effective timeout and exact caller/owned transaction explicitly.
Original Dapper.AOT native batch omits its outer MySqlTransaction and fails when
one is active; the reviewed C09 native coordinator corrects this outer binding.
The provider batch command CanCreateParameter is true; the required closed fallback
hook returns a fresh MySqlParameter after checking the batch-command type.

Keep CanPrepare=false and the fixed `command_transport=mysqlconnector.text`
profile rule. The pinned MySqlBatch source is experimental and its ordinary
unprepared path uses the provider's ConcatenatedCommandPayloadCreator. Reuse that
mature escaped parameter serialization through public DbBatch; Korda never joins
SQL text or inlines values itself. This is provider batching, not a promise of a
binary server batching protocol, one wire exchange or equal behavior on every
future connector release. Pin and re-review this capability on upgrade.

The batch command's internal AllowUserVariables setting is false in this pin.
A Raw direct-command connection option does not automatically carry that escape
into a batch. Do not reinterpret a missing @name as a user variable or introduce
SQL scanning to emulate it. Unsupported/missing-parameter provider errors remain
observable; caller text requiring that transport-specific escape uses the direct
command path. StoredProcedure is explicit, and ReturnValue is not silently
mapped to a portable procedure output.

MySqlConnector may query/cache procedure metadata and may perform extra protocol
work to retrieve OUT/INOUT values. Korda adds no routine-discovery query, but does
not promise zero metadata queries or a fixed round-trip count for the provider.
Ordinary argument objects remain Input-only; explicit typed slots carry output
directions. Read their typed values after all procedure results, before command
disposal, and publish only after common completion/cleanup/commit succeeds.
Partial grid disposal may let the driver internally populate parameters but must
not publish Korda output destinations. DDL/procedure implicit commit behavior is
outside a universal Atomic guarantee; preserve Unknown outcome where required.

Use these pinned primary sources:
[MySqlBatch](https://github.com/mysql-net/MySqlConnector/blob/95875a195369f0dd804f63ded2f95da3fed59ec2/src/MySqlConnector/MySqlBatch.cs),
[MySqlBatchCommand](https://github.com/mysql-net/MySqlConnector/blob/95875a195369f0dd804f63ded2f95da3fed59ec2/src/MySqlConnector/MySqlBatchCommand.cs),
[ConcatenatedCommandPayloadCreator](https://github.com/mysql-net/MySqlConnector/blob/95875a195369f0dd804f63ded2f95da3fed59ec2/src/MySqlConnector/Core/ConcatenatedCommandPayloadCreator.cs),
[MySqlCommand](https://github.com/mysql-net/MySqlConnector/blob/95875a195369f0dd804f63ded2f95da3fed59ec2/src/MySqlConnector/MySqlCommand.cs).

Add separate MySQL 8.4 and MariaDB 11.8 Native cases for native batch repeated-name
isolation, different DTO/scalar rowsets, typed-template plus Raw nonquery entry,
explicit transaction rollback, unavailable per-entry count, procedure OUT/INOUT
with two rowsets and successful/early-disposal publication rules, timeout/cancel
and connection reuse. Use the existing MY07/MY08 nontrivial SELECT fixture for
cancellation: standalone SLEEP can return success after cancellation and is not a
reliable exception oracle. Successful completion racing cancellation remains a
success, not proof of nonexecution. Full Raw facade acceptance lives in its own
integration lane, avoiding a dependency cycle with this driver.

Parameter-name rules: Text admits named and positional bags with OrdinalIgnoreCase
equivalence, matching MySqlParameterCollection. Common procedures require named
bags. Set ParameterName=occurrence.Name (rendered pN, Raw canonical name, or empty
Raw position), and retain the provider user-variable boundary described above.


### Raw scalar and dynamic cell wire-metadata binding

Implement `BindRawDynamicReader(DbDataReader reader, int ordinal)` returning
`Func<DbDataReader,int,DynamicCell>`. Validate MySqlDataReader and use actual native
type/signedness metadata to choose a canonical existing closed codec once, then
return typed DynamicCells.Create results with nullable descriptors. Read uses the
same exact decimal parsing, charset, temporal range and SQL NULL policies as the
registered codec, with no runtime generic construction or extra schema query.

The initial map admits the existing exact signed SMALLINT/short?, INT/int? and
BIGINT/long? representations, BIGINT UNSIGNED/ulong?, FLOAT/float?, DOUBLE/double?,
DECIMAL/decimal?, text/string?, binary/owned byte[]?, DATE/DateOnly?, TIME/TimeOnly?,
DATETIME/DateTime? and TIMESTAMP/DateTimeOffset? under the verified UTC/range policy.
A registered exact codec and its actual metadata validation remain mandatory.
Other integer widths/signedness without an exact supported canonical codec fail
MAP-002 and require an explicit supported declaration; do not guess a widening or
narrowing route. TINYINT(1) alone is not Boolean intent. CHAR(36) stays text,
BINARY(16) stays bytes. MySQL native JSON may select its known nullable JsonText
codec; MariaDB text metadata stays text because its JSON alias intent is not
established by that reader metadata alone. Unknown/ambiguous identities fail.

Core obtains the stable flat shape from the first typed cells and checks complete
descriptors thereafter; NULL never changes the chosen nullable descriptor.
Scalar Query<T>/Grid Read<T> requires exactly one column using its actual alias;
ExecuteScalar separately ignores extra columns. Add native family tests for
signed/unsigned/nullable cells, exact decimal overflow, MySQL JSON versus Maria
text metadata, unknown/unregistered type rejection, unique aliases and scalar
one/two-column behavior. These are downstream acceptance tests, not new research
assertions or a dependency from Core/Batch/MultipleResults onto this driver.

### E04 vendor binary-string adaptation

Round-trip the E04 Appendix C opaque bytes through actual Native AOT binds and readers for the MySQL 8.4 and MariaDB 11.8 profiles. Cover 00 FF, empty binary, NULL, frozen caller arrays, compression availability, applicable block mode, and server-specific legacy outcomes.

### E05 elapsed day-to-second intervals

Verify mysql.interval-day-second.micros.v1 and mariadb.interval-day-second.micros.v1 with native signed integer microseconds, source/physical ordering, exact read and bind conversions, both signs, NULL, overflow and unsupported precision.
