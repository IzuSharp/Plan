# ORM-RENDER — implement the fixed pure renderer and atomic template protocol

Status: `planned_candidate`; product implementation is not authorized.

## Inputs, scope and dependency gate

Use contracts v0.4.0 and implementation-spec sections 3–6 at the immutable Design
commit in implementation-graph.json. Read jOOQ 3.21.10 commit
`3c58109e7ab69772de75e640852935ee7e284177`: DefaultRenderContext.visit0/scopeEnd0,
DefaultVisitContext, AbstractContext, Val.accept, ParamCollector.bindInternal,
SelectQueryImpl and SortFieldImpl. Port traversal, scope and occurrence semantics;
do not reuse a name dictionary as a substitute for ordered binding.

Start after Foundation. Accept the common pipeline against actual Types, Query,
Expressions, DML, Relational and Language Expansion implementations plus shared nodes and deterministic
IDialectRules fakes. Actual four-dialect SQL acceptance
belongs to each dialect and Integration; a fake rules object cannot accept those
leaves. Foundation creates all project interfaces so these workers can compile in
parallel. Own the common Rendering files listed below and
`tests/Orm/Rendering/`; `src/Orm/Rendering/Expansion/` is owned by
ORM-LANGUAGE-EXPANSION. The common rules and writer interfaces are Contracts-owned.
Do not edit provider or dialect folders.

| File | Exact responsibility |
| --- | --- |
| SqlRenderer.cs | Query<T>, ReturningMutation<T> and Mutation Render/RenderAndBind overloads from the specification |
| SqlTemplates.cs | Declare and FromCompiled/FromCompiledCommand static template infrastructure; compiled startup performs no AST reconstruction |
| RenderContext.cs | One StringBuilder, final occurrence/result builders, immutable profile, scope stack and precedence state per invocation |
| CoreSqlWriter.cs | Exhaustive shared NodeKind switch; dialect callback for specialized grammar; no ToString fallback |
| ScopeFrame.cs | RelationId/CTE bindings, parent capture policy, emitted names and projection alias context |
| SemanticValidation.cs | Ordered model/scope/grouping/type passes; aggregate contextual errors before emission |
| Capability.cs | Native/Lowered/Unsupported result with rule ID and checked preconditions |
| TemplateFingerprint.cs | Canonical binary encoding and SHA-256 algorithm below |
| TemplateBindingExtensions.cs | Frozen values, exact list cardinality and descriptor validation; creates a fresh invocation state |
| Tests | GoldenSqlTests, OccurrenceTests, ScopeTests, FingerprintTests, InvocationValueTests, ConcurrentRenderTests, NativeConsumer |

## Exact internal seams and call order

Contracts declares internal `IDialectRules.DescribeCapabilities(SqlProfile):DialectCapabilitySet`,
`Lower(SqlNode,SqlProfile):SqlNode` and `Write(SqlNode,ISqlWriter,int):void`.
Use the exact capability records/enums, closed operation/availability lookup and
catalogue/profile/transport invariants in precompile-coverage section3.3. ISqlWriter exposes `SqlProfile Profile {get;}`,
`void Write(string)`, `void Visit(SqlNode,int parentPrecedence=0)`,
`void VisitCore(SqlNode,int parentPrecedence=0)`, `string Quote(SqlName)` and
`string NextParameter(SlotId,int elementIndex,SqlTypeDescriptor)` and the overload
with final `ParameterValueConstraint` (the old overload forwards None). Each Profile.Create attaches its immutable static rules to SqlProfile.Rules.
Rendering references only Contracts/Types/Language and calls that interface;
concrete dialects never reference Rendering. A metadata-only profile without Rules
is valid for SqlTemplates.Declare but Fluent Render fails KORM-DIALECT-001. Each
rules instance validates its family and fixed rules_version=0.3.0 setting.

1. Reject null/default collections, unknown tags, descriptor inconsistencies and
   malformed identifiers. Snapshot-owned collections are already frozen; do not
   copy them on every visited expression.
2. Validate lexical relation/CTE scopes, projection degree/aliases, grouping and
   function context. Alias equality in the common pass is Ordinal; each profile
   additionally rejects collisions under its actual quoted-identifier rules.
3. Obtain DescribeCapabilities once and verify its complete profile, catalogue
   hash and rules version. Call ExpansionLowering.BeforeDialect in the exact
   ordered recipe from precompile-coverage section3.3: named-window inheritance,
   QUALIFY before DISTINCT ON, then declared join/quantifier/aggregate/scalar rules.
   Invoke the profile's checked Lower, which calls pure NestedLowering(root,profile)
   before its own dialect transform. Call ExpansionLowering.AfterDialect only for
   its admitted new-node closure. It cannot emit a node requiring an earlier
   Nested/dialect stage. An unknown rule, failed guard or violated phase invariant
   fails; there is no repeated rewrite-until-success loop. None of these passes
   receives request values, a connection or a RenderContext.
