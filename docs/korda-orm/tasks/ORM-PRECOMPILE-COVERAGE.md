# ORM-PRECOMPILE-COVERAGE — make the full SQL language catalogue executable and auditable

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and inputs

Use the immutable Design commit recorded in `../implementation-graph.json`,
contracts 0.4 / ORM-C07–ORM-C08, and Design's `precompile-coverage.md`,
`compile-time-design.md` and `compile-time-sources.md`. Preserve ORM-C01–ORM-C06.
The final scope is the reviewed jOOQ SQL surface, not the small research prototype.

Implement the versioned operation/signature catalogue, MethodBinding publication,
source and renderer reconciliation, profile completeness checker and reusable
family acceptance corpus. An implemented runtime SQL operation must not silently
lack a compiler binding. This task does not implement a second SQL renderer, a C#
rewriter, Dapper factories or an interpreter for arbitrary business methods.

Start after `ORM-FOUNDATION`. Acceptance requires `ORM-LANGUAGE-EXPANSION`,
`ORM-POSTGRES-DIALECT`, `ORM-SQLITE-DIALECT`, `ORM-MYSQL-DIALECT`,
`ORM-MARIADB-DIALECT`, `ORM-ADVANCED-TYPES` and `ORM-NESTED`. Start against the fixed
schema/node declarations and synthetic catalogue fixtures without waiting for
those implementations. Do not add a reverse dependency on ORM-PRECOMPILE-FRONTEND:
Frontend consumes the accepted catalogue. Final real-compiler/Native AOT execution
of the corpus belongs to ORM-INTEGRATION and ORM-ACCEPTANCE.

## Source denominator and non-negotiable classifications

The upstream source is jOOQ 3.21.10 at
`3c58109e7ab69772de75e640852935ee7e284177`. The Design appendices are the maintained
reviewed name index. The actual product ledger is per full signature.

| Inventory | Required exact reconciliation |
| --- | --- |
| Core DSL public static declarations | 2,165 declarations; 552 distinct names; all Appendix A names assigned exactly once in its name index |
| Public nested QOM | 433 interfaces; all Appendix B interfaces classified, including four metadata containers and model-only traits |
| Nine dialect DSL subclasses | 122 declared overloads, 41 owner/name pairs, 20 names not in core DSL; Appendix C exhaustive |
| Public Step/model operations | Enumerate all actual declarations, including Steps not deriving from QueryPart; map full signatures, aliases and non-language members |
| Actual SQL renderer closure | Follow implementation and inherited `accept`/helper calls; classify the 367 same-named visible QOM implementation files, the 66 alternate/trait/model-only cases, QOM.Convert source gap and grammar outside nested QOM |
| Independent renderer-file check | 505 files containing `accept(Context<...>)`: 332 share a QOM name and all additional 173 have Appendix D classifications; nested markers/helpers are not counted as independent SQL functions |
| Source availability | Reconcile Appendix E's 74 public-directory and 124 implementation-directory no-type filenames; preserve documented commercial features, absent-in-pin grammar and service APIs separately |

The source snapshot has 871 direct `org.jooq` Java files, with 777 visible public
class/interface/enum declarations and seven annotation declarations. Thirteen
additional files have internal types; seventy-four have no type declaration,
including package-info. These counts are cross-checks, not support percentages.
The QueryPart inheritance closure contains 354 public types, but it is not the
whole Step construction surface. A release upgrade changes the pinned denominator
only through an explicit reviewed update.

The catalogue's profile states are `native`, `emulated(ruleId)`,
`unsupported(reasonId)` and `unimplemented`. Unknown profiles fail explicitly.
`unimplemented` is unfinished work, never a synonym for unsupported SQL. Source
unavailability, unsupported database grammar, missing typed codec, dynamic C#
shape and missing compiler binding are independent reasons with independent tests.

## Owned files and interfaces

