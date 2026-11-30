# ORM-PRECOMPILE-BUILD — automatic local precompilation and safe compiler inputs

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and gates

Implement the graph-pinned Design **0.4** build contract, ORM-C08 in
`compile-time-design.md` section 7, with ORM-C07 compiler plans,
`compile-time-sources.md`, `generation-integration.md` and the existing package
and CI ownership rules. This task makes a normal local `dotnet build` or
`dotnet publish` prepare a Fluent query before ordinary Csc compilation. It must
not require a user script, a preliminary application build, database access,
GitHub Actions, handwritten interceptors or a non-.NET toolchain.

Start after `ORM-FOUNDATION`. Acceptance requires `ORM-PRECOMPILE-FRONTEND`,
`ORM-PRECOMPILE-EMIT`, `ORM-GENERATOR` and `ORM-SCHEMA`. Use protocol-valid fixture
host responses to develop the MSBuild/file lifecycle immediately; final acceptance
uses the real compiler, schema emitter and generator. `ORM-PACKAGE` is not an
acceptance prerequisite: this task supplies build assets for that task to pack,
avoiding a package/build dependency cycle.

The eighth public package is `Korda.Orm.Precompile`; provider products automatically
install its matching build assets, so consumers need no direct reference. Its props/targets and private
`net11.0` host are build assets; it has no application `lib/` assembly. The seven
existing products remain. The lightweight task assembly does not load Roslyn,
SQL renderers, EF, providers or application assemblies into MSBuild. The host
references the same pure semantic implementations used by the application and
uses the existing renderer rather than an analyzer-specific SQL implementation.

## Source inheritance and file ownership

Read the fixed EF 11.0.0 source at
`9e685c7a52d1a344d133a3d370e458db97417b3f`: `EFCore.Tasks` props/targets,
`OptimizeDbContext`, `OperationTaskBase` and
`DbContextOperations.PrecompileQueries`. Inherit its separate process, guarded
build stages, owned generated-file inventory and final compilation mechanisms.
Do not copy its application-context startup, reflection execution, generation
properties or mandatory first application compilation. The exact source/reuse
classification and MIT attribution requirements are in `compile-time-sources.md`.

Use the selected SDK targets as the binding/build oracle:
`Microsoft.Common.CurrentVersion.targets.FindReferenceAssembliesForReferences`,
`Microsoft.Common.CurrentVersion.targets._GenerateCompileDependencyCache`,
`Microsoft.NET.GenerateGlobalUsings.targets`,
`Microsoft.NET.GenerateAssemblyInfo.targets`, and
`Roslyn/Microsoft.Managed.Core.targets.GenerateMSBuildEditorConfigFile*`.
Inspect `Roslyn/Microsoft.CSharp.Core.targets.CoreCompile` Inputs as well.
The compiler's actual references and generated analyzer configuration are not
approximated by searching the package cache.

| Owned path | Required contents |
| --- | --- |
| `src/Orm/Precompile.Build/PrepareSchemaInputs.cs` | Original schema metadata snapshot and early physical-generation ownership selection |
| `PrecompileTask.cs` | Validated inputs, request/response protocol, subprocess lifetime, source diagnostics and output item arrays |
| `ApplyCompileOutputs.cs` | Validate replacement ownership and return the exact replacement/addition item sets |
| `CompileStateStamp.cs` | Stable mode/input/final-item/schema ownership state and write-only-when-different compiler invalidation |
| `BuildRootLease.cs` | IBuildEngine4 Build-lifetime registration of an exclusive root file lease, exact invocation reuse and immediate conflict failure |
| `RetainedOutputInventory.cs` | Validated retained generations, current FileWrites tracking and explicit exclusive Clean |
| `buildTransitive/Korda.Orm.Precompile.props` | Supported defaults, private tool/task paths and compiler-visible schema metadata registration |
| `buildTransitive/Korda.Orm.Precompile.targets` | Ordered preparation, CoreCompile item replacement, design-time/Off behavior, clean and FileWrites |
| `src/Orm/Precompile.Build/Protocol/` source-linked protocol records/serializer | One BCL-only ORM-C08 versioned request/result/diagnostic manifest definition compiled into both task and host; no Roslyn, SQL model or renderer dependency |
| `src/Orm/Compiler/Program.cs` | Exact host entry, request loading, cancellation/exit-code dispatch |
| `Compiler/Hosting/CompilerHost.cs` | Schema, analysis, emission, rebinding and output orchestration through their owned components |
| `Hosting/ProcessCancellation.cs`, `BuildDiagnostics.cs` | Cancel/terminate propagation and source-located safe host diagnostics |
| `Compiler/Inputs/CompilationInputLoader.cs` | Actual source/reference/options to Roslyn compilation |
| `Inputs/ProfilesConfigurationReader.cs` | Strict version-1 KordaOrmProfilesFile/default-file parsing; immutable metadata passed to Frontend ProfileResolver |
| `Inputs/SemanticAssemblyVerifier.cs` | Pure implementation allowlist and separate reference/implementation verification |
| `Inputs/SchemaStage.cs` | Call the shared neutral SchemaSourceEmitter and add its declarations before analysis |
| `Compiler/IO/InputFingerprint.cs` | Canonical content/options/version fingerprint |
| `IO/GenerationDirectory.cs`, `ManifestStore.cs` | Temporary/immutable generations, atomic manifest handoff and owned-file validation |
| `IO/SourceInventory.cs`, `GenerationLock.cs` | Original Compile inventory and generation commit checks within the build-lifetime root lease; no concurrent SDK-output claim |
| `tests/Orm/Precompile/Build/` | Local consumers, fixture hosts, process/file failure cases, actual build/publish tests and `verify.py` |

