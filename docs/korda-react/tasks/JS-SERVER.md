# JS-SERVER — Generate optional ASP.NET and Native AOT contract adapters

Design baseline: [d48d1b88375e2018b77c16e8fd896f5fe0670c5a](https://github.com/IzuSharp/Korda-Design/tree/d48d1b88375e2018b77c16e8fd896f5fe0670c5a/docs/korda-react), candidate contracts 0.4.0.

Status: `planned_candidate`; product implementation is **not authorized**.

Design revision: 0.4 candidate; use the final immutable `design.commit` in the implementation graph and the complete public-contracts declaration units.
Read [execution-protocol.md](../execution-protocol.md) and the graph before work.

## Goal and frozen inputs

Provide a normal optional .NET server adapter for canonical contracts, with source-generated serialization and Native AOT support. It must remain independent of the JS compiler core and React.

ASP.NET Core 11.0.0 `1def4cdc07dc10fc267136060e3ef5c1a96d4a99`: RequestDelegateGenerator.Initialize/TransformEndpoint/GeneratorSteps, OpenApiDocumentService.GetOpenApiDocumentAsync and GenerateOpenApiDocuments targets (FS-S01–03). Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`: STJ source generation and JsonSchemaExporter. FS-E02 is actual managed/native evidence, including an RDG overload failure corrected with an explicit result-returning endpoint.

## Dependencies and file ownership

Start: JS-FOUNDATION. Final acceptance: JS-WIRE-MODEL, JS-WIRE-CODECS.
Server code generation can start from frozen WireContractBundle and .NET implementations. Final acceptance compares its effective JsonTypeInfo and wire bytes with real JS codecs. It does not depend on JS-CLIENT to unit-test registration, avoiding a circular generator relationship.

| Files | Responsibility |
| --- | --- |
| `Korda.AspNetCore/{EndpointExtensions,ContractOptions,CodecRegistry}.cs` | Explicit Map... entrypoints, policy and official serializer integration |
| `Korda.AspNetCore.Generator/{EndpointWriter,SerializerRegistrationWriter,MetadataWriter}.cs` | Typed endpoint source, registration of the codec-owned context and optional OpenAPI metadata |
| `Fixtures/server/Managed/`, `NativeAot/` | Same service source, contexts and contract input with two host modes |
| `Fixtures/server/Contracts/` | Referenced normal contract unit, including a generator-produced DTO |

## Concrete implementation

1. Consume the built Contracts unit's frozen wire manifest. Invoke the JS-WIRE-CODECS CSharpContext writer once for context declarations; emit endpoint and serializer-registration source before final server CoreCompile/STJ generation. This task does not implement a second context/codec policy writer.
2. Generate typed handlers whose route/body/cancellation contracts match the operation schema. For default JSON input, accept the request/body transport, buffer bounded bytes, then call source-generated Deserialize over full span/input explicitly; do not let automatic Stream/DeserializeAsync binding silently change DTO construction timing. Use explicit result-returning signatures to avoid the observed RequestDelegate/Task overload ambiguity.
3. Register official Metadata-mode source-generated JsonTypeInfo and explicit exact numeric/enum/date codecs; disable reflection fallback in the acceptance fixture. Preserve the matching serializer behavior/mode hash; a SerializeHandler fast path cannot silently replace it.
4. Map declared problems/status/content types and stream endpoints with normal response disposal/cancellation. Pass the real server request token to the implementation.
5. Attach normal authorization/validation/endpoint metadata; do not generate a bypass or place credentials into contracts. User implementation owns business and database calls.
6. Export optional OpenAPI from the canonical model/official metadata. If using ASP.NET build-time discovery, document that startup runs; ordinary contract extraction must not require it.
7. Publish a Linux native fixture with the actual SDK toolchain and execute it. Generated files and native binaries are test outputs, not document-repository artifacts.

## Diagnostics and negative behavior

Reject unknown serializer conversions, endpoint collisions, incompatible method signatures and missing native serialization metadata before publish. Treat AOT/link warnings relevant to the generated path as failures. A missing native toolchain is environment_blocked, never a managed-only pass labeled Native AOT.

## Validation and expected results

Build and execute the same invoice GET/echo/404/slow/NDJSON service in managed and Native AOT modes. Verify source-generated context includes the DTO emitted by the separate Contracts generator. Compare schemas and exact wire bytes; assert cancellation reaches implementation and early stream close cleans up. Negative tests cover invalid body, null/required failures, route ambiguity, missing codec and generated-client dependency cycle.

Also test actual observable DTO constructor/init/callback and duplicate/required
failure order against the JS codec. The default server handler must use the same
BufferedSynchronous materialization profile; synchronous Deserialize(Stream) is
also continuation in the inspected Runtime. An explicitly selected continuation
adapter gets separate chunked/cancellation/timing cases. Verify matching limits
and normal HTTP 400 handling for JSON failures without changing unrelated user
exception behavior.

Future product acceptance command (not a command executed by this document PR):

```bash
node tests/JavaScript/Conformance/run.mjs --suite server --configuration Release --require-generated
```

Measure startup, native binary size and endpoint allocations as attributable server figures, separately from client/compiler overhead. Do not promise the 10,734,224-byte research fixture size as a package budget. Generated adapters must not add per-call reflection, dynamic invocation or whole-assembly scanning.

## Round-two contract agreement

The same exact ConstructionPlan and independent SerializationPlan behavior hashes
must agree with the official .NET Metadata context, including field/getter order,
ignore/ShouldSerialize, nullable getter policy and callbacks. Read and write
agreement are separate assertions. The source-generated context is emitted by
JS-WIRE-CODECS; server integration never clones that generator or C10 records.

Retain Linux managed and Native AOT as distinct actual execution lanes. Current
research generated codecs do not substitute for the native-server oracle. Verify
an explicitly selected continuation endpoint using the matching serializer mode
and cancellation lifecycle without changing the buffered default implicitly.

## Delivery and coordination

Deliver optional adapter/generator and managed/native fixtures. Normal server middleware and application data layer remain outside the compiler. Product publication/deployment and changes to existing Korda server code are not authorized by this plan.

Keep fixtures/source under owned product paths only after separate implementation
authorization. No public publish, deployment, main push or merge is implied by this
packet. Foundation's seeded declarations transfer to this owner at acceptance;
use the actual frozen types for doubles, never create a parallel contract model.
