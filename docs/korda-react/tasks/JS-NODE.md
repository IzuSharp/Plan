# JS-NODE — Typed Node host and extension boundary

Status: `planned_candidate`; implementation authorization: `not_authorized`.
Boundary ownership: JS-FOUNDATION seeds the frozen records/interfaces once in
their final directories, without behavioral implementations, then transfers those
files to this module owner. Consume those real shared types; do not create a
second private BindingGraph/NativeCallPlan/protocol copy. Later shared changes
require coordinated contract review, not concurrent edits by multiple owners.
Design revision: `8fae54066710a2a0c95c644740b014b80e96d718`; JS-C09 v0.2.0,
`docs/korda-react/interop-bindings.md` and `typescript-sources.md`.


The complete 0.4.0 declaration candidate units in Design `public-contracts.md` and
`public-contracts-ecosystem.md` supersede abbreviated first-round records. Shared
immutable models live in `Korda.JavaScript.Contracts`; provider algorithms and
React authoring facades remain separate. All execution/host acceptance is Linux.

## Dependencies and ownership

Start dependency: JS-FOUNDATION. Acceptance dependencies: JS-BINDING-GENERATOR,
JS-INTEROP and JS-ITERATORS. Frozen declarations/native-call fixtures permit
parallel work; final acceptance must consume actual generator, interop and
iterator implementations, including early disposal of native async streams.
Consume the HostContracts declaration unit owned by JS-DOM; do not maintain a
second host enum/profile model. Own `src/JavaScript/Korda.JavaScript.Node/{Bindings,Profiles,Adapters,Metadata}/`,
`packages/javascript/node-bindings/`, `tests/JavaScript/Node/` and
`tests/JavaScript/Conformance/Fixtures/node/`. Do not edit the shared runner,
browser package, C# File BCL implementation or React server rendering package.

## Exact source/package inputs

Node 24.22.3 source commit `e63cab040c09d43ceef8cb35508c40044614e906`:
`lib/internal/fs/promises.js` (Promise fs and abort checks), `lib/events.js`
(`EventEmitter.emit`, listener dispatch/removal), `lib/buffer.js`
(`Buffer.prototype.subarray`) and versioned API docs. Node is MIT with bundled
third-party notices; the public runtime remains upstream rather than copied.

Use `@types/node@24.19.4` as the independently pinned declaration input; its
package integrity is
`sha512-s04odlR3ksJrLu7QLi+pddkWLD0RmSbcP9KuWn2/ozQKAp/YgwBC/6x9kJj8yAzZnGPfxePm7zm7nysVPCRagw==`.
The lockfile is authoritative. File SHA-256 values observed:
`fs/promises.d.ts` = `1e7e5eaeb0526d12e8bc859e537c65779e673d4beb94615da7f062a8bce2fd96`;
`events.d.ts` = `1049c567c0a6244b69738cdd83edce170b8d5ca941817cf185f7f55c28b3feb0`;
`buffer.d.ts` = `01b30c21189d840c5133bd8d250d70c9e8f389884b00e66b093579b49a7cfd4c`.
Do not fabricate a DefinitelyTyped commit from the package version. Check its MIT
license and declaration/runtime coverage differences.

Kotlin Wrappers `8b01510fcad3e6dc985fdc759f5f52e3a9ca3f40` / 2026.11.5,
Apache-2.0: `kotlin-node/karakum/src/jsMain/kotlin/wrappersgenerator/node/main.kt`
and its `convertConflictingEntityNames`/`convertOmittedTypeAlias` plugins. Adapt
documented library corrections using actual symbol identities; don't silently
copy unresolved Any output.

## Implementation and native lifecycle

1. Define the Node profile, exact runtime/declaration versions and module conditions.
   Generate `node:` builtin module bindings plus required global types without
   exposing them in BrowserMain/worker profiles.
2. Preserve filesystem path/URL/Buffer input alternatives, options, overloads,
   encoding-dependent results, handles and AbortSignal. Generate typed option
   objects with required/optional distinctions; Promise results use JS-C06.
3. Preserve Buffer's shared-view/copy distinction, typed-array offsets and lengths.
   Do not map all byte operations to copied C# arrays. Any array adapter declares
   ownership, bounds, mutation and cost explicitly.