Foundation creates both project files, the Roslyn-bearing ORM-C07 declarations in
`Compiler/Model`, and the separate BCL-only ORM-C08 declarations in
`Precompile.Build/Protocol`. This task implements the latter's serialization and
validation; the Compiler project source-links that exact protocol directory.
The lightweight task must not reference Compiler or source-link `Compiler/Model`.
Package owns `.nupkg` production, signing/publication policy and
distribution closure. Generator owns the neutral schema emission sources; link
that exact approved subset into the host and compile against its single real
SchemaModel definition. The compiler host must not reference Generators.dll,
whose analyzer-private linked model would introduce a second CLR model identity.

## Public settings and private process interface

Consume the exact public settings in ORM-C08. `KordaOrmPrecompileMode` is `Auto`,
`Require` or `Off`, default `Auto` through the normal provider product. Profile and
bounded-variant settings are the same contract inputs used by the frontend; do
not introduce a different build-only policy or duplicate default values.

`KordaOrmProfilesFile` and the exact version-1 JSON/configuration semantics are
fixed in Design section 6 as advanced inputs. Ordinary candidate discovery uses
verified schema/Session facts and private provider catalogues without a user file.
Explicit per-scope ProfileNames and four-family settings keep strict validation. Do not define another JSON envelope here. The task captures the configured
or default path, existence and content hash as an explicit compiler input. The
host reader rejects unknown/duplicate fields and invalid constant data with
ORMPC006; Frontend attaches the pure dialect rules and resolves active sites.
No-candidate builds and legitimate profile-unknown sites require no database
configuration; the latter retain their AOT source in Auto. Profile-only changes invalidate both host output and the
actual Csc/native artifact through the state stamp.

The private host invocation is a selected .NET host plus the packaged compiler DLL
at `tools/net11.0/any/Korda.Orm.Compiler.dll`, followed by exactly
`--request <absolute-path> --result <absolute-path>`. The task asset is
`tasks/net11.0/Korda.Orm.Precompile.Build.dll`; props/targets are in buildTransitive.
The compiler's deps/runtimeconfig and exact pure/Roslyn closure stay adjacent to
it, while MSBuild API assemblies are supplied by the MSBuild node rather than
privately loaded into the task. Construct the command using
`ProcessStartInfo.ArgumentList`, never a shell string. `Program` must validate the
accepted argument names, protocol version, input ownership and output root before
starting analysis. The task and host use the one linked ORM-C08 protocol source.
Implement Design section 7.5's exact outcomes and exit codes: Completed/0,
Rejected/1, Failed/2, invalid argv/64 and Cancelled/130. Parse trustworthy rejected
results to retain original diagnostics; mismatched exit/outcome or malformed
results are ORMPC019, stale request hash ORMPC018. Neither success logs nor a
zero process exit alone authorize item replacement.
Diagnostics carry the original logical path/span/code/severity from that protocol;
stdout is not parsed as an implicit list of generated C# filenames.

Return zero only after the complete output set and response are validated.
Nonzero exit, missing response, wrong request hash, canceled process or an error
diagnostic fails the enabled build before item replacement. A tool crash never
becomes Auto runtime fallback. Report the exact original source diagnostic when
available and a bounded host failure otherwise; do not dump environment variables,
connection strings or application data.

