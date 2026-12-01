# JS-WIRE-CODECS — Generate exact typed JSON and binary wire codecs

Design baseline: [f10b12afe0a182a6996b892bf0b8686486a999d8](https://github.com/IzuSharp/Korda-Design/tree/f10b12afe0a182a6996b892bf0b8686486a999d8/docs/korda-react), candidate contracts 0.4.0.

Status: `planned_candidate`; product implementation is **not authorized**.
Platform: Linux only. Design revision: 0.4 candidate; the final immutable Design
pin is `design.commit` in the implementation graph. Read
[execution-protocol.md](../execution-protocol.md) before work.

## Goal and frozen inputs

Integrate canonical JS-C10 models, selected scalar codecs and generated managed
materializers into independently consumable typed codec artifacts. This task owns
root/codec selection, facade linkage and .NET context generation. Reader grammar,
writer escaping and managed DTO schedules have separate owners and acceptance.

Read full-stack-implementation and the complete WireContracts declarations. The
selected Runtime source is `deae2e32bf0e018e09d64597b7c59b62b73bb3ce` (MIT), including
JsonSourceGenerator context generation and converter/metadata policy. Exact
numeric/text/calendar algorithms come from their source/member manifests. The
research's actual generated DTO, read/write and HTTP evidence is FS-R2-E01–E09;
the first-round hand-modeled body probes are historical controls only.

## Dependencies and exclusive files

Start: JS-FOUNDATION. Acceptance: JS-WIRE-MODEL, JS-WIRE-MATERIALIZATION,
JS-JSON-READER, JS-JSON-WRITER, JS-NUMERICS, JS-DECIMAL, JS-TEXT,
JS-TIME-GLOBALIZATION, JS-COLLECTIONS, JS-EMITTER, JS-MODULE-LINK.

| Files | Responsibility |
| --- | --- |
| `Korda.Contracts.Codecs/Registry/{CodecRegistry,RootResolver,PlanJoin}.cs` | Exact codec identities, typed read/write roots and closure |
| `CodeGeneration/{ManagedCodecModuleBuilder,CSharpContext,SchemaBridge}.cs` | Public facade -> managed entry mapping, .NET context/config and optional schema |
| `ScalarPolicies/{Numbers,Dates,Enums,Binary}.cs` | Versioned wire-policy selection and validation |
| `packages/javascript/codecs/{scalars,collections,binary}/` | Granular wire adapters over accepted BCL/reader/writer services |
| `Fixtures/wire-codecs/` | Exact cross-runtime bytes, closure and policy integration |

This scope excludes Reader/, Writer/, Materialization/ and Serialization/ and
never owns the entire codec project directory. The sole WireContracts owner is
JS-WIRE-MODEL. All consumers compile against the same contract assembly.

## Concrete implementation

1. Resolve each CodecRequirement by exact version/content and managed read/write
   target. Validate selected WireType roots, recursive references, operation mode
   and serializer behavior before generating source or semantic artifacts.
2. Join the independently extracted ConstructionPlan and SerializationPlan with
   the corresponding algorithm modules. Build IWireCodecBuilder results using the
   actual BoundModule/EntryPoints/Diagnostics contracts. Generated codec facades
   bind to ordinary managed body artifacts before link/closure; they are not
   foreign imports and cannot replace DTO methods with handwritten JS.
3. Generate context declarations and selected .NET options before final consumer
   compilation/source generation. Metadata versus SerializeHandler and buffered
   versus continuation are explicit versioned choices, never implicit speed flags.
4. Select wide integer decimal-string policies with exact widths/range checks.
   Decimal text versus raw-word policy remains separate; validate scale/coefficient
   and reserved bits before reading. Reuse the accepted numeric/BCL algorithms.
5. Preserve floating bits and the chosen signed-zero/non-finite wire policy through
   typed writer calls. DateTime ticks/kind, DateTimeOffset offset/fraction,
   DateOnly/TimeOnly calendar values and TimeSpan never coerce to JS Date merely
   because it is convenient. Guid/enum/base64/binary maps have exact independent
   validators and version identities.
6. Specialize nullable/list/map/tagged/reference codecs by their interned element
   and key policies. Safe own-data keys preserve __proto__/constructor/prototype.
   A configured custom converter declares its exact schema plus compiled read and
   write entries; unresolved conversions fail before emission.
7. Submit every helper/type/serializer/predicate dependency to the same module
   linker and capability closure. Retain only reachable helpers and registered
   reference metadata. A general schema interpreter is not an ordinary runtime
   dependency of statically generated codecs.
8. Preserve source/algorithm/license and exact member/test mapping through every
   adapter. Keep owned plan/content hashes distinct from provider metadata IDs and
   updated diagnostic source positions.

## Validation and expected results

Run the ten-kind invoice in both directions with exact .NET/JS bytes and decoded
values. Include Int64/UInt64 limits, >2^53, decimal scale/zero/raw words, signed
floating zero, non-finite policy, date/leap/offset boundaries, enum flags and
invalid base64. The FS-E06 six-pair bit control remains visible; whole stringify
is a failing control, not the exact codec implementation.

Integrate real generated read/write bodies from JS-WIRE-MATERIALIZATION, including
42 construction cases, four EH order controls, 36 writer observations and the
separate true async mode. Add nested/recursive/custom converter and reference
branches before advertising those profiles. Test exact property names, omission
versus explicit null/default, cross-module facade binding, missing codec and
mismatched behavior/content hashes. Run optimized/unoptimized and independently
compiled consumer modules.

```bash
node tests/JavaScript/Conformance/run.mjs --suite wire-codecs --configuration Release --require-generated
```

Use a semantically equivalent direct JS control for the candidate C13 <=1.15
latency gate. Attribute validation, copying, metadata/reference tables and buffers;
unchecked JSON.parse/stringify is not a matched codec baseline. Assert numeric-only
roots do not include unrelated scalar or React helpers.

## Delivery

Round-three FS-R3-E01 adds 31 stateful scenarios / 124 inputs, independently
matching original STJ, generated C#/.NET and ordinary/optimized JS in Node and
Chromium. Retain its configured converter identity, live captured-cell,
multicast last-result, before/after effect, lazy metadata-selection and
post-converter trailing-input controls. The same test subset does not establish
independent module linkage or every options member. In particular, freezing
options is not eager resolution of all type contracts, and a mutable external
registration dictionary must not be consulted again to replace already selected
delegates. See Design `full-stack-validation-round3.md` and implementation
section 13 for the exact provider/ownership boundary.

FS-R3-E02 extends that overlapping corpus to 38 scenarios / 152 inputs with
the same compiled user ResolveSample factory in original STJ and generated code.
The 152 comparisons pass original-STJ/generated-.NET/ordinary/optimized paths
and both browser variants, with 208 matched writer disposals. Implement the
terminal Success(value)/Failure(ExceptionDispatchInfo) entry algorithm in Design
section 13.1. Run the factory before publication; after success or failure select
the first terminal entry. Explicitly test cached failure after user repair,
independent options, bounded reentry, inner-success/outer-failure and
inner-failure/outer-recovery. A recursion sentinel or per-callback factory rerun
changes the observed behavior. Preserve dispatch identity, not only exception
type/message. Root activation retains one success per operation and no failed
entry across roots. Physical worker races and arbitrary modifier extraction are
separate acceptance cases; the same-agent evidence does not accept them.

FS-R3-E03 repeats the same 152 inputs across four independently emitted PEs.
Its official STJ generator references the real Services PE, and effective metadata
records exact defining assembly/MVID/member tokens before Codecs is generated and
compiled against that reference. All original-STJ/generated-.NET/Node/Chromium
observations agree; the inherited GenericBase<Int32> accessor retains its actual
declaring type. Implement Design section 13.2's metadata-ownership sequence and
keep expected outcomes out of generation. Coordinate native provider selection
with JS-MODULE-LINK: ten explicitly admitted Bridge bodies are replaced only after
typed import, while all 69 user/codec method records remain unchanged. Preserve
the three actual PE-join and three provider-selection rejection controls described
in Design `full-stack-validation-round3.md` section 7. This is additional module
integration evidence, not 152 disjoint new serializer semantics or general C03
multi-module acceptance.

Deliver codec registry/root integration, generated managed facade artifacts,
.NET context/config writer and exact typed corpus. JS-CLIENT owns transport and
JS-SERVER owns endpoint registration. This packet neither duplicates the three
algorithm tasks nor delegates an unresolved serializer architecture to Foundation.

FS-R3-E04 adds exact generic single-value codec targets. Bind ReadValue<T>(ref
Utf8JsonReader, JsonSerializerOptions, JsonTypeInfo<T>, RootReadScope) to JsonReader
with Ref, SerializerOptions, and two qualified RetainedService arguments. Bind
WriteValue<T>(Utf8JsonWriter, T, JsonSerializerOptions, JsonTypeInfo<T>) to JsonWriter,
MemberValue, SerializerOptions and the metadata service. Use the existing
RootOperation/DoNotCache/ExclusiveRegistration activation for the closed metadata
lookup and a separate root-scope registration; the versioned provider retains its
own shared metadata context and configuration lifecycle. The compiled wrapper
derives effective options from metadata.Options. Do not invent another C10 record
or change the SerializerOptions argument's meaning to conceal that derivation.

The selected codec owns value shape/callbacks and handles null itself. Its final
input profile has no read-ahead requirement. Root initial/trailing reads and
writer/lease disposal execute once outside nested value calls. Reconstruct the
two-value array-envelope controls with ordinary objects, null, quoted integers,
callback traces, exact consumed-byte/terminal-token observations and a failing
inner number path. Compare value calls with original STJ ref-reader/writer
overloads, and compare the nested path with original outer-array deserialization.
Do not count that envelope as acceptance of a general collection codec. Run all
admitted inputs in both JS variants and actual Chromium, with per-request zero
EH frames, equal writer creations/disposals, and no Node Buffer in the browser.

## FS-R3-E05 actual public-record execution

The connected experiment transports the unchanged public C10 records and
binds them to real generated factory/value-entry bodies. Its nine main requests
cover six original value comparisons and three root retry counts; retain every
recorded native field and both Node/browser variants. Five indexed methods mean
four main targets plus a separately exercised ForwardScope dependency, not five
main execution claims.

The implementation must use each selected call's exact retained-service reference
and parameter ordinal. A same-type base service feeding a forwarded service is
valid and cannot be rejected by a global type-only lookup. A multicast factory
runs in order, publishes its final successful result and stops on failure; include
every invocation in its implementation fingerprint.

Keep caller carriers as real managed objects with actual fields. Getters and
generic casts retain their ordinary compiled C# semantics. Before a value read or
write, use the current metadata/scope fields and validate the exact metadata T.
Wrong-type/null failures occur before cursor or writer effects. Preserve the eight
original caller controls and six live-field/manual-carrier controls, including
strict replacement metadata, an updated `$[7].Value` path, manual initialization
and null fields. A hidden activation snapshot cannot override later field writes.

Service activation, selected-call binding and single-value lifetime remain distinct:
binding already supplied retained arguments cannot activate a second root or rerun
factories. DoNotCache failures permit later roots to retry, while provider-shared
metadata and per-root scopes retain their separate identities. Design
full-stack-implementation §§13.6–13.7 gives the concrete admission and hashing
order. This static-call/root-operation evidence does not accept every existing
instance/effective-contract/cross-module/streaming profile or authorize product
implementation.

## FS-R3-E06 configured instance call binding

The reviewed private candidate consumes a real nonnull ServiceWireReceiver from
the unchanged public C10 records. Bind the exact closed, virtual instance
ConfiguredTokenConverter.Read/Write definitions from Services to the independently
compiled Bridge, Codecs and App modules. Read arguments retain JsonReader with Ref,
DeclaredValueType and SerializerOptions; Write arguments retain JsonWriter,
MemberValue and SerializerOptions. Match every ordinal, exact closed type,
ref-kind, result and defining method before emitting the call adapter.

The registration is RetainedConfiguration, SerializerOptions lifetime,
Factory=null, DoNotCache and ExclusiveRegistration. Retain the supplied object
under the qualified registration/options identity. The configuration hash
describes policy and must not merge live instances or snapshot mutable fields.
The existing managed registration lookup and cast execute as ordinary C#.
Distinguish an absent registration from a present null receiver. Pass the actual
caller options even when they differ from the registration options. Later changes
to an external registration dictionary do not replace an already registered
instance. Original application constructors still execute.

Only the two InstanceCalls.Read/Write wrappers join the ten existing reader,
writer and options bridges. Derive that exact twelve-method allowlist from the
actual Bridge metadata and compare it with both requested replacements and the
emitter's selected methods. Missing/duplicate bridges and attempts to replace the
original converter body reject before output. Keep GetReceiver, user converters,
codec bodies, initial/trailing reads, exception paths and writer-finally logic in
the static compiled route. The reconstructible fixture changes only the two
recorded Token callsites in Codecs; Services, Transport and Cases remain unchanged.

Execute the original Token scenarios 03/15/23/29 at offsets 0/17, then the seven
controls for equal configuration with distinct instances/options, different caller
options, registered null, missing registration, wrong type, duplicate registration
and external-map replacement. The fifteen-input vector passes actual .NET and both
Node/Chromium variants with every recorded field equal. Per host/variant, fourteen
Read bodies and nine Write bodies execute; a separate null attempt makes twenty-four
value events. Nine writers are created/disposed, with zero active writers and
managed frames after every request. The eight original STJ comparisons belong to
the same fifteen inputs, and 84 admitted source records do not imply 84 executed
methods.

Preserve the forty-nine parsed refusal controls in each output and the separately
audited physical/dependency/emitter controls owned with JS-WIRE-MODEL. Full outcome
comparison excludes fields the fixture does not observe, including exception
messages. The unchanged Token.Read does not advance the reader or use
typeToConvert; ref-location/type-role admission is demonstrated, while broader
mutating-reader and managed-Type observations remain required. This bounded
configured-instance result supplements E05. General converter families, other
service lifetimes, asynchronous conversion and complete C03 admission remain
separate obligations. Shared-core integration requires a new current publication.


## FS-R3-E07 effective-contract factory execution

Implement Design full-stack-implementation §13.10 without a second activation
cache. Retain compiled `Codec.SampleScope` as the only Find/Capture/Cache/Throw
owner. Generate the qualified registration and exact closed MetadataType cache
key before caller compilation; use live options identity as the outer scope.
Read the constants back from the Bridge PE. Implementation hashes are verified
separately and do not appear inside the compiled cache-key constant.

Bind the effective service factory to the exact DirectInstance `Services.ResolveSample()`
target and the supplied retained `Services` receiver. Preserve compiled
`GetReceiver(options)` lookup/cast. Permit only the one CreateSelection source
bridge alongside the ten existing reader/writer/options leaves. No factory,
callback, codec or SampleScope body can enter that replacement allowlist.

On a cache miss, call the actual factory and capture its managed exception with
ExceptionDispatchInfo. Publish using the first terminal entry for that options/key;
then return the winning selection or rethrow its stored exception. Keep both
inner-success/outer-failure and inner-failure/outer-recovery orders. A suppressed
outer failure must not reach the caller's filter. Missing/null/wrong-type receiver
failures preserve their distinct managed types and are cached under the same
policy. A per-runtime bound-plan metadata cache cannot retain activation results.

Reconstruct unchanged E03 scenarios 30–37 at offsets 0/17 and the nine controls
from Design §13.10. Compare all six native Outcome fields and the sixteen original
STJ records. Run the twenty-five requests in both Node/Chromium outputs with zero
remaining frames or active writers after each request; expect thirty-two factory
attempts and ten matched writer creations/disposals per output. These counts
are fixture observations, not a requirement to add allocation or repeated calls
when the accepted production implementation can preserve semantics more directly.
The independently reviewed evidence is full-stack-validation-round3 §11.
General factory/lifetime/async/metadata and C03 obligations remain separate.

## Composed E04–E07 codec and provider preservation

The actual new composition in Design full-stack-validation-round3 §12 keeps all
original business sources, native PEs and managed consumer/cache algorithms.
It uses the explicit all-module layout merge and complete provider closure from
full-stack-implementation §13.11. Relocate only the declared helper/binding import
specifiers, then reverse the transformation to prove equality with the old source.
Do not silently replace a generated reader, writer, callback or cache body while
updating its compiler paths. A provider import changed transitively must appear
in the new closure and its affected acceptance runs.

Reconstruct the original E04 281+1, E05 nine, E06 fifteen and E07 twenty-five
generated inputs with their matching native observations. Run both emitted
variants in Node and Chromium and check every result field, writer lifetime and
EH frame after each call. Preserve E04's six additional native-only controls as
such. Expected balanced writer counts for these fixtures are 69 in E04's main
batch, two in E05, nine in E06 and ten in E07. Resource counts are observations
of the retained fixtures, not independent API coverage or required allocations.
All four profiles have now completed this fresh execution and independent review;
general converter/schema/streaming/async/worker obligations remain distinct.

## Fourth-round retained-reader native C10 and HTTP evidence

Design `full-stack-retained-http-read-round4.md` records this native input and its concrete generated obligations.
The common native input uses original STJ's metadata source generator to emit six real C# context files, then retains one converter/options/JsonTypeInfo scope across its cancel/retry pair. The HTTP harness references the unchanged common PE and original Contracts/provider bytes; it does not recompile or emulate the DTO or codec. This is a native reference for future exact root/type-info/converter closure, not a generated JS codec artifact or new C10 WireContractBundle extraction. Preserve exact original provider, compiler/generator and fixed-PE provenance. Historical Runtime source-map Git blobs remain inherited records; missing recovered raw sources are not described as newly fetched or as an entire-runtime reproducible build.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.