4. Revalidate the lowered graph. Keep an immutable rule-ID list as template
   metadata for diagnostics; a missing or failed precondition produces no template.
5. Create RenderContext and traverse once for SQL, parameter occurrences and final
   physical result columns. Parameter order is the SQL text's final order, including
   repeated expressions introduced by a supported lowering. Preserve the final
   projection's declared read ConversionId through Alias, CTE/derived outputs and
   nested scalar-leaf metadata. ResultColumn and NestedJsonMember carry it; type
   descriptors alone do not replace it. Arithmetic promotion replaces its own
   output type/conversion as fixed by Expressions, without applying a child's
   cast conversion to the outer result.
6. Check profile limits, compute the canonical fingerprint, freeze SQL/layout/result
   arrays, copy profile metadata with Rules cleared and publish the template atomically. Any failure discards local builders.
7. RenderAndBind merges already frozen query captures and explicit ParameterValues,
   derives ListParam arities, calls Render and Bind. It never invokes a snapshot
   callback again; capture already copied mutable values exactly once. Bind on a reusable
   template does not visit the AST, regenerate SQL or enumerate a caller list again.

Visit delegates to rules.Write. A dialect override writes a special node or calls
VisitCore; VisitCore does not call that same override again. Its recursive children
use Visit. This avoids infinite callback recursion while preserving nested dialect
behavior. Common acceptance tests inject fixed rules through an internal test seam;
that seam is not a public plugin/reflection loader.

## Emission rules fixed before implementation

Precedence levels increase with binding strength: OR=10, AND=20, NOT=30,
comparisons/IS/IN/BETWEEN=40, concatenate=50, add/subtract=60, multiply/divide=70,
unary=80, atom/function=100. Parenthesize lower precedence; at equal precedence
parenthesize the right child of subtraction/division and mixed set operators.
Always preserve explicit child set grouping/local ORDER/LIMIT. Do not rely on
operator text to reconstruct precedence after emission.

Quote identifier segments separately, doubling the profile's quote character.
One segment `a.b` remains one identifier; it does not become two segments. Explicit
Literal (including explicit LimitLiteral) uses the profile's invariant literal encoder. Ordinary captured values
never reach that encoder. NULL equality is not rewritten; empty IN/NOT IN become
FALSE/TRUE. LIMIT and OFFSET accept Int32 public values, capture typed Int32 slots,
and emit in each profile's prescribed clause order. Hidden sentinel literals for
unsupported offset-only syntax are structural and included in the fingerprint.

NextParameter uses ordinal=occurrences.Count. PostgreSQL placeholder is `$` plus
ordinal+1 and Name is empty; other profiles use `@p` plus ordinal and Name `p` plus
ordinal. Append a new ParameterOccurrence every time, even for the same SlotId.
ElementIndex is -1 for scalar and the zero-based element for an expanded list.
Validate final physical count, not distinct logical slots, against max_parameters.
The same slot's descriptor must agree everywhere; equal user labels do not merge
slots. An unused value in a known superset is ignored; a missing used slot fails.

Fingerprint bytes use domain `korda-sql-shape-v2` (and `declared-sql-v2` for
explicit SQL), little-endian fixed integers, UTF-8 strings prefixed by a UInt32
byte count, and explicit null markers. Encode NodeKind and
ordered children, SQL type IDs/portable canonical ClrIdentity/nullability/
facets/conversion IDs, literal value bytes, profile family/version/settings sorted
Ordinal, complete ListParameters (including zero arity), each occurrence Constraint,
result/nested shape and capability rule IDs. Renumber
relation/slot identities in first structural visit order; never hash process-local
IDs. Encode floating literals by IEEE bits, decimals by decimal.GetBits and strings
by UTF-8; preserve negative zero. Hash with SHA256 and lowercase hexadecimal.
Bound request values are excluded. A matching fingerprint does not permit binding
slots from another query instance: template.Parameters retain their real SlotIds.
There is no global cache, command preparation or pool in this task.

## Required cases and exact outcomes