## Ordered MSBuild and host implementation

### 0. Acquire ownership before any shared build output

Implement Design section 7.4 exactly. `KordaOrmAcquireBuildLease` precedes
PrepareForBuild/BeforeClean/CoreClean/CoreCompile and is an explicit dependency
of output-mutating Korda targets. Non-design-time inner builds, including Off,
create one private InvocationId and reuse it throughout their stages. Require an
in-process IBuildEngine4 task; a TaskHost-local cache is not a proven substitute.
Register a versioned project/root/invocation key with Build lifetime and
allowEarlyCollection:false, holding `KordaOrm.Build.lock` through FileShare.None.
Check registration retention and dispose a losing newly created object. Never
release at the end of the compiler task or AfterBuild. A different same-root
invocation fails ORMPC018 immediately; unsupported host lifetime fails ORMPC001.

The SDK disposes the registered object at build completion, after pending
submissions, including Publish, finish. The lease object's Dispose only closes
its owned handle and is idempotent; it must not depend on a live task logger.
The persistent lock file is not a FileWrites item and is not removed by Clean.
Separate concurrent configurations need independent intermediate/output/publish
roots. A per-generation rename/commit lock does not serialize the SDK's complete
compilation and publication outputs. Explicit Clean follows the same ownership
rules and cannot run concurrently against a leased root.

### 1. Stage schema metadata before analyzer configuration

1. Add `KordaOrmPrepareSchemaInputs` before
   `GenerateMSBuildEditorConfigFileShouldRun`. Identify exactly the enabled Korda
   schema AdditionalFiles assigned to physical generation. Save their original
   generation metadata and input identity in private items. Capture the declared
   namespace-based SchemaId and the SHA-256 of the original bytes in SchemaInput.
   Recheck both in the independent host, validate with SchemaSnapshotCodec, and
   record its canonical fingerprint in the analyzed-schema result. Test a valid
   reformatted snapshot whose byte hash differs from its canonical fingerprint.
   Ordinary consumers do not need to supply precomputed metadata.
2. For a non-design-time enabled build, stage `KordaOrmGeneration=None` on those
   schema AdditionalFiles and forward it through the existing
   `CompilerVisibleItemMetadata` mechanism. Normal attributed DTO generation and
   final-consumer registrars remain enabled. `Off` and `DesignTimeBuild=true`
   leave the original metadata unchanged.
   In the enabled non-design-time case, redirect GeneratedMSBuildEditorConfigFile
   before ShouldRun to
   `$(IntermediateOutputPath)KordaOrm/Korda.Orm.Precompile.GeneratedMSBuildEditorConfig.editorconfig`.
   Record its previous path without deleting that file. Keep the rest of the
   SDK analyzer-config properties/items unchanged. The IDE/Off path stays at its
   ordinary location, so design-time metadata cannot overwrite the real build's
   staged None configuration.
3. Do not attach this action only before
   `GenerateMSBuildEditorConfigFile`: its dependency targets already run the Core
   collector. Do not wait until just before Csc to change the metadatum; the
   generated analyzer-config file would retain the previous value.
4. Fail an enabled build if the required compiler-visible metadata cannot be
   supplied. Do not continue with both physical schema and ordinary schema
   generation enabled. This produces ORMGEN009, rather than a valid compiler
   pipeline. Original schema options must still reach the host; passing only
   the staged `None` value would incorrectly suppress physical output too.

### 2. Obtain exactly the inputs that Csc will bind

5. Define `KordaOrmPrepareCompilation` with
   `BeforeTargets="_GenerateCompileDependencyCache;CoreCompile"`.
   Its explicit `DependsOnTargets` includes `KordaOrmPrepareSchemaInputs`,
   `FindReferenceAssembliesForReferences`, `GenerateGlobalUsings`,
   `GenerateAssemblyInfo` and `GenerateMSBuildEditorConfigFile`.
   `FindReferenceAssembliesForReferences` already depends on `ResolveReferences`.
   Do not assume a list of `AfterTargets` ensures all predecessors ran. The target
   must finish item replacement before the SDK records Compile-item identities;
   the CoreCompile entry covers invocations omitting the ordinary Compile chain.
   The SDK executes this target only once per build. Its lightweight Off branch
   still runs to update the compilation-state stamp.
6. Snapshot the original `@(Compile)` inputs before replacing items. Exclude only
   positively identified files owned by a previous Korda generation. Preserve
   user-linked source files and metadata; do not identify generated ownership
   merely by a `.g.cs` filename. Include generated global usings and assembly
   attributes supplied by the SDK.