4. Bind events with their actual receiver and listener identity. A saved function
   and method-group adapter must remove the original native listener; subscription
   disposal owns roots. Model error-first callbacks distinctly from Promise APIs.
5. Bind streams/async iteration/backpressure and disposal/cancellation. Bind HTTP,
   URL, process, crypto, worker threads and native-add-on loading as separately
   inventoried families; do not assume all are available in browser/shared code.
6. Resolve ESM/CommonJS/conditional exports through the package/interop contracts.
   Preserve lazy import semantics and package side effects. Validate peer/runtime
   requirements before publishing the host package.
7. Keep native add-ons as explicit Node deployment dependencies, with platform/ABI
   metadata. They are not converted to browser JS or accepted as an arbitrary
   .NET P/Invoke implementation. Shared code uses the target profile's host split.

## Mandatory fixtures

| Input | Required result |
| --- | --- |
| UTF-8 write/read in an isolated temp directory | Exact content; handles closed; directory removed after test |
| Read with already-aborted signal and in-flight abort | Declared AbortError/code/cancellation mapping, no ignored cancellation or late success masquerading as cancel |
| EventEmitter callback reading this and removed by same handle | Native emitter identity; one original event and none after removal |
| Buffer subarray then mutation; explicit copy then mutation | View shares original storage; copy doesn't |
| Async Readable consumption and early break | Ordered values; disposal/backpressure resources cleaned once |
| Encoding-dependent string/Buffer result overload | Correct generated C# return type; incompatible assignment rejected |
| Real Radix import/require conditions | Correct `.d.mts`/`.d.ts` inputs and corresponding runtime module behavior |
| Browser target references Node binding transitively | KJSH10xx, precise path, no successful browser artifact |
| Missing native add-on/incorrect ABI | Explicit load/deployment diagnostic, never a false portability claim |
| 10,000 event and file-handle lifecycle repetitions | Zero live owned handles/listeners after cleanup; no growing strong adapter registry |

## Connected compiler baseline

R2-N15 supplies four actual C# consumer scenarios in two variants: EventEmitter
on/off identity, shared prototype functions with stable per-receiver views,
async UTF-8 file/path/byte-count results, and ENOENT reaching a C# catch. Rebuild
these through the canonical graph and real modules. The browser's four Node-builtin
resolution errors are a host-negative control, not the product KJSH diagnostic.
The packet's abort, Buffer aliasing, stream/iterator, process and worker obligations
still require their own compiled acceptance; these four cases do not close them.

## Commands and measurable gate

Implement/run:

```bash
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/Node/Korda.JavaScript.Node.Tests.csproj -c Release
node tests/JavaScript/Conformance/run.mjs --suite node --configuration Release --require-generated
```

Fixtures distinguish native oracle, declaration-only and actual generated-C# lanes.
No handwritten JS can satisfy a generated lane. NPM-E16 provides the small native
oracle baseline; product acceptance requires real compiled calls and generated
declarations. Run on the selected supported Node versions on Linux and state
which native extensions/platform cases remain objectively unexecuted.

Direct compatible builtin calls add no wrapper allocation. Shared Buffer views
do not copy bytes; an explicitly requested copy copies exactly the intended range.
Track adapter/helper allocations, listener/handle ownership, stream buffering and
warm call latency versus direct Node. Resource exhaustion yields typed errors
with cleanup. Return exact versions, packages, tested capabilities and deployment
requirements with the implementation review; don't extend browser claims from a
passing Node process.

## Third-round real Node worker boundary

Design R3-N05 executes generated C# in Node main and real worker_threads Workers
for both output variants, independently of the Chromium/DedicatedWorker pair.
Node workers retain process availability; browser workers do not. Reproduce DTO
message-copy isolation, transfer-list ArrayBuffer detachment, generated byte
mutation and explicitly shared Int32 Atomics. Reject the actual Task-containing
managed envelope as a native DataCloneError counterexample. These operations are
not arbitrary shared managed references, a distributed GC or a full .NET memory
model. Keep their ownership contracts and host capability metadata distinct.
Static root/profile admission is a bounded control, not complete product linking,
all process/worker APIs or native-add-on coverage. Terminate workers and retain
current compiler/binding/artifact provenance for each host run.