| ID | Input | Expected |
| --- | --- | --- |
| RENDER-01 | PG select u.Id alias Id, predicate u.Id=slot1, ordered Id | `SELECT "u"."id" AS "Id" FROM "users" AS "u" WHERE "u"."id" = $1 ORDER BY "u"."id" ASC`; one ordinal0 occurrence |
| RENDER-02 | Same logical slot in two comparisons | Two placeholders/occurrences, both same SlotId; no dictionary deduplication |
| RENDER-03 | Two slots both labelled id bound to 1/2 | Separate physical parameters, values 1/2 |
| RENDER-04 | IS NULL versus = nullable slot | No occurrence versus one typed nullable occurrence |
| RENDER-05 | IN arity0/1/3 | FALSE / one / three occurrences; bind arity2 into arity3 fails KORM-BIND-003 |
| RENDER-06 | Lowering duplicates one parameter expression | Both final occurrences emitted in textual order |
| RENDER-07 | a-(b-c) | Required right parentheses preserved |
| RENDER-08 | Nonlateral sibling reference | KORM-SCOPE-001, no partial template |
| RENDER-09 | Segment a.b and embedded quote | Quoted as one segment with doubled quote |
| RENDER-10 | Render same shape with different values; Literal1 vs Literal2 | Same fingerprint for values; different fingerprint for literals |
| RENDER-11 | Change profile/facets/list arity/result order | Different fingerprints |
| RENDER-12 | Bind command twice from one template | Two independent unused invocation states; template remains value-free |
| RENDER-13 | Parallel render calls on one query | Byte-identical SQL/layout/fingerprint, no shared mutable builder |
| RENDER-14 | Final count exceeds profile limit by one | Explicit KORM-DIALECT diagnostic before template publication |
| RENDER-15 | Unknown node or unsupported lowerer | Deterministic diagnostic, no raw ToString SQL |

Run `python3 tests/Orm/Rendering/verify.py`; publish and execute the pure native
consumer, with no execution/provider/generator dependency. Register orm-render and
its actual project references in the existing module registry. Allocation probes
separate new rendering from explicit template reuse; they do not assert zero GC.
Stop after the common renderer gate; four database behavior lanes remain separate.


## Compile-time rendering and generated template construction

Add FromCompiled<T> and FromCompiledCommand with the exact public signatures and
one-time metadata validation in compile-time-design section5.3. They retain the
compiler-produced semantic TemplateId without reconstructing an AST. They do not
parse or authenticate handwritten SQL declarations; the compiler/parity gate
proves generated SQL/layout/result correspondence.

Use the same renderer and dialect DLLs in the host and runtime. Metadata-only
SqlTypeDescriptor.ClrIdentity must suffice; touching ClrType from a common rule is
a failing test. Canonical shape format is korda-sql-shape-v2. Alpha-rename relation
and slot identities in deterministic AST preorder, preserve shared-reference and
scope relationships, serialize the exact portable type identity and exclude
request values/runtime Type/snapshot callbacks. Neither global ID counters nor
source paths may change equivalent template identities.

ORM-LANGUAGE-EXPANSION owns Rendering/Expansion implementations against the shared
writer/node seams. This renderer's final acceptance additionally requires that
task: dispatch all required extended node kinds and call its pure lowering passes.
Do not treat an unknown required kind as raw SQL or silently ignore its children.
The four dialect owners implement their profile branches in their existing paths.

Add RENDER-20 runtime/compiler identical SQL/layout/result/fingerprint for each
required family; RENDER-21 source capture order differing from SQL occurrence order;
RENDER-22 metadata-only descriptor rendering; RENDER-23 corrupted generated layout
rejected before static plan publication; RENDER-24 alpha-renaming with repeated
slots and correlated relation identity; and RENDER-25 no AST traversal on generated
runtime plan construction. The full family matrix is an acceptance dependency,
not an optional benchmark campaign.

RENDER-26 exercises the one generated capability snapshot, exact profile/hash
matching and deterministic phase order. RENDER-27 injects an unknown rule and an
AfterDialect rule that reintroduces a Nested node; both fail before any template is
published. RENDER-28 checks MySQL/Maria command_transport=mysqlconnector.text is
preserved in frozen profile metadata and the shape-v2 hash; missing/altered values
fail KORM-DIALECT-001. Common tests use complete contract fakes until concrete
profile integration, never a second renderer-specific support registry.

## Exact expanded-list and occurrence-guard metadata

Use C03's public ParameterValueConstraint and ListParameterShape declarations.
ParameterOccurrence retains its five positional constructor arguments and adds
Constraint as an init property. Both RenderedTemplate<T> and
RenderedMutationTemplate carry initialized immutable ListParameters. The original
Declare overloads delegate an empty array; their new list-aware overloads and
FromCompiled signatures are exact in implementation-spec section6 and
compile-time-design section5.3. A list occurrence without its declared shape is
invalid metadata. No SQL scan infers a missing shape.