7. Consume `@(ReferencePathWithRefAssemblies)` with assembly identity, aliases,
   `EmbedInteropTypes`, file hash and original-implementation mapping. This is
   the Csc reference set. Preserve language/define/nullable/checked/unsafe/output
   options, path maps, SourceLink inputs, analyzer configuration and relevant
   AdditionalFiles metadata from the actual evaluated project.
8. Separate compiler references from executable semantic implementations. Record
   a reference-DLL hash for binding and an implementation-DLL hash for the exact
   pure code used by both host and application. Map runtime implementations from
   resolved runtime/copy-local/project-reference assets. Do not execute a
   `.ref.dll` or require its bytes/MVID to equal the implementation DLL.
9. Validate the host's fixed pure implementation closure against those selected
   runtime implementations. A name/version match without an implementation hash
   does not establish equality. Missing mapping, unexpected semantic assembly or
   mixed implementation fails with ORM-C08's version diagnostic.
10. Compute the canonical input hash using source/reference/schema bytes and all
    semantic options/versions. A timestamp-only cache, `AssemblyVersion` alone or
    a path-only cache is forbidden. Keep source I/O paths distinct from mapped
    logical paths used in public generated names.

### 3. Run the isolated compiler host

11. Write the request atomically under the invocation's intermediate directory.
    The task references only MSBuild interfaces and the linked JSON protocol.
    Start the selected SDK's .NET host with the packaged compiler DLL and the
    exact argument list. The installed package uses prebuilt tooling, not an
    application executable ProjectReference.
12. Propagate task cancellation to the child process, wait for orderly exit and
    terminate only that owned process if it fails to stop. Capture bounded
    diagnostics and dispose process streams/handles. A second project/process
    must not be canceled by global process-name matching.
    Use the exact stdin `cancel\n` control line once, a five-second cooperative
    grace period, then Kill(entireProcessTree:true) only for the owned child still
    running. EOF is not a cancellation signal. Drain stdout/stderr continuously
    while retaining at most 1 MiB of each; manifests are the authoritative result.
    A cancellation observed before item application rejects even a racing exit 0.
13. The host loads compiler inputs through Roslyn metadata references. It never
    reflects over the application, invokes startup/constructors/getters, opens a
    database or imports a provider. Source-defined types use the shared portable
    CLR identity; metadata-only shared descriptors never query a runtime Type.
14. Validate schema snapshots with the real SchemaModel. Invoke the generator's
    neutral `SchemaSourceEmitter.Generate` using the saved original generation
    options. For requested mappings, bind the schema declarations in the target
    compilation, then pass the resolved neutral mapping context to the emitter.
    Add those declarations to the analysis compilation before query
    binding. Both pure declarations and schema-requested mapping/marker outputs
    follow the existing generation contract; no duplicate type definition is
    emitted by a separately implemented compiler schema writer.
    The emitter also supplies the exact CompiledSchemaAttribute assembly metadata
    from Design section 4.5. Physical ownership disables the ordinary generator
    for both declarations and attributes. Preserve original generation options;
    the staged None value must not suppress the host's metadata output.
15. Do not pre-run every analyzer/source generator. The normal DTO/registrar
    generator remains part of final Csc. The host requires only user declarations,
    references and the schema declarations it explicitly owns. A needed symbol
    available only from an unknown third-party generator receives the precise
    missing-input diagnostic; it must not be guessed from source spelling.
16. Invoke the frontend, then emitter/rewrite, then the required semantic rebind.
    Build owns orchestration only. Do not implement SQL binding, rendering or
    source-context decisions in the task/process plumbing. Collect the complete
    candidate coverage record and diagnostics even when some sites use the
    explicit compatible runtime route.
    Referenced schema discovery belongs to Frontend's CompiledSchemaReader, using
    the actual reference IAssemblySymbol and the versioned attribute protocol.
    Build does not load a referenced models assembly or add its original JSON as
    an artificial mandatory input. The input hash covers full reference bytes;
    collect the resulting assembly/reference/schema/member-map hashes in the
    output manifest's analyzed-schema inventory. This avoids a dependency on
    post-binding facts when constructing the request hash.

### 4. Commit a complete generation and apply it once

17. Generate into a unique temporary sibling directory below the configured
    intermediate root. Validate every response path, source map, checksum,
    classification and request hash before it becomes a Compile input. Reject
    `..`, absolute output escape, symlink escape, duplicate/case-colliding names,
    and collision with an original user source.
