# JS-BCL — resolve and verify the complete managed library surface

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C01/04/05/13 version 0.1.0 from Design `35a2f96fd5d0f567671989b9daf4d0eb426846ad`,
`csharp-target-profile.md` B01–B34, `runtime-semantics.md` and the symbol/member
provenance in `dotnet-sources.md`. This task owns reference inventory, canonical
member manifests, resolution and the library coverage aggregate. Algorithms are
implemented by their explicit semantic/shard owners; this is not a serial task
to implement every BCL family in one directory.

Start after JS-FOUNDATION with actual frozen symbol/manifest/fixture contracts.
Acceptance dependencies: JS-FRONTEND, JS-DECLARATIONS, JS-LOCATIONS, JS-NUMERICS,
JS-DECIMAL, JS-ASYNC, JS-ITERATORS, JS-COLLECTIONS, JS-TEXT, JS-MATH, JS-REGEX,
JS-TIME-GLOBALIZATION, JS-IO-HOST, JS-DYNAMIC, JS-PORTABLE-IL, JS-MODULE-LINK and
JS-VALIDATION. The five additional shards all begin independently from Foundation.
No dependency on JS-BUILD, JS-SHARED, Code First or final integration is introduced.
B23/B29 public Code First/shared-validation adapters remain named external
integration obligations; their actual joint acceptance belongs to JS-INTEGRATION,
and must not be promoted to implemented by this component's manifest fixtures.

## Ownership and domain map

| Owned path | Responsibility |
| --- | --- |
| `src/JavaScript/Korda.JavaScript.Library/Inventory/` | Reference metadata reader, public-member inventory and family classification |
| `src/JavaScript/Korda.JavaScript.Library/Manifests/` | Canonical per-member manifest and domain contributions |
| `src/JavaScript/Korda.JavaScript.Library/Resolution/` | Exact implementation/capability resolver and dependency explanations |
| `src/JavaScript/Korda.JavaScript.Library/Compatibility/` | Coverage joining, mismatch diagnostics and portable source/binary policy |
| `tests/JavaScript/Bcl/`, `tests/JavaScript/Conformance/Fixtures/bcl/` | Inventory/closure/source-package/gap/host-negative fixtures |

| Algorithm domain | Implementation owner |
| --- | --- |
| Types, Nullable, tuples, delegates, generic descriptors | JS-DECLARATIONS and JS-LOCATIONS |
| Numeric widths/IEEE/BigInteger/Int128/Half, Decimal | JS-NUMERICS and JS-DECIMAL |
| Arrays/slices/refs/unsafe storage/synchronization storage | JS-LOCATIONS, with collection APIs in JS-COLLECTIONS |
| Task/cancellation/disposal/enumeration | JS-ASYNC, JS-ITERATORS and JS-EXCEPTIONS |
| Collections, comparers, immutable/frozen/concurrent facades, LINQ | JS-COLLECTIONS; cross-agent storage is an explicit host contract |
| Strings/identity/intern, Char/Rune, StringBuilder, parsing/formatting, encodings/endian | JS-TEXT |
| Math/MathF, Complex, vector/matrix/quaternion algorithms | JS-MATH |
| Regex parser, interpreter, symbolic/nonbacktracking and generated forms | JS-REGEX |
| Ticks/date/timezones, cultures/calendars/collation/normalization/data packs | JS-TIME-GLOBALIZATION |
| Streams, HTTP, Guid/random/crypto, resources and host services | JS-IO-HOST |
| Reflection, dynamic binding, expressions/query-provider protocol | JS-DYNAMIC |
| Emitted/loaded portable assemblies and runtime-created code | JS-PORTABLE-IL |
| Serializer metadata/wire adapters and shared validation | C10/C11 owners; actual generated integration at JS-INTEGRATION |

The inventory must identify additional members within each family rather than
assuming the table is an overload list. An unclassified member is a coverage
failure with an owner assignment; it is never hidden by namespace/type stubs.

## Mature sources and ordered algorithm

