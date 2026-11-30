# JS-WIRE-CODECS — Generate exact typed JSON and binary wire codecs

Design baseline: [8a7754388976442d3530a4d7825ed927d332a089](https://github.com/IzuSharp/Korda-Design/tree/8a7754388976442d3530a4d7825ed927d332a089/docs/korda-react), candidate contracts 0.3.0.

Status: `planned_candidate`; product implementation is **not authorized**.
Platform: Linux only. Design revision: 0.3 candidate; the final immutable Design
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