18. After successful analysis/emission/rebind, rename the completed directory to
    an immutable generation directory identified by the input hash. Atomically
    switch the small current-generation manifest. An immutable complete directory
    plus one pointer update avoids claiming that arbitrary multi-file writes are
    atomic.
19. Apply the **request-specific** verified result, not whichever current manifest
    another build may last have written. Recheck the captured source/reference
    hashes before applying. A concurrent input edit fails this invocation rather
    than applying a stale source rewrite.
20. Remove only original Compile items listed in the approved replacement map;
    add their intermediate replacement copies, physical schema files and emitted
    plan/helper files. Keep all unmodified source items and metadata. Do not
    compile both an original file and its replacement. Do not mutate the original
    source or leave generated code in a default source glob.
21. Preserve file encoding, source checksum/mapping and original compiler-bound
    caller information according to the emitter result. Revalidate that final
    analyzer configuration disables exactly the schema inputs physically
    produced by this invocation. Normal user DTO generation/registrar rooting
    remains active in the final compilation.
22. Before `_GenerateCompileDependencyCache`, write
    `$(IntermediateOutputPath)KordaOrmCompileState.cache` with write-only-when-
    different semantics. Its canonical ordered fields are mode, successful
    InputHash (`none` for Off), SHA-256 of ordered final Compile identities and
    relevant item metadata, and schema ownership (`physical` or `generator`).
    Register the path in `CustomAdditionalCompileInputs` and FileWrites. Off uses
    the original Compile set and performs no host execution. The ordinary SDK
    cache must observe the final item map, even on a host cache hit that preserves
    generated source write times. Do not touch all generated files to invalidate
    compilation. Then let the SDK's ordinary Csc and source generators execute.
    Native AOT remains
    the standard later publish stage. Do not override CoreCompile, alter the
    selected compiler path, intercept the native compiler, or introduce a
    persistent compiler daemon as part of this baseline.

### 5. Handle IDE, incremental and failure paths explicitly

23. For `DesignTimeBuild=true`, leave Compile/AdditionalFiles items unchanged.
    Build the host's analysis compilation with in-memory schema trees from the
    same emitter, without physical replacements or a native publication. Do not
    recursively load the same project through MSBuildWorkspace. Do not diagnose
    a schema type as missing merely because the normal IDE generator has not run.
    Request/diagnostic temporary files are invocation-specific and never update
    normal generation manifests, inventories, state stamps or staged configs.
24. For `Off`, preserve original source and normal schema generation. Remove no
    user-owned files and produce no claim that sites were compiled. Do not let a
    previous enabled build's replacement files remain in the current Compile set.
    Update the state stamp; disabling the host does not disable this incremental
    invalidation duty.
25. On an unchanged successful input, verify the manifest and output checksums,
    reuse the complete generation and preserve file write times. Missing or
    externally modified output invalidates reuse. Schema/profile/catalog changes,
    reference alias/hash changes and file deletion/rename are real invalidations.
    Verify Auto/Require-to-Off-to-enabled builds in the same obj/bin paths without
    Clean. The return to an existing immutable generation must compile its inputs
    even when all generated files predate the previous Off binary. A successful
    host invocation/publish is insufficient evidence; execute the binary with
    query-construction fault injection and inspect the actual Csc input list.
26. Separate output roots by actual project/configuration/TFM/RID identity. Respect
    custom `BaseIntermediateOutputPath` and `IntermediateOutputPath`; do not
    assume a fixed relative `obj/Debug/net11.0` path. Conflicting same-root build
    invocations fail under the build-lifetime lease; a commit lock alone is not a
    guarantee that later Csc/native stages can write concurrently.
27. On host failure/cancellation, leave original files untouched, remove only the
    failed invocation's temporary output and fail the current build. A previous
    successful manifest may remain for cleanup, but is never eligible to satisfy
    this failed changed input. Do not erase useful original diagnostics.
28. Retain previous complete immutable generations until explicit Clean. Maintain
    `KordaOrm/retained-generations.json` with the Design-defined generation,
    manifest/checksum and file inventory. `KordaOrmTrackRetainedOutputs` runs before
    `_CleanGetCurrentAndPriorFileWrites`, holds the same lease and adds all validated
    retained generation files plus inventory/manifests/stamp/existing private
    config to current FileWrites, including in Off. Otherwise SDK IncrementalClean
    would delete them as orphans during a successful normal build. Explicit Clean
    validates the inventory and deletes only those owned files/directories while
    retaining the persistent lock file/root. A corrupt owned generation can be
    quarantined under the lease before full regeneration; keep that quarantine
    until Clean. Never enumerate and delete arbitrary neighbors.

