# JS-WIRE-MODEL — Extract a canonical Code First contract before consumer compilation

Status: `planned_candidate`; product implementation is **not authorized**.

Design: [IzuSharp/Korda-Design at 35a2f96fd5d0f567671989b9daf4d0eb426846ad](https://github.com/IzuSharp/Korda-Design/tree/35a2f96fd5d0f567671989b9daf4d0eb426846ad/docs/korda-react), contracts JS-C10, JS-C12, JS-C15 version 0.1.0.
Read [execution-protocol.md](../execution-protocol.md) and the graph before work.

## Goal and frozen inputs

Implement the frozen WireContractBundle model and exact C# contract extraction, including serializer metadata agreement and acyclic generator staging. Source-generated DTOs are real referenced contract types before consumers/context generation begins.

Read full-stack.md sections 2–6 and toolchain.md generation targets. Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`: JsonSourceGenerator.Roslyn4.0.cs Initialize/SourceGenerationSpec, JsonSchemaExporter MapJsonSchemaCore and JsonSourceGenerator.Parser TryGetDeserializationConstructor/ParseConstructorParameters/ParsePropertyInitializers (FS-S04/05/12). ASP.NET `1def4cdc07dc10fc267136060e3ef5c1a96d4a99`: OpenApiSchemaService/CreateSchema (FS-S01). Reuse semantic/equatable model ideas and official metadata validation; do not copy arbitrary OpenAPI-to-number mappings.

## Dependencies and file ownership

Start: JS-FOUNDATION. Final acceptance: JS-FRONTEND .
Build the normal Contracts unit first, then extract from its frozen bound/reference artifacts. This module writes generated context/client descriptors but does not assume a same-pass generator can inspect another's fresh source. JS-BUILD later invokes the explicit stages. Extraction fixtures can start against the seeded symbol adapter.

| Files | Responsibility |
| --- | --- |
| `Korda.Contracts/{HttpContract,Operation,WireContract,Codec}.cs` | User metadata attributes and explicit contract policies |
| `Compiler/Model/{WireContractBundle,WireType,WireOperation,WireResponseDescriptor,ConstructionPlan}.cs` | One canonical recursive graph, managed construction plan and operation schema |
| `Extraction/{ContractRoots,TypeTraversal,SerializerPolicy,ConstructionPolicy,OperationParser}.cs` | Exact symbol roots, interning, effective creator/member schedules, attributes and routes |
| `Validation/{WireValidator,CompatibilityComparer,MetadataAgreement}.cs` | Shape/cycle/schema/version checks and JsonTypeInfo oracle agreement |
| `Fixtures/wire-model/` | Source-generated DTO, recursive/generic/invalid contract cases |

## Concrete implementation

1. Consume an immutable Contracts build snapshot with exact assemblies, generated-source identities and policy hashes. Resolve roots by full symbol identity.
2. Intern named/constructed WireType IDs before recursive traversal; reject an open type parameter in a published operation without a declared specialization.
3. Record JSON name, read/write requiredness, null policy, ignore/default and codec independently. Freeze creator SymbolReference, constructed managed type, effective constructor slots, synthetic required-member initializers, optional init accessors, callbacks and missing actions. Attribute/naming/converter/Populate/reference processing is an explicit verified-policy registry; do not infer every init member is a constructor slot.
4. Parse route tokens and parameter sources in declaration order. Enforce unique operation IDs/method-route pairs and one ordinary JSON body; CancellationToken is transport metadata.
5. Canonicalize semantic fields for hashes, keeping diagnostic origins separate. Include creator/accessor/callback identities, initializer order, duplicate/required phases, serializer exception policy and BufferedSynchronous versus StreamingContinuation. Store canonical cross-module references, never unscoped MethodId/TypeId. Emit WireResponseDescriptor schema records, never a runtime HttpResponse object.
6. Generate consumer context/client input descriptors before final compilation. Reject a contract project depending on its own generated consumer as a cycle.
7. Compare the completed model against real source-generated JsonTypeInfo in conformance tests and optional OpenAPI export. Do not run server startup for ordinary extraction.

## Diagnostics and negative behavior

Implement KJSWIRE0001–0005 with member/operation origin and dependency path. Reject unknown converters, conflicting wire names, unsupported polymorphism, cyclic values without reference policy and schema-breaking changes without versioning. Do not emit an unconstrained object/any fallback.

## Validation and expected results

Positive: the ten-kind invoice fixture, required string, optional-null note, recursive lists, a closed generic DTO and generated DTO metadata. Negative: duplicate route, invalid path token, two bodies, open generic, arbitrary converter, callback outside the verified serializer policy and missing generator stage. Verify position-only edits preserve semantic hash while changing diagnostic locations. Compile real context output and compare official metadata; the same-pass generator false/explicit-stage true control must stay visible.

Turn FS-E08's eight DTO plans into actual extractor fixtures: parameterless and
JsonConstructor selection, optional argument 41, ordinary initializer defaults,
required synthetic init/set slots, positional records, callbacks and exact member
references. Inspect official generated metadata and compare plan schedules.
Changing read mode or creator order changes the semantic hash; changing only a
source location does not. Never execute a user constructor/getter to extract a plan.

Future product acceptance command (not a command executed by this document PR):

```bash
node tests/JavaScript/Conformance/run.mjs --suite wire-model --configuration Release --require-generated
```

Traverse each interned type once per policy/context; test a diamond and recursive graph to detect exponential expansion. Position-only edits must not regenerate unchanged codec models. No runtime schema graph is bundled solely because extraction used one.

## Delivery and coordination

Deliver attributes, immutable model, extractor, compatibility checker and fixtures. JS-WIRE-CODECS/CLIENT/SERVER consume this one model. This task does not own HTTP transport, arbitrary serializer implementation or a running application.

Keep fixtures/source under owned product paths only after separate implementation
authorization. No public publish, deployment, main push or merge is implied by this
packet. Foundation's seeded declarations transfer to this owner at acceptance;
use the actual frozen types for doubles, never create a parallel contract model.
