# JS-WIRE-MODEL — Extract a canonical Code First contract before consumer compilation

Design baseline: [fab0c08380be94091e79ab0c914eb50e0591140b](https://github.com/IzuSharp/Korda-Design/tree/fab0c08380be94091e79ab0c914eb50e0591140b/docs/korda-react), candidate contracts 0.3.0.

Status: `planned_candidate`; product implementation is **not authorized**.
Platform: Linux only. Design revision: 0.3 candidate; the final immutable Design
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
controls; the complete rebuilt declaration corpus is 806 types / 116 checks.

```bash
node tests/JavaScript/Conformance/run.mjs --suite wire-model --configuration Release --require-generated
```

Traverse each interned type once per policy/context, including diamonds/cycles.
Retain no provider Compilation/JsonTypeInfo/delegate in the owned cross-module
artifact or browser bundle.

## Delivery

Deliver the one declaration unit, authoring attributes, extractor/validator and
metadata agreement fixtures. Materialization and Codecs consume this model;
transport, endpoint registration and actual reader/writer algorithms have other
owners. No duplicate Model directory redefines canonical C10 records.