| Owned path | Fixed output |
| --- | --- |
| `src/Orm/Compiler/Catalog/MethodBindingCatalog.cs` | Immutable binding catalogue keyed by stable method identity; exposes binding descriptions to Frontend |
| `Compiler/Catalog/CatalogLoader.cs` | Deterministic versioned metadata loading and contract/hash checks; no application assembly execution |
| `Compiler/Catalog/CatalogValidator.cs` | Signature uniqueness, valid operand roles, constructor/result/evaluation/availability references and semantic completeness |
| `Compiler/Catalog/SignatureIdentity.cs` | Persisted documentation-ID/full metadata identity encoding shared with generated declarations |
| `Compiler/Catalog/CoverageManifest.cs` | Formal disposition/profile/case schema and deterministic manifest output |
| `eng/orm/catalog/` | Maintained catalogue validation and change-report command; local upstream audit adapter and catalogue schema |
| `tests/Orm/Precompile/Coverage/` | Completeness/symbol/profile/extension tests and `verify.py` |
| `tests/Orm/Precompile/Corpus/` | Source-located family cases, expected normalized semantics/layout/shape/diagnostic and integration selection metadata |

ORM-LANGUAGE-EXPANSION owns the reviewed semantic operation data in
`Language/Catalog/**` and shared family adapters. Existing SQL family owners own
their implementations and local fixtures. Dialect owners own actual profile rules.
Foundation owns ORM-C07 model declarations and project/package references.
Frontend owns KnownMethodMatcher and analysis; this task supplies its data and
schema checks, not a competing syntax visitor.