Collect distinct ListParam slots from the final logical graph in semantic preorder
before lowering. Preserve their element descriptors and RenderShape counts even
when Count=0 or lowering removes all occurrences. Validate missing/type/count in
ListParameters order before visiting physical occurrences; an empty declared list
requires a frozen empty value list. This pass reads the existing immutable cell
metadata and never enumerates or snapshots elements again. A superseded clause
is absent from the final logical graph and adds no unused shape requirement.

When the entire frame-offset node is a direct scalar parameter, the window writer
calls NextParameter with NonNegativeInt64. A normal occurrence of that same slot
has None, as do parameter children of an SQL arithmetic offset. Validate the enum,
scalar/-1 element form, nonnullable long/integral type and shared descriptor.
Unknown/incompatible metadata is BIND-002; negative direct values are BIND-005
through Contracts.ParameterConstraintValidator. Do not put that range on a global
SQL type facet. ParameterCapture.Validate is the public opaque-token entry for a
generated original Bind group; it needs no provider.

Append previously unseen logical list slots to the canonical identity map after
the existing node traversal, in ListParameters order. Encode normalized slot,
portable element type and count; encode each Constraint as its stable Int32 value.
Generated and runtime paths use the same mapping. A normalized template-local ID
must never be used to look up an original Param handle in caller ParameterValues.

| Case | Required result |
| --- | --- |
| RENDER-29 zero-list template | Count=0 yields no SQL parameters but retains a shape; missing list fails001, [] succeeds, one item fails003 |
| RENDER-30 direct frame parameter | -1 fails005, 0 succeeds; same logical slot in a predicate has None while frame occurrence has NonNegativeInt64 |
| RENDER-31 arithmetic offset | n=-2 in n+5 receives no per-child nonnegative guard; the database validates the resulting SQL offset |
| RENDER-32 variant removes frame | The same negative scalar is legal when its selected final graph has no frame use; no global constraint leaks |
| RENDER-33 metadata roundtrip | Render/Declare/FromCompiled preserve list shapes/constraints; invalid enum/type fails002; changing either changes the v2 fingerprint |

### E05 offset-time integration

Assert the canonical tag-15 little-endian structural literal and fingerprint goldens in Design precompile-coverage §2.1 for midnight UTC, signed second offsets and SQL NULL. A different offset or precision must change the structural fingerprint. Two bound values with the same slot structure and descriptor must share a fingerprint.

### Routine metadata and typed statement integration

Implement SqlStatement Render/RenderAndBind and the FromCompiledCommand overload in Design precompile-coverage §4.1. Verify immutable session-admission metadata and the statement-specific v2 fingerprint payload through render, bind and emitted restoration. Preserve existing non-statement fingerprints. Render/export all supported transaction controls; test caller-transaction, savepoint and driver-only classifications independently of dialect syntax support.

### E05 elapsed day-to-second intervals

Preserve logical duration, exact physical conversion ID and SQL parameter occurrence order. Verify both subtraction directions, microsecond precision, structural literal fingerprints and parameter-shape stability.

### E05 offset-date-time source disposition

Gate the UTC-only offset date-time path on verified profile settings and existing exact UTC transport. Check PostgreSQL transaction-clock semantics and pre-dispatch rejection when the original offset is requested in a storage path that discards it.

### X01 declared result queries

Implement exact-profile whole-query emission and parent-owned parentheses. Verify repeated physical hole order, statement-role failures before output and stored DDL parameter rejection. Create and query the two-row declared view on each of the four baseline engines.

### X01 declared commands, storage and parts

Render a declared nonreturning command in physical hole order and its exact profile. Exercise one restricted UPDATE, reject an outer unguarded UPDATE with only a subquery WHERE, and require explicit all-rows intent to execute the unguarded form. Reject RETURNING, session commands and statement separators before emission. Verify CREATE TABLE storage in all four pinned engines, including the PostgreSQL structural fillfactor, SQLite WITHOUT ROWID and MySQL/MariaDB InnoDB. Verify persisted-parameter and wrong-profile diagnostics.

### A02 integer value carriers

For the five A02 integer carriers apply the literal grammar, signedness, canonical encodings and profile range checks from the Design section A02 integer value carriers. Keep value slots symbolic. Preflight oversized structural literals before a command can execute.

### Q03 PostgreSQL tuple identifiers

Implement typed PostgreSQL tuple-id structural literal spelling and bind/result descriptors against Design §2.1. Use component values with invariant formatting and a fixed pg_catalog.tid cast for structural literals. Preserve ordinary value occurrences, alias hygiene and SQL NULL. Keep physical binary decoding in the driver.