Reference assemblies are the pinned .NET 11 profile inputs. Runtime
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce` supplies corresponding implementations
and tests. DS-19 DependencyAnalyzer.AddRoot/static/conditional/dynamic edges and
DS-20 ILLink HandleCallAction/FlowAnnotations/RequireDynamicallyAccessedMembersAction
supply closure and retention patterns. Roslyn
`1324e1d34a0490454837a22370e75bbaeecffb87` public symbols and
System.Reflection.Metadata supply exact type/member/signature data. Consume
packages directly and retain MIT notices for adapted algorithms; never redistribute
specification text under an assumed blanket MIT grant.

1. Read all admitted reference assemblies and enumerate public/protected and
   compiler-required internal members with exact signatures, generic arity,
   ref/custom-modifier/calling-convention shape, accessors, constants and attributes.
   Assign canonical keys through the frozen identity contract. Track type forwards
   and facade/implementation identity; don't match by simple names.
2. Generate deterministic inventory entries with family/owner and four distinct
   axes: C# binding/internal semantics, BCL implementation, JS import and JS/TS
   export. Roslyn binding success only populates its own axis. A .d.ts or a native
   implementation cannot mark managed BCL compatibility by implication.
3. Merge domain contributions into one exact per-member manifest: profile and ABI
   version, implementation route/module/helper, source SHA/file/symbol/license,
   dependencies, effect/init/metadata requirements, semantic policy, host adapter,
   positive/negative fixture IDs and evidence lane. Detect duplicate competing
   implementations, stale signatures, unknown helper IDs and missing test joins.
4. Resolve reachable members to one of: compiled portable C# source, verified
   portable IL, selected runtime helper, generated synthesis/intrinsic, or declared
   host adapter. Source algorithms use the real frontend and retain dependency
   closure; a reference-only NuGet asset is not an executable implementation.
   Every admitted route declares its concrete dependencies and tested behavior.
5. Traverse the linker's existing symbol/context graph, including generic slots,
   static initialization, callbacks, serializers, reflection and dynamic-load
   roots. Attach member/host/retention requirements without inventing a second
   guessed call graph. Memoize by canonical member/context and policy revision;
   emit a shortest useful reason chain for an unavailable dependency.
6. Diagnose implementation gaps separately from real host restrictions. A missing
   portable overload names its implementation owner and coverage row; no runtime
   stub returning default is emitted. A browser Process/native-DLL operation
   identifies the absent host capability and available Node/native/server adapter.
   Dynamic unbounded lookup must declare a retention/load scope, not erase errors.
7. Join actual accepted shard records for B01–B34 and exact member obligations.
   External C10/C11 entries retain their explicit pending-integration state until
   their owner supplies real acceptance. A product-level complete claim requires
   that integration gate, not a fake accepted manifest fixture. Every target
   member is implemented, has a specified host adapter, or has an evidenced
   platform limitation; development gaps remain failures and visible tasks.
8. Publish the machine-readable compatibility index and reason API for build,
   package tooling and diagnostics. Keep SDK/API changes detectable: a reference
   update adds/removes members in a reviewed delta with a concrete owner and test
   decision. Do not silently inherit a newer SDK surface at compile time.

## Acceptance

| Fixture | Required outcome |
| --- | --- |
| Reference metadata contains a new overload in an existing supported type | Inventory delta and unimplemented-member failure until its real contribution/test exists |
| Program binds to a facade but only a reference assembly is available | Missing implementation diagnostic with exact signature and dependency chain |
| Small portable source package and equivalent portable IL package | Same reachable symbols resolve to real implementations and execute the selected managed behavior |
| Int32-only program | No Decimal, culture data, Regex, reflection, Task or portable-IL executor dependency |
| Text + Decimal + DateTime + Regex + stream package closure | Actual shard mappings resolve together; identity, precision and error policies remain distinct |
| Unused host-only member versus reachable host-only helper/static initializer | Unused body may be omitted; reachable capability fails with original root/reason chain |
| Generic comparer, cctor, callback and reflection dependency | Each necessary implementation/metadata/helper is retained |
| Conflicting member entries, stale ABI/profile, duplicate canonical identity | Deterministic manifest/compatibility failure before publication |
| B23/B29 external contract fixture exists without actual owner acceptance | Remains pending-integration, never reports completed BCL runtime compatibility |
| Missing native adapter versus unimplemented pure managed overload | Different diagnostic classifications and actionable alternatives/owners |

Future commands: `dotnet test tests/JavaScript/Bcl/Bcl.Tests.csproj -c Release
--disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs --suite bcl
--configuration Release --require-generated`. Run real module contributions and
the linker for closure cases. Inventory-only cases are explicitly structural;
source/IL execution claims carry actual compiler/component provenance. Each
algorithm shard's full upstream-derived fixtures remain mandatory, not replaced
by one cross-family smoke test.

Resource gates: inventory generation and manifest serialization are deterministic;
closure traversal is bounded by reachable symbol/context/edge count and uses
shared reason nodes instead of copying every path. No runtime compatibility
registry retains all BCL algorithms solely because the build-time index contains
them. Report member counts, dependency slices, cache invalidation and retained
bytes per family. Proposed reviewed regression budget is 15% for fixed inventory
and closure corpora after correctness; no artificial runtime microbenchmark is
required for a build-only resolver.

## Result and review

Deliver the exact public-member inventory, domain contribution manifests,
implementation/host diagnostics and generated compatibility report. Show all
remaining gaps honestly, including external integration, and do not replace
missing algorithms with research labels or success-shaped stubs. Shared registry
schema/project/graph changes remain Foundation/coordinator-owned.