Use Design section 2.2's exact canonical files. Source catalog.json explicitly
hashes 62 operations/<familyId>.json files and four profiles/*.json files. Package
catalog.json additionally hashes method-bindings.json and coverage-manifest.json
under tools/net11.0/any/catalog, retaining the reproducible SourceCatalogHash.
Implement the declared UTF-8/key/order/newline/hash rules once in CatalogLoader
and the maintenance writer. A byte/hash/version/unknown-property mismatch fails
closed. The package contains reviewed metadata, never the upstream checkout.

At compiler-host initialization, CatalogLoader consumes the exact package-owned
catalogue, versioned profile metadata and portable generated schema/type metadata.
It produces one immutable catalogue snapshot. The snapshot contains stable IDs
and data only. Frontend resolves symbols in its current Roslyn Compilation and
performs `SymbolEqualityComparer.Default` matching. Never persist IMethodSymbol,
SemanticModel, RuntimeTypeHandle or runtime captured data in a manifest.

## Exact ledger schema

Use one row per full public signature, with these required objects:

```text
upstream: commit, file, declaringType, signature, implementationSymbol,
          sourceAvailability, editionEvidence
familyId, operationId, disposition, owner
csharpMethods[]: assemblyIdentity, documentationId, declaringMetadataType,
                 methodName, genericArity, parameterTypes, refKinds, returnType
binding: receiverRole, parameterRoles[], semanticRecipeId, resultRuleId,
         evaluationRecipeId, availabilityId
semantics: nodeKind, orderedPayloadRoles, typeRuleId, nullRuleId,
           conversionRuleId, scopeRuleId, volatility, mayRaise
profiles[]: exactProfileId, availabilityId, state, validatorIds[],
            loweringRuleId?, phase, reasonId?, codecIds[], transport
cases[]: caseId, overloadVariant, profileId, expectedOutcome, assertionOwner
```

`parameterRoles[]` follow declaration ordinals and include the cardinality and
static-domain fields in Design section 3. The C# evaluation schedule follows
source order separately. Every catalogue reference resolves to a declared
strongly typed factory/guard/type rule; no name is resolved by runtime reflection.

Dispositions are exactly `required-planned`, `accepted`, `alias`, `non-language`,
`source-unavailable`, `absent-in-pin`. An alias records its target operation ID and
keeps its own method signatures/tests. A source-unavailable row records the exact
missing implementation and any independently implemented replacement. `accepted`
requires all admission and applicable profile/codec/case fields; an unavailable
source may be replaced only by an identified specification-based implementation,
never by fabricated source inheritance.

## Ordered implementation

### 1. Establish the source and API inventory

1. Read all five Design appendices and section 8's exceptional renderer mapping.
   Build the typed ledger schema before adding individual rows.
2. Create explicit entries for every core DSL overload and dialect owner/overload.
   Preserve deprecated aliases, generic arity, value/Field/Param distinctions and
   optional/default/collection semantics. Do not infer a semantic ID merely by
   capitalizing a Java method name.
3. Traverse actual public Step/model declarations. Follow return-state
   transitions, including DDL, windows, locking, seek, aggregate modifiers,
   JSON/XML table columns and numbered tuple/value-row families. Exclude Java
   execution/inspection methods only with a `non-language` disposition.
4. Follow each operation to the actual rendering/type implementation. Use
   SelectQueryImpl, AlterTableImpl, JSONTable/XMLTable, aggregate/window bases and
   the listed helper closure where QOM does not supply the grammar. Record
   immutable child/modifier slots in order.
5. Verify all source references against the fixed checkout, but do not distribute
   that checkout or require Java as an application build dependency. Normal .NET
   builds consume maintained reviewed catalogue data. Upstream reconciliation is
   a deliberate local maintenance operation.

### 2. Publish precise compiler bindings

1. Consume the semantic catalogue produced by Language Expansion. Validate each
   public overload's method identity, parameter role and shared constructor recipe.
2. Resolve `(ReducedFrom ?? method).OriginalDefinition` against the exact target
   compilation; retain constructed generic arguments. A lookalike method or
   namespace is a negative test, not a best-effort match.
3. Distinguish overloads of `field`, `condition`, `table`, `array`, `rank`, and
   vendor `values`/`decode`. Name-index ownership does not erase signature-specific
   semantics. Map source arguments by parameter ordinal while retaining source
   evaluation order in the frontend contract.
4. Include runtime capture/guard recipes in the binding. `RuntimeValue` becomes a
   typed placeholder; identifiers, flags, fixed shape and SQL type metadata use
   their declared structural roles. Never mark runtime Inline data fixed SQL.
5. Verify all node/constructor/result/type/conversion IDs and every closed codec
   reference. DDL yields a non-row command plan; user-defined function metadata is
   a named typed SQL operation, not an arbitrary CLR helper.
6. Emit the deterministic package manifest. Any hash/version/schema mismatch fails
   host startup before generating executable plans. Package dependency resolution
   supplies approved built-in manifests; runtime plug-in scanning is not added.
7. Generate the four DescribeCapabilities snapshots from the same profile rows.
   Require(operationId,availabilityId) uses a generated closed ordinal switch;
   compare complete profile metadata, source CatalogHash and RulesVersion. Enforce
   state/phase/rule/reason/codec/transport invariants from Design section 3.3.
   Publish the BeforeDialect/AfterDialect rule dependency manifests and reject
   cyclic ranks or an after-phase output requiring Nested/dialect re-entry.

8. For M05 fixed-degree RETURNING, verify one exact binding per degree 1–22.
   Reconcile its three receiver entries with all three source operations and
   the corresponding four-profile cells under Design section 4.1. In MariaDB,
   insert/delete are native and update is unsupported. Reject a missing,
   extra, duplicate or misassigned receiver entry and mixed direct/receiver
   metadata with ORMPC026, including corruption in an unused entry.

### 3. Implement completeness and upgrade checks

The checker fails on any of these exact conditions:

- A current public language method has no catalogue row, or a binding resolves to
  zero/multiple methods or a different overload.
- An `accepted` operation has no semantic constructor, result/evaluation rule,
  actual renderer or complete four-profile outcomes.
- A referenced node kind, lowering rule, codec, fixture or source symbol is absent.
- A row is classified unsupported without a concrete profile/version reason, or
  unimplemented work is hidden under a source-unavailable label.
- A renderer returns empty/default SQL, invokes a Java execution service, or
  permits arbitrary SQL text outside the explicit declared-SQL boundary.
- A new ordinary function requires an undocumented special case in Frontend,
  Rewrite, Build or Execution.
- Any mandatory name set differs from Design without an explicit pinned upgrade.
- The final acceptance ledger retains `required-planned`/`unimplemented` for an
  available mandatory operation, renderer or profile row. An intentionally
  unavailable source or unsupported capability instead has its precise evidence
  and negative case; a generic deferred status cannot close the task.

An upgrade report compares full signatures and source implementation/rule changes,
not only names. It lists additions/removals, alias movement, changed SQL types,
NULL behavior, profile branches and license/NOTICE changes. Updating a count does
not accept the new semantics.

### 4. Build the reusable acceptance corpus

Use the exact Author/Book fixture and family cases in Design sections 5–7. Each
case has a source form, expected semantic node/argument roles, profile outcome,
SQL/layout/shape assertions and real database result where applicable. Expected
results are independent reviewed facts; two paths invoking the same renderer are
not sufficient SQL correctness evidence.

At this task's gate, run catalogue-backed operation construction, runtime versus
metadata frontend semantic equivalence, exact public method binding and actual
dialect renderer tests. A small binding test harness may directly invoke the
catalogue recipes; it is not the production frontend and does not count as native
query replacement evidence. The same cases are then consumed unchanged by the
real compiler/native integration lane.

The corpus must include every accepted family, every semantic operation's legal
and NULL cases, every public overload's signature binding and each profile's
native/emulated/unsupported outcome. Cross-family cases include recursive CTE,
window + QUALIFY + set tail, INSERT SELECT, MERGE source, JSON_TABLE join, array
lambda, MULTISET/conversion lineage and DDL query sources. Preserve distinct
operation and case IDs so the dispatcher cannot pass coverage by repeatedly
testing one simple SELECT.

## Required positive and negative tests

| Case | Exact expected outcome |
| --- | --- |
| PCOV-01 Core/dialect/QOM inventories | 2,165/552, 122/41 and 433 match the fixed source; no unmatched source or catalogue entries |
| PCOV-02 Missing new scalar overload | Catalogue error in both strict and compatible compiler modes; no silent dynamic fallback |
| PCOV-03 Same-spelling foreign method and ambiguous extension | Foreign method is never bound as SQL; an actual ambiguous C# call remains a C# diagnostic |
| PCOV-04 Generic/reduced/static/named-argument spellings | Same selected operation where semantically equivalent; declared-ordinal map and source evaluation order remain separate |
| PCOV-05 New ordinary function | Catalogue/factory/renderer/type/profile/cases suffice; unrelated Frontend/Rewrite/Build/Execution source stays unchanged |
| PCOV-06 New SQL grammar | Exactly one new typed node/descriptor/renderer adapter plus bindings/cases; no second SQL engine |
| PCOV-07 Commercial placeholder / absent MATCH_RECOGNIZE | Source-unavailable / absent-in-pin remain distinct; no fabricated public implementation or successful typed translation |
| PCOV-08 Unsupported profile versus unsupported C# | Array identity on SQLite produces profile/codec reason; runtime unknown table name produces structural-analysis reason |
| PCOV-09 Runtime Inline value and unknown IN cardinality | No fixed-SQL acceptance unless an explicit finite/native transport rule applies |
| PCOV-10 QUALIFY/DISTINCT ON/FILTER/SEMI/ANTI | Four-profile outcomes and expected Book/Author results from Design; unsupported unsafe lowering is reported precisely |
| PCOV-11 ANY/ALL nullable result | All seven truth-table rows pass projected, filtered, negated and CASE contexts; no naïve EXISTS collapse. MariaDB unknown flags use CASE true/NOT/else, not the observed failing nullable row-comparison IS NULL spelling; include the Design 7.4 derived/simple-correlated/empty regression and explicit complex-correlated restriction. |
| PCOV-12 Row9/22/N, windows and DDL | Static bindings cover the exact new public seam; no degree-based compiler cutoff or DML/DDL conflation |
| PCOV-13 Version/schema/lowering mismatch | Deterministic hard diagnostic before plan emission; no loading arbitrary user code to recover metadata |
| PCOV-14 Catalogue-only unrelated edit | Same semantic IDs/hashes; only affected catalogue consumers and corpus selections invalidate |
| PCOV-15 Renderer/source-file reconciliation | All 173 extra renderer candidates and 74/124 no-type names classified; ConvertDateTime is source-unavailable, not proved by Convert.java |
| PCOV-16 Locks/MERGE/document-table boundaries | Lock strength/OF/wait rules, PG18 action/returning rows and fixed SQLite JSON_TABLE rejection match Design 4.3/5.2/5.3; unsupported execution contract is distinct from dynamic C# |
| PCOV-17 Package and profile snapshot identity | Exactly 66 source / 68 package payloads; tampered bytes, duplicate/unknown fields, wrong profile interval/setting or CatalogHash fail before plan emission; consumer profile names never select a capability by spelling |
| PCOV-18 Expansion closure and transport | Before/dialect/after passes retain one semantic implementation; a post-pass creating NestedMultisetNode fails closure; MariaDB frame Param has a fixed template and the explicit statically satisfied MySqlConnectorText requirement |

PCOV-09 additionally covers C03's logical ListParameters metadata. For expected
count0, retain the list shape and require a frozen empty list even when SQL has no
physical parameters: missing/type/count errors remain BIND-001/002/003. Use the
stable nested condition `Field(id IN listA) IN listB`, with listA count2 and listB
count0, to make the outer empty-IN lowering remove both lists' physical
occurrences. Both logical shapes remain in semantic preorder, listA then listB;
validate both before physical slots and preserve their descriptors/counts in
shape-v2. A clause already replaced before the final logical graph does not add a
retained list requirement. Native SQL-array values remain scalar slots.

PCOV-12 additionally checks a single long slot used as both a direct frame offset
and an ordinary expression: only the direct occurrence is NonNegativeInt64.
Negative direct values fail BIND-005 at the original Bind boundary; the arithmetic
offset n+5 with n=-2 retains Constraint=None on n and is legal on the accepting
PG/SQLite profiles. Unknown/wrong-type constraint metadata fails BIND-002 before
plan publication. Compare occurrence constraints and complete list-shape arrays
in runtime/compiler parity, FromCompiled publication and version-2 fingerprints;
neither property may be inferred from SQL text or surviving occurrences.

For the final integration lane add runtime factory/render/layout fault injection,
Native AOT execution through unchanged Dapper.AOT Runtime, typed DTO result checks,
and parameter side-effect/guard timing. These require Frontend/Emit/Build/Execution
and are final acceptance dependencies, not start dependencies of this task.

## Local commands and CI selection

After implementation authorization, from the product root:

```bash
python3 eng/orm/catalog/verify.py --catalog src/Orm/Language/Catalog --strict
python3 tests/Orm/Precompile/Coverage/verify.py
dotnet test tests/Orm/Precompile/Coverage/Korda.Orm.Precompile.Coverage.Tests.csproj -c Release
python3 tests/Orm/Precompile/Coverage/verify.py --profiles postgres18,sqlite,mysql84,mariadb118
```

The commands and test project are required outputs of this packet. The first two
are deterministic pure checks and require no database or upstream checkout.
Profile renderer checks require actual profile assemblies but no connection.
`--upstream <local-checkout>` is an explicit optional maintenance argument for the
source audit; it verifies the full expected SHA and never downloads or publishes
source automatically. Database/native lanes are selected by ORM-INTEGRATION's
existing service configuration and consume these maintained cases.

Register the product `orm-precompile-coverage` module against catalogue/schema,
Contracts, language expansion and profile rules. A function change selects its
family corpus and applicable renderer/native consumers. Unrelated Java execution
utilities do not select ORM checks. Do not put product/source audit/database tests
into the Plan/Design prose CI; these packets remain registered under the existing
independent graph/task mechanism.

## Completion boundary

Stop at the accepted catalogue/corpus gate only after every required row has an
honest disposition and every implemented SQL family has a complete compiler
binding. Emit a concise family/profile summary and outstanding source/profile
limitations. Do not claim final native full-language acceptance until Integration
has run the real compile/execute corpus. Do not shrink the denominator to the
prototype or replace missing semantics with raw SQL. No raw source, experimental
script, generated output or test log is committed with this plan.


## Fourth-round Auto boundary and frozen replay coverage

Keep the full reviewed source denominator and all existing PCOV gates. Add
PCOV-20: deliberately remove one available Where/function binding. An ordinary
Auto consumer retains the original site with RuntimeMissingBinding/ORMPC002 and
runs natively with static mapping; the catalogue completeness command fails.
Require fails before emitting replacement source. Restore the binding and require
both the consumer and completeness check to pass. Do not use Auto's build success
as evidence that the missing operation is implemented.

Add PCOV-21: duplicate or wrong-signature binding fails ORMPC026 even in Auto;
invalid SQL semantics and generated compilation errors never become ordinary
misses. Add PCOV-22: an absent optimization candidate is distinguishable from an
invalid actual provider profile and a capability-unsupported explicit requirement.
Use compile-time-design's exact candidate omission and profile replay policy.

Every accepted binding now records its ReplayRecipeId, the exact accessible public
pure API that reconstructs structure from frozen tokens on a profile miss. Ordinary
Field/Param operations use CompiledSqlValues.FromCaptured; list membership uses
its frozen In/NotIn bridges; Limit/Offset use CompiledSqlReplay. Preserve the
original validation barriers. A missing proved recipe prevents replacement of the
whole site and keeps internal coverage red; it does not permit a call to internal
SqlSemanticBuilder from application-generated code or a second snapshot.

Source/package catalogues use ContractVersion=0.4.0 and the retained
RulesVersion=0.3.0. Keep the exact 66 source / 68 packaged payload inventory and
canonical hash protocol. The new contract revision does not justify reducing,
renaming or silently reclassifying any existing required SQL operation.

### Routine metadata and typed statement integration

Register the §4.1 R01 metadata constructors and getters, R02 terminal overloads and R03 block construction/ordered child getter by exact symbol. A generated static statement must use the common statement plan and FromCompiledCommand admission enum. Verify identical runtime/compiler SQL, layout, fingerprint, feature requirements and original argument scheduling; unknown enum input fails KORM-BIND-002. Exercise empty/nonnull routine-return alternatives, independent mode/membership and opaque/nested block effects.

### E04 vendor binary-string adaptation

Require complete method binding for each Appendix C E04 legacy binary-string declaration, including source owner, arity, binary operand order and fixed result identity. Compare ordered static and dynamic binds and byte-for-byte results for the supported profiles.

### E05 elapsed day-to-second intervals

Check all eight no-unit timestamp difference source identities against the §2.1 DayToSecond rules, physical codec prerequisites and the exact static/runtime Native AOT outcome.

### E05 offset-date-time source disposition

Retain the four source identities and independent UTC/original-offset dispositions at both frontends. Check same-instant/different-offset counterexamples. Require per-profile codec and session evidence before promoting any executable capability.

### X01 declared result queries

Map each of the four D05 raw result-query signatures and their X01 wrappers to the shared declared-query factory. Verify a static profile, text, hole types and result shape; witness values and source relations cannot enter the compiled plan.

### X01 declared commands, storage and parts

Require exact declared role, static profile and text, ordered typed inputs, and the selected field result descriptor for strict Bind. Reject unaccounted physical parameters in literal-only text, unknown scalar metadata and unsupported command categories. Keep generic row-count statement and arbitrary storage parity pending beyond their demonstrated subsets. Attribute equivalent/unavailable and pending source decisions as required by the source catalogue.

### A02 integer value carriers

Keep all eighteen A02 integer source declarations as distinct full-signature entries. Prove exact typed capture and result carrier, canonical BigInteger literal encoding, and the profile-specific range rejection vectors in the Design section A02 integer value carriers.

### Q03 PostgreSQL tuple identifiers

Cover the constant-component SqlTupleId constructor, tag 17, typed nullable NULL, signed/range mistakes, bound computed value and rejection of dynamic structural components. Compare shape, captures, physical occurrences, literal fingerprint and static reader/codec requirements between strict and native frontends.

### A02 parameter value inspection and forced rendering

Accept unsupported-mode only for the two explicit Param flag setters and three DSL.inlined overloads enumerated in Design A02 parameter value inspection and forced rendering. Require each exact source declaration, reason, empty CLR binding and four-profile negative corpus. Report these five separately from host-only inspections, accepted bindings, aliases, absent-in-pin and pending work. Mutate a flagged row, add a sixth, remove a reason or add a public binding and the coverage checker must fail.

### M04 single-column keyed MERGE SELECT

Bind `org.jooq.MergeValuesStep1.select.d69206fec57cfea2372d2ff2` to its exact fixed-degree CLR method. With source `201 AS input_id`, input target `id` and an omitted declared primary key `v`, compare ordinary and compiled PostgreSQL 18 operations for both a match and an insert. Require `(41,201)` to become `(201,201)` and an empty table with `v DEFAULT 901` to receive `(201,901)`. Check mismatched or insufficient source descriptors, explicit keys outside the input list and an empty matched update before publication. Compare the SQLite, MySQL and MariaDB refusals to their ordinary operation and phase on the otherwise valid input. Positive admission requires the installed physical case. [Design rule](https://github.com/IzuSharp/Korda-Design/blob/41f98dbe6f42821a848fc5ee9580179efd41c260/docs/korda-orm/precompile-coverage.md#deprecated-keyed-merge-input)

### Q10 lock wait source setters

Verify the independent declarations of `SelectQuery.setForLockModeNoWait`, `setForLockModeSkipLocked` and `setForLockModeWait(int)`, plus their three deprecated `setForUpdate*` forwarding methods. Resolve three exact CLR signatures against the installed assembly. Under a held row, check immediate conflict for a newly initialized Update/NoWait and no rows after replacing NoWait with SkipLocked. Compare ordinary and compiled controls, including preservation of a prior lock's strength, OF targets and wait value. Verify SQLite's lock refusal, the PostgreSQL/MySQL single-command bounded-wait refusals and the MariaDB bounded wait result. Keep all six sources required-planned until the design is accepted and these physical results exist. [Design rule](https://github.com/IzuSharp/Korda-Design/blob/ebe35077d5ebfd8f61795c0f85b030abe66cf75b/docs/korda-orm/precompile-coverage.md#43-complete-locking-modes-and-explicit-execution-boundary)

### E13 SQLite session-dependent temporal input

Verify both generic JSON RETURNING receivers at the exact SQLite profile. Record separately proven absolute inputs, positively identified session-dependent inputs and remaining unimplemented temporal conversion. Assert the precise pre-execution diagnostic for identified context-dependent input and unchanged compiled/Off behavior for admitted cases. An opaque source alone cannot close either declaration. [Design §6.2](https://github.com/IzuSharp/Korda-Design/blob/0fc2e7b09fb9d641c9a2fd8a32890f9a05f3122d/docs/korda-orm/precompile-coverage.md#e13-sqlite-sqljson-temporal-results-and-session-context)

### E13 MySQL-family temporal input and session context

Exercise Auto and Off with the same value, SQL type, conversion and failure stage on each exact MySQL and MariaDB profile. Keep 20 local temporal and eight UTC sites per family open until a generic decision is proved. Track scoped literal and constructor proofs separately. A known unsupported site must identify its missing semantic input. [Design §6.2](https://github.com/IzuSharp/Korda-Design/blob/6174692765ac1cc76a59c2b5c4797cc512617d8a/docs/korda-orm/precompile-coverage.md#e13-mysql-and-mariadb-sqljson-temporal-results-and-session-context)

### E13 elapsed interval input style

Exercise both SQL/JSON receivers with the same ordinary and compiled selections. Include a style-independent signed duration, a selection that changes under PostgreSQL interval input styles, a conversion error and a valid reference value beyond the elapsed carrier. Keep general stored inputs pending until the selection and transport are established. [Design interval input style](https://github.com/IzuSharp/Korda-Design/blob/704f2ad1630105757680141fae56af1d4d56fdd9/docs/korda-orm/precompile-coverage.md#e13-sqljson-elapsed-interval-results-and-input-style)