## Diagnostic assignment

Consume the exact ORM-C08 descriptors. Use ORMPC001 for incompatible protocol,
tool or shared implementation identity; ORMPC006 for invalid build policy or
required compiler-metadata configuration; ORMPC016 for unavailable generated
analysis input under its Auto/Require policy; ORMPC017 for a failed transformed
compilation; ORMPC018 for input/output checksum/path/ownership/staleness failures;
ORMPC019 for process failure, malformed response or cancellation; ORMPC023 for
invalid generated-source provenance/source-map identity; ORMPC024 for duplicate
physical/incremental schema ownership; and ORMPC025 for an internal invariant.
Preserve frontend/emitter source diagnostics unchanged. Do not wrap every failure
as an unrelated MSBuild exception and lose its original code/span.

## Mandatory fixtures

The maintained tests inspect actual Csc input items, generated analyzer config,
typed manifests and compiled behavior. Fixture subprocesses are used only for
targeted failure/lifecycle tests. The normal consumer cases must use the real
host and compiler.

| ID | Input/action | Required result |
| --- | --- | --- |
| PCB-01 | Fresh local build from ordinary Fluent/DTO source | Host runs automatically; original files unchanged; final Csc consumes complete replacements |
| PCB-02 | Schema exists only as AdditionalFile | Same neutral emitter produces declarations before host binding; no preliminary application build |
| PCB-03 | Physical schema plus final normal generator | Exactly one type/mapper declaration set; no ORMGEN009; user DTO/registrar generation still runs |
| PCB-04 | Inspect analyzer-config generation sequence | None metadata present before ShouldRun/Core collection, not applied afterward |
| PCB-05 | Schema original generation option enables rows/mappings | Host honors saved original option even though final AdditionalFile is staged None |
| PCB-06 | DesignTimeBuild with schema-only types | Host sees in-memory declarations; Compile/AdditionalFiles metadata and original files unchanged |
| PCB-07 | Require/Auto/Off and switching between modes | Exact diagnostic policy; Off retains no old rewritten Compile input |
| PCB-08 | Reference assembly differs from runtime implementation bytes | Valid separate identities accepted; host executes only verified implementation DLL |
| PCB-09 | Wrong semantic implementation version/hash or missing runtime mapping | Enabled build fails before analysis/output application |
| PCB-10 | Reference aliases, EmbedInteropTypes and user using aliases | Host and final compiler resolve the same exact symbols |
| PCB-11 | SDK generated global usings and assembly attributes | Available in analysis without duplicate final inclusion |
| PCB-12 | Third-party generator-only query/type symbol | Precise missing-input diagnostic; no arbitrary generator execution or false approval |
| PCB-13 | Identical successful build twice | Byte-identical outputs; unchanged write times; no unnecessary regeneration |
| PCB-14 | Change only runtime scalar expression, SQL shape unchanged | Call-site/evaluation output updates; SQL TemplateId stays equal where semantics remain equal |
| PCB-15 | Change schema/profile/catalog or reference content/alias | Actual dependent plans invalidate; stale SQL cannot be reused |
| PCB-16 | Rename/delete source, including a file with the last query | Old replacement removed; no dangling Compile item or duplicate declaration |
| PCB-17 | Delete/tamper generated file but preserve source timestamps | Checksum validation invalidates and regenerates, or fails safely |
| PCB-18 | Compile error or frontend/emitter error after a prior successful build | Current build fails; old generated SQL is not used |
| PCB-19 | Host exits nonzero, crashes, emits malformed/wrong-hash response or no response | Task fails before replacing Compile; bounded diagnostic |
| PCB-20 | Cancellation during schema/render/write/commit | Owned subprocess stops; no partial eligible output; unrelated process untouched |
| PCB-21 | Paths containing spaces and Unicode | Correct process arguments, source locations and outputs without shell quoting ambiguity |
| PCB-22 | Malicious/malformed output with traversal/symlink/collision | Rejected; no original or outside file changed |
| PCB-23 | Two configurations/TFMs/RIDs build concurrently | Independent roots; no response or generated source mixing |
| PCB-24 | Different overlapping build invocations target the same intermediate root | First holds its Build-lifetime lease through Csc/native Publish; second fails ORMPC018 before modifying shared Korda outputs; no claim of concurrent SDK writes |
| PCB-25 | Clean after success/failure with neighboring user file | Only validated tool-owned outputs removed; neighbor survives |
| PCB-26 | PathMap/SourceLink/CallerFilePath/CallerLineNumber/CallerArgumentExpression | Original compiler-observable values and diagnostics preserved |
| PCB-27 | No precompile package, only existing Core/Execution/provider | Existing runtime Fluent build still works; no required compiler closure |
| PCB-28 | Local Native AOT publish using an installed/local-feed package layout | No tool executable ProjectReference NETSDK1150 mismatch; ordinary publish completes |
| PCB-29 | Native real-database consumer with typed DTO and snapshots | Correct rows; fixed-query AST/render/layout/traversal counters zero; native dynamic-code support false |
| PCB-30 | Dependency closure inspection | Roslyn/MSBuild/EF/provider tooling absent from application runtime closure |
| PCB-31 | Build with required metadata generation intentionally disabled | Explicit protocol failure; no duplicate schema or false successful compile |
| PCB-32 | Changed file while host is running | Input hash mismatch stops application of an old transformation |
| PCB-33 | Auto-to-Off-to-Auto and Require-to-Off-to-Require publish in the same directories without Clean, final host cache hit | SDK dependency cache sees the final Compile map; enabled binary passes query-construction fault injection, Off binary uses the runtime path; no stale native binary |
| PCB-34 | Only mode/profile policy changes while generated SQL bytes remain equal | State stamp invalidates the actual Csc/native inputs; an unchanged repetition preserves all generated/stamp write times |
| PCB-35 | ProjectReference and packaged models consumed through .ref.dll, with no schema AdditionalFile in the final app | Assembly schema attributes survive reference emission; frontend resolves the exact generated model and compiles its query |
| PCB-36 | Physical/ordinary/CLI generation of the same schema and Unicode chunk boundary | One metadata owner; canonical payload/hash agrees across producers; no split surrogate or duplicate assembly attribute group |
| PCB-37 | Referenced model schema changes while source query remains unchanged | Reference-byte/schema/member-map identity invalidates the generation; old schema cannot satisfy the new input |
| PCB-38 | Same invocation passes acquire/compile/publish and Rebuild Clean/Build stages | Same registered lease reused; no early Dispose; exactly one release at build completion; another project cannot reuse its key |
| PCB-39 | Enabled/Off successful builds followed by SDK IncrementalClean, then explicit Clean | Old generation files remain tracked/current until exclusive Clean; lock file and neighboring user files survive |
| PCB-40 | Design-time and ordinary enabled analysis overlap | Normal staged None analyzer config and IDE original config use distinct paths; exactly one final physical schema owner |
| PCB-41 | Host fails/cancels after a lease is registered; next independent build follows completed cleanup | No partial eligible output; lease survives until normal MSBuild end and then releases; retry can acquire without deleting a lock file |
| PCB-42 | Explicit/default/missing profiles file with source-only and referenced schema inputs | Exact Design selection/inference/error policy and input path/hash recording; no provider discovery or business factory execution |
| PCB-43 | Edit only profile settings, selected names or version interval | Reanalysis uses the new pure rules/profile set and state stamp invalidates Csc/native output even if SQL text happens to match |
| PCB-44 | Malformed UTF-8/JSON, duplicate/unknown fields/names, or invalid complete settings | ORMPC006 before any successful output handoff; no silent defaults or partial profile set |
| PCB-45 | Schema ServerVersion uses approved two/three-component numeric token and optional separated suffix, or an unsupported series/spelling | Canonical whole-family interval/placeholder inference matches runtime default profile identity; no next-patch guess; unavailable inference ORMPC027, corrupt authoritative metadata ORMPC006/007 |
| PCB-46 | Empty defaultProfiles with every site explicitly selected, then one site loses its selection | First build valid; latter is Auto profile-unknown/Require error; no first-profile guess |
| PCB-47 | Exact private CLI flags, every exit/Outcome pair and malformed/mismatched responses | Only declared combinations accepted; source rejection retains original codes; stale hash ORMPC018 and protocol/process contradictions ORMPC019 |
| PCB-48 | Cooperative stdin cancellation, unresponsive child and exit-0 cancellation race | Five-second grace then owned-tree termination; no eligible partial/current output or unrelated process cancellation |

