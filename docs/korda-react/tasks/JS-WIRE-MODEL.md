# JS-WIRE-MODEL — Extract a canonical Code First contract before consumer compilation

Design baseline: [349286d96ae679030752564401c1cdec32d37701](https://github.com/IzuSharp/Korda-Design/tree/349286d96ae679030752564401c1cdec32d37701/docs/korda-react), candidate contracts 0.4.0.

Status: `planned_candidate`; product implementation is **not authorized**.
Platform: Linux only. Design revision: 0.4 candidate; the final immutable Design
pin is `design.commit` in the implementation graph. Read
[execution-protocol.md](../execution-protocol.md) before work.

## Goal and frozen inputs

Extract one canonical JS-C10 WireContractBundle with independent ConstructionPlan
and SerializationPlan graphs from actual C# contract symbols and selected
serializer metadata. Preserve exact creator/accessor/field/predicate/callback
identities and explicit pre-generation stages. A DTO is a real referenced managed
type before consumer and source-generated context compilation.

Use Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce` (MIT):
JsonSourceGenerator.Parser TryGetDeserializationConstructor,
ParseConstructorParameters/ParsePropertyInitializers;
JsonTypeInfo/JsonPropertyInfo/AssociatedParameter/ConstructorAttributeProvider;
JsonSchemaExporter.MapJsonSchemaCore. ASP.NET
`1def4cdc07dc10fc267136060e3ef5c1a96d4a99` OpenApiSchemaService is an optional schema
oracle. FS-R2-E01 extracts ten real read plans; E08 independently extracts six
writer plans, with no DTO effects during extraction.

## Dependencies and ownership

Start: JS-FOUNDATION. Acceptance: JS-FRONTEND. Consume the final immutable bound
Contracts artifact and selected generator metadata. JS-BUILD invokes the explicit
stages; the extractor never assumes sibling generators see each other's fresh
source in the same driver pass.

| Files | Responsibility |
| --- | --- |
| `Korda.JavaScript.Contracts/Wire/WireContracts.cs` | Sole complete C10 declaration owner after Foundation |
| `Korda.Contracts/{HttpContract,Operation,WireContract,Codec}.cs` | Authoring attributes and explicit policies |
| `Korda.Contracts.Compiler/Extraction/{Roots,TypeTraversal,SerializerPolicy,ConstructionPolicy,SerializationPolicy,OperationParser}.cs` | Exact symbol traversal and effective policy extraction |
| `Korda.Contracts.Compiler/Validation/{WireValidator,CompatibilityComparer,MetadataAgreement}.cs` | Recursive shape, version and official metadata agreement |
| `Fixtures/wire-model/` | Real generated DTO, recursive/generic/read/write metadata cases |

## Concrete implementation

1. Resolve each root by full assembly/module/symbol identity under the evaluated
   project snapshot. Intern constructed types before recursive traversal; an open
   type parameter needs a declared operation specialization, not object fallback.
2. Record original JSON name separately from the managed member. Track read/write
   nullability, requiredness, defaults/absence, ignore rules and codec independently.
   Select the actual constructor and its parameter defaults/positions; preserve
   synthetic member-initializer order and exact init-accessor targets.
3. Extract read schedules from the selected Runtime policy: early/buffered/populate
   strategy, duplicate/required phase, deferred raw/typed values and trailing-input
   validation. Bind callback interface maps to exact implementing methods.
4. Extract writer plans independently: effective getter or field, stable property
   order, configured ignore policy, compiled ShouldSerialize entry, selected
   reference/depth/nullability and before/after callbacks. Never execute a getter,
   constructor or callback to infer the plan. Arbitrary dynamic resolver delegates
   require a declared compiled adapter/configuration contract; unresolved delegates
   fail extraction with their actual origin.
5. Resolve serializer behavior/version and ReadCore/WriteCore exception rules,
   including missing-path versus populated-path, marked framework errors and
   NotSupported wrapping. Mode switches are semantic changes, not performance flags.
6. Parse operation routes, parameter source/style/order, response status/content
   types and stream mode. Validate unique IDs/routes and body/cancellation roles.
7. Hash all semantic symbols/policies/codecs plus the serializer source/config
   identity; keep diagnostic source origins separately fresh. Generate context and
   client input descriptors before final consumer compilation. Validate optional
   OpenAPI/schema against official metadata without requiring server startup.

## Diagnostics and tests

Use KJSWIRE0001–0005 with member/operation source and dependency trace. Reject
unknown converters, mismatched target symbols, ambiguous wire names/routes, open
operation shapes, invalid initialization order and generator cycles. A valid
recursive schema is not an invalid cyclic runtime value; reference policy resolves
that separate concern. No unsupported branch silently emits object/any.

Reconstruct E01/E08 metadata extraction and compare every creator/default/init/
callback/getter/field/order/predicate/nullability decision. Include attributes on
fields, negative order, strange UTF-16 wire names, read-only/write-only properties,
required init, positional records and closed generic/nested contracts. Extend the
same registry with Populate, polymorphism/reference and explicit custom codecs.
Verify position-only edits retain semantic content but refresh diagnostics, and
changing a writer predicate, read mode or callback changes the content hash.

The Contracts-generated DTO must appear in actual source-generated .NET metadata;
the same-driver false/explicit-stage true control remains a required regression.

Round-three FS-R3-E02 requires wire schema 0.3 and the additive service-binding
table. Use the exact legality matrix in Design public-contracts section 7:
retained configuration, effective closed-type resolution and per-root operation
are different activation phases. WireServiceReference stays immutable identity;
the binding records exact factory, failure and publication policy. Namespace
registration IDs by owning ContractId and preserve exact closed metadata identity.
Do not serialize live service objects, closure cells or cached exceptions into
the artifact. Factory/body dependency closure is hashed and rooted. Several
selected callbacks can share one typed aggregate service, with one resolution.
Extend MetadataAgreement/WireValidator with the 30 added independent protocol
controls; that historical 0.3.0 declaration corpus has 806 types / 116 checks.
The current aggregate 0.4.0 adds the independently validated C07 alias declaration;
C10 remains wire 0.3 and its prior executions retain their original build identity.

FS-R3-E04 fixes the runtime-metadata integration in Design full-stack-implementation
sections 13.3–13.5. Extract default metadata from the exact PE imported by the
consumer, including MVID/content, property/field/accessor token associations,
closed defining owners, constructor/callback targets and default policy attributes.
Do not emit a second source compilation and assume its PE identity is unchanged.
Validate these associations against an independent PEReader view and reject a
wrong token, owner, module, source-body replacement or duplicate implementation.
Only the six named E04 bridge methods may replace an owned source body in that
profile; original tests, modifiers, getters, callbacks and codec bodies remain
ordinary compiled methods. Preserve parsed-object controls separately from actual
on-disk PE/source/metadata mutations.

Represent admitted effectful metadata providers as versioned compiled codec/service
implementations, not a build-time snapshot of an arbitrary modifier closure.
Existing CodecRequirement and WireServiceBindingPlan suffice for E04. A closed-T
metadata factory may be a RootOperation registration with DoNotCache and
ExclusiveRegistration; MetadataType is null for that activation, and the exact
closed T belongs to the factory method reference. The provider's internal shared
metadata cache/configuration state is not duplicated by another service cache.
RootOperation does not promise a newly allocated service instance per root.
The read scope is a distinct registration; argument roles and both retained
service types must match the exact managed signatures. Preserve explicit managed
derivation of metadata.Options without changing SerializerOptions slot meaning.
Reject ambiguous same-ValueType codec selection without a use-site CodecId.

```bash
node tests/JavaScript/Conformance/run.mjs --suite wire-model --configuration Release --require-generated
```

Traverse each interned type once per policy/context, including diamonds/cycles.
Retain no host Roslyn Compilation, host-.NET JsonTypeInfo or host delegate object
in the owned cross-module artifact or browser bundle. Owned runtime metadata and
ordinary compiled delegate instances have their declared runtime lifecycle; they
are not leaked provider objects.

## Delivery

Deliver the one declaration unit, authoring attributes, extractor/validator and
metadata agreement fixtures. Materialization and Codecs consume this model;
transport, endpoint registration and actual reader/writer algorithms have other
owners. No duplicate Model directory redefines canonical C10 records.

## FS-R3-E05 actual record admission

The public-record experiment now binds real emitted methods through the unchanged
0.3.0 Contracts assembly. Consume Design full-stack-implementation §§13.6–13.7 and
full-stack-validation-round3 §9. Join the producer index with independent PE tables:
actual assembly identity, ModuleDefinition.Name, MVID/content, type token/name and
method token/owner/name/IL. Do not substitute a rehashed self-consistent index for
that native association. Required negatives retain the original wrong type token,
zero IL hash and consistently renamed module identity.

Validate structural tables and rows before semantic lookup, including null
codec/type/method entries and exact parameter positions. Preserve the 37 original
profile controls, three frozen null-row counterexamples and eight current-stage
structural controls without treating repeated shapes as new features. Diagnostics
must precede service activation and must not leak host TypeError.

Hash the actual factory/codec dependency closure, including reachable callees and
selected providers. The conservative research closure uses the whole defining PE;
the actual compiler's dependency table independently verifies completeness. Reject
a removed provider even after all declared fingerprints are recomputed. Hash every
factory invocation in order, including later multicast entries. Use the documented
versioned UTF-16/ASCII canonical writer for this profile; native JSON serializers
and JSON.stringify do not share an implicit escaping convention. Newly admitted
polymorphic variants require their own discriminator-aware hash controls.

This evidence is the static-call/root-operation profile. Existing instance,
effective-contract, cross-module and streaming records retain their required
implementation work and acceptance. No declaration revision or task authorization
change follows from the experiment.

## FS-R3-E06 instance records and PE-backed type facts

The configured-instance profile uses the same Contracts 0.3.0 assembly and C10
wire 0.3 records. Serialize the declared WireReceiverPlan polymorphically with the
explicit ServiceWireReceiver discriminator. Canonicalization must preserve the
declared root type: erasing it to Object produced an additional root discriminator
and a real native/JavaScript hash disagreement. Use the same explicit polymorphism
configuration for canonical serialization and transport, with the versioned
UTF-16 ordinal/ASCII writer and safe-integer number domain.

Read type attributes and the actual base type independently from each defining PE.
Join every indexed type token/name, MVID, content hash, IsSealed and IsValueType
to those native facts before the consumer uses them to admit a sealed reference
receiver. Join each target's exact module, token, owner, method name and IL to
the native table and imported method. Keep the closed runtime key and definition
key distinct. Recomputed index/artifact hashes cannot replace these associations.

Hash the four participating PEs and actual selected compiler/provider dependencies.
For this conservative profile, only the two wire outputs are excluded from their
own implementation closure; separately verify their transport and publication
identities. Include the producer, importer/emitter, dependency walker and gate
source identities with preserved snapshots. The final private candidate has 118
closure inputs, including 25 build/validation tool inputs. This is a checked
dependency inventory, not an execution or public-member count.

Reconstruct four raw-byte controls for the defining PE, caller-options provider,
generated module and validation-tool copy; fourteen rehashed index identity/flag
controls; actual provider omission with all declared hashes recomputed; stale
service fingerprints after a real provider edit; and three emitter bridge-selection
refusals. The twenty-three controls preserve their individual diagnostics and
restoration checks. Keep forty-nine parsed controls per output separate, including
receiver/registration/null policy, argument roles/ref kinds, exact targets and
malformed table rows. Fail before any managed invocation or published output.

The five actual native polymorphic roundtrips cover ASCII, accented text, U+2028,
a supplementary character and U+0085. Native canonical bytes/hashes equal
JavaScript; twenty stale-hash controls reject. The real callee control changes
only Token's constructor assignment to value + 1: direct Read/Write target IL is
unchanged but seven of fifteen native outcomes change. Whole-PE dependency hashing
changes both service and codec implementation fingerprints. This control establishes
why entry-body hashes alone are insufficient; it does not claim generated mutant
execution or complete support for every public polymorphic record.

Coordinator review independently repeats the native/Node/Chromium application
vector, native PE reader, parsed/protocol controls, native changed-callee outcomes
and final producer fingerprints. It audits saved bytes/restoration for all physical
controls without claiming a second execution of those twenty-three controls.
Later shared compiler or host-fact changes require a fresh affected publication;
the frozen private artifact is not relabeled as current by document edits.


## FS-R3-E07 effective-contract records and cache identity

Use the existing C10 0.3 service records. The retained binding has
SerializerOptions/RetainedConfiguration/DoNotCache/ExclusiveRegistration with
null Factory/MetadataType. The effective binding has SerializerOptions/
EffectiveTypeContract/CaptureAndReplay/FirstPublishedEntry, exact closed Sample
MetadataType and one nonnull DirectInstance factory returning CallbackSelection.
A factory result service type and the metadata type it resolves are distinct.

Admission follows Design full-stack-implementation §13.10: validate table shapes,
qualified unique registrations, both activation matrices, exact receiver reference,
closed type facts, defining module/method identity, zero-argument target and exact
result. The versioned cache key combines ContractId, effective RegistrationId and
MetadataType under the canonical UTF-16/ASCII writer. Compare both generated
Bridge constants to actual PE metadata; the legacy `type:Sample` key is a separate
entry. Hash the four participating PEs and actual compiler/host/provider closure;
the two produced wire documents are the only cycle exclusions. Hash nonnull
factory/receiver polymorphism with the same typed canonical root as transport.

Preserve the thirty-five semantic refusals with recomputed transport hashes in
each output and require diagnostics before managed calls. Separately run five
native public-record Unicode roundtrips and fifteen stale-hash refusals for
failure policy, Factory and MetadataType. A hash-valid bundle still needs native
PE association and executable admission. E07's zero transported codecs are not a
claim that arbitrary codec shapes can bypass validation. Existing declaration
versions, product states and implementation authorization remain unchanged.

## Fresh composed producer and publication closure

Design full-stack-implementation §13.11 and full-stack-validation-round3 §12
record actual E04–E07 composition. Keep the ordinary E04/E05 type-key domain;
use the reviewed scoped producer for all four E06/E07 modules. Require a layout
table from each selected module and merge by exact scoped closed key. Accept an
equivalent duplicate once; reject every conflicting field/layout fact and a
duplicate defining assembly. Retaining only the first module's table is invalid.
Reconstruct the six controls independently for E06's thirty occurrences/eleven
keys and E07's thirty occurrences/ten keys. These are finite fixture counts,
not a general maximum or a reason to omit additional required layouts.

Resolve every actual compiler/runtime/provider import before sealing the
implementation closure. A byte-identical text provider under an obsolete root
still invalidates the claimed composition. Reject that transitive selection,
then produce fresh native wire records and PE identities. Preserve previous
stages, original source/PE bytes and request expectations. The original public
record producer and reader must reproduce the new stage documents exactly.
No wire declaration or cache-key version changes for this composition.

All four bounded profiles now pass independent native, ordinary/optimized Node
and ordinary/optimized Chromium execution. E06/E07 also have independent fresh
imports and union/admission controls. E04 physical controls distinguish owner
execution from independent report/restored-hash audit; E06 also independently
checks saved mutant bytes. Future changes repeat
the affected gates; this acceptance does not cover arbitrary service lifetimes,
metadata families, asynchronous activation or product implementation.