For PCB-29, the integration matrix adds PostgreSQL, MySQL and MariaDB to the
SQLite local proof. This packet's build acceptance cannot claim other OS/client
platform support from Linux alone. Schema initialization barriers are counted
separately; do not hide their effects or label once-only metadata creation as
per-invocation query AST work.

## Local validation and packaging handoff

Create the maintained `tests/Orm/Precompile/Build/verify.py` entry point with these
real operations in the future authorized product repository:

```bash
python3 tests/Orm/Precompile/Build/verify.py --suite protocol
python3 tests/Orm/Precompile/Build/verify.py --suite schema-staging
python3 tests/Orm/Precompile/Build/verify.py --suite incremental
python3 tests/Orm/Precompile/Build/verify.py --suite failures
python3 tests/Orm/Precompile/Build/verify.py --suite native --runtime linux-x64
```

The native suite creates a normal consumer with the local staged package layout,
then executes the equivalent public commands:

```bash
dotnet build tests/Orm/Precompile/Build/Consumer/Consumer.csproj -c Release
dotnet publish tests/Orm/Precompile/Build/Consumer/Consumer.csproj -c Release -r linux-x64 -p:PublishAot=true
```

Use repository toolchain/locked restore conventions and an explicitly configured
local test feed for fixture packages. Normal SDK restore is a dependency setup
step, not permission for the compiler host to access network or database services.
The host stage itself must succeed offline after dependencies are restored.
Package-specific native consumer setup must not add the compiler host as a normal
self-contained application executable reference. A development-only tool build
edge uses `ReferenceOutputAssembly=false` and the documented non-executable-tool
metadata; the installed package needs no such edge.

Hand ORM-PACKAGE the tested props/targets, private host/task dependency inventory,
exact source-linked protocol dependency and local consumer fixtures. Hand ORM-CI
the compiler/build path ownership and actual affected-consumer commands; keep
YAML limited to starting the existing dispatcher. Document CI does not run these
product/native tests.

Stop if current SDK/compiler inputs cannot be reproduced, shared implementation
identity cannot be established, schema staging duplicates output or a failure
can make stale SQL executable. Resolve the contract or staging defect rather
than disabling diagnostics. Acceptance requires all mandatory lifecycle fixtures,
the actual native consumer, a complete runtime dependency check and the paired
frontend/emitter/generator/schema integration. Record the real implementation
commit; do not publish packages, merge or modify another product direction.

## Fourth-round automatic product-package wiring

Add `Inputs/ProviderProfileCatalogReader.cs` to this owner. Read only registered
package-owned declarative profile assets supplied as explicit input items; hash
their content/cohort and pass the normalized neutral models to Frontend. Do not
load driver DLLs, scan a NuGet cache or invoke profile factories. Existing explicit
JSON parsing remains available and malformed explicit configuration still fails.

Common props/targets use an import guard and normalized-path/cohort deduplication.
Each provider publishes exact Generators/Precompile dependencies and a small
buildTransitive props item declaring its family, cohort and catalogue hash.
NuGet imports each tool's targets through the dependency closure; provider assets
must not manually Import the same targets. After all imports are present, the
common preparation target resolves those declared families to the Precompile
package's private catalogues and verifies their cohort/hash. The Generators target
adds its matching mapping analyzer explicitly once. Ordinary
NuGet analyzer assets do not by themselves prove correct transitive inclusion.
The mapper remains active in Off/design-time builds. Pure SQL-core consumers do
not acquire the database compiler/driver closure as a side effect. Package owns
final nupkg assembly; this task owns the build hooks and synthetic package fixtures.

Resolve dotnet from DOTNET_HOST_PATH and the selected SDK's established host
fallback. Do not assume an MSBuild property named DotNetHostPath exists or ask the
user to configure one. Use ArgumentList in the production task. Local probe Exec
commands are not the production process-launch contract.

Record every miss reason and candidate/replay identity in existing manifests.
Mode/profile/catalogue/consumer-reference changes invalidate the same state stamp,
including Auto→Off→Auto in one obj/bin directory. A corrupted host result or
rewritten C# error fails even under Auto; clearing an output and building original
source after that failure is forbidden. Restoring the original input is allowed
only for a normal analysis miss established before committing generated output.

Add PCB-49..55: one provider-only direct package reference; project-reference
transitive consumer; two provider packages with one host/analyzer; no profile file;
Off still generates DTO/Raw binders; missing host/cohort mismatch; and DOTNET_HOST_PATH
resolution with no custom consumer property. Run ordinary build and actual native
publish/run for the first/second/fifth cases using the existing verifier, without
manual precompile commands or Interceptor features. The final package task repeats
these against exact production nupkgs; it is not a start dependency.
