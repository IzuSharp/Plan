# JS-CLOSURES-DELEGATES — preserve synthesized captures and delegate identity

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependency boundary

Implement the proposed 0.4.0 declaration contracts from Design `becba34ecf8c7d369d65f2c0dcfabca9a819fc22`.
`public-contracts-core.md`, `public-contracts-backend.md`,
`compiler-frontend.md`, `language-implementation.md`, `runtime-semantics.md`
and `language-validation-round2.md` define the shared data and experimental limits.
Contracts: JS-C02, JS-C03, JS-C05, JS-C06, JS-C13. Linux is the only build-host scope.

Start dependency: **JS-FOUNDATION**. Foundation seeds the actual declaration
assembly, project registrations and fixture protocols; it implements no domain
algorithm. Work may begin using those real interfaces and independently verified
frozen inputs. No duplicate BoundModule/TypeId/runtime ABI is permitted.
Acceptance dependencies: **JS-STATIC-IL-IMPORT, JS-TYPE-DISPATCH, JS-LOCATIONS, JS-EXCEPTIONS, JS-VALIDATION**. Acceptance consumes their actual
modules. A mock run cannot establish generated C# language coverage.

Roslyn owns C# capture synthesis in the selected main route. This packet owns
its preservation/optimization and the delegate runtime. Interop owns conversion
and host subscription release, using these exact handles and the shared EH API.

## Exclusive files

- `src/JavaScript/Korda.JavaScript.Lowering/Closures/**`
- `packages/javascript/runtime/delegates/**`
- `tests/JavaScript/ClosuresDelegates/**`
- `tests/JavaScript/Conformance/Fixtures/closures-delegates/**`

The shared contract declaration files retain their separately named original
owners. This packet does not edit project/solution registration, another domain's
algorithms, graph, conformance runner or registry. JS-INTEGRATION owns final joins.

## Mature source and adaptation

Roslyn 1324e1d3 ClosureConversion and emitted display-class/local-function
bodies provide the actual capture synthesis. Runtime deae2e32
`src/coreclr/System.Private.CoreLib/src/System/Delegate.CoreCLR.cs` Equals,
CombineImpl, RemoveImpl and invocation wrappers establish nominal delegate type,
closed method context, target identity and last matching subsequence removal.
Preserve MIT notices; reuse the algorithms without CLR pointer assumptions.

## Concrete algorithm and handoff

1. Import actual emitted capture classes/fields and lifted method bodies. Preserve
   distinct foreach capture instances, shared for-loop cells, captured this and
   struct receiver copies. Reconstruct capture provenance for diagnostics and
   escape analysis; do not run a second independent full lambda synthesizer.
2. Resolve ldftn with its closed type/method context. Resolve ldvirtftn against the
   actual receiver at delegate creation, null-check then retain the selected
   method handle. Subsequent invocation must not call the base definition merely
   because that was the operand's open symbol.
3. Delegate identity includes nominal delegate type, invocation kind, target
   reference, exact method and closed generic context. Native callback handles
   are explicit C06 representations; arbitrary JS functions are not implicitly
   assignable to ordinary managed delegate types.
4. Invoke lists in order, stop on the first exception, return the last result and
   preserve ref/out shared locations. Combine requires matching nominal types;
   Remove scans backward for the last equal subsequence and returns the original
   delegate when nothing matches, including observable ReferenceEquals behavior.
5. Field-like events use the actual synthesized CompareExchange loop. Implement its
   managed reference CompareExchange with the selected single-agent model; do not
   claim shared-worker atomics. Custom event bodies remain ordinary generated code.
6. Cache noncapturing delegates only when identity permits. C06 stable callback
   conversion caches by delegate plus conversion contract, installs foreign-entry
   barriers, and releases subscriptions through the owning lifetime protocol.

## Required positive, negative and combination fixtures

| Input / operation | Required result / observation |
| --- | --- |
| Base-typed receiver converted to a virtual Func<int> | Invokes derived method; equivalent derived method-group delegate compares equal |
| Same generic method instantiated with int versus string | Delegates compare unequal; equal closed instantiations compare equal |
| Remove an unequal generic delegate | Original delegate object returned unchanged |
| For and foreach captures of 0..2 | 3,3,3 versus 0,1,2 |
| Field event add twice/fire/remove once/fire | Counter3, correct generated event CAS loop |
| Combine two different delegate declarations with same signature | ArgumentException; signature similarity is insufficient |
| First multicast callback throws inside caller filter/finally | Remaining callbacks do not run; shared managed EH ordering retained |

Each generated case records original source, .NET control, compiler/profile/body
hashes, canonical IR verification, emitted output and actual runtime/provider
closure. Preserve failure observations before repair. Record method/member IDs
and scenario IDs separately from input permutations, variants and assertion count.
The component lane may validate an owned artifact; only the generated lane may
claim C# -> IR -> JS behavior. Negative input must produce a structured diagnostic
at the responsible boundary, not an unexpected host exception.

Future commands:

```sh
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/ClosuresDelegates/ClosuresDelegates.Tests.csproj -c Release --disable-build-servers
node tests/JavaScript/Conformance/run.mjs --suite closures-delegates --configuration Release --require-generated
```

These are implementation acceptance commands, not a claim the product projects
already exist. Use the named pinned upstream tests and add the adversarial
combinations below; do not substitute only the research happy-path examples.

## Costs and completion gate

Noncapturing methods allocate no capture cell; closure allocation is attributable
to actual captures. Lists may share immutable storage, but mutation/removal cannot
change older delegate values. Bound callback caches release with lifetime owners.
Benchmark invocation and list operations against a same-semantics baseline; track
captured roots and allocation count, with a reviewed15% regression limit.

Completion requires source/license mapping, exact implemented symbols/shapes,
actual command results, unresolved branch/member inventory and independent peer
review. Research experiments do not authorize product implementation. Any real
platform constraint requires a precise failing operation plus tested alternate
routes; difficulty is not evidence of impossibility.

## Fourth-round typed original-package subscription evidence

Design `runtime-native-subscription-round4.md` records the current finite research route.
The current actual route supports static noncapturing C# listener bodies and a
nominal view of the original native returned release function. Cache adapters by
the declared callback contract and complete admitted invocation identity; retain
each subscription's managed delegate and actual native adapter until its exact
returned off succeeds. Two independent subscriptions release separately; the same
managed delegate object subscribed twice preserves original Set behavior. These
observations do not prove separate equivalent delegate objects, capturing/instance
targets, forced GC, leaks, arbitrary closures or async lifetime semantics.

This adds bounded research evidence and required implementation behavior; task
status and product implementation authorization remain unchanged.

## Fourth-round generated callback-fault evidence

Design `runtime-native-callback-faults-round4.md` records the new finite execution evidence.
A failing generated callback retains its subscription's managed delegate and
native adapter until that handle's real off succeeds. Repeated failure, recovery
without re-registration, independent sibling continuation and generated release
inside host finally all execute. Per-handle bookkeeping is compared after each
elementary action. Captures, instance targets, reentrancy, async lifetimes, forced
GC and global leak claims remain separate obligations.

This adds research evidence and implementation obligations only. Task status and
product implementation authorization remain unchanged.

## Fourth-round native-input failure evidence

Design `runtime-native-input-failures-round4.md` records the new finite execution evidence.
A rejected callback argument leaves the original subscription alive without
executing its managed body. Successful later conversion enters that same body;
only successful original off releases its own retained roots. Keep entry-attempt,
body-call, handle and helper counts distinct. These observations establish neither
weak-view collection nor general captured-closure lifetime.

This adds research evidence and implementation obligations only. Task status and
product implementation authorization remain unchanged.

## Fourth-round associated native error composition

Design `runtime-associated-native-errors-round4.md` records this finite connected evidence.
Retain actual generated callback and returned-callable identity through the declared native lifetime contract. In A01/A02 the strong FirstWrapper field makes export/reimport identity meaningful without a WeakRef collection assumption. Every schedule calls original off exactly once, clears only its own successful subscription roots, and leaves no pending execution state. Host probes cannot replace generated Observe, and explicit bookkeeping is not a leak or GC-timing proof.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round generic lifetime import boundary

Design `runtime-generic-lifetime-round4.md` records this staged input and Producer evidence.
Preserve allocation identity, closed generic context and retained references across the ordered roots. Constructor failure may leave an explicitly published partial object that a later same-owner operation observes; the other closed owner must remain unchanged. Do not treat thrown construction as successful caller assignment or erase the partial publication. The current five inputs add no delegate or callback execution and do not establish broader reference, capture, byref or collection lifetime behavior.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round returned-native-callable source and lifetime evidence

Design `runtime-returned-native-failures-round4.md` records this finite source/admission/execution result.
The returned-callable definitions preserve the same managed nominal handle and the actual native function across Install, first invocation and retry. Existing private associations retain exact delegate type, public contract, original native value and attached subscriptions; the runtime invokes that stored function and checks the exact Invoke/release identity. RF01's failed invocation retains two explicit roots; successful retry releases once. Observe is an actual demanded generated body but receives zero callback entries. Host witnesses and the authored provider's lastReturned closure remain strong, so strict identity and release bookkeeping do not establish collection or weak-reference timing.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Organize delegate construction, target identity, invocation lists and closed generic contexts as reusable semantic mechanisms across all affected BCL roots. Preserve original emitted synthesis and exact method/receiver identity instead of admitting individual delegate members by name. The native validation harness's typed delegate is an observation adapter, not evidence that generated BCL delegate construction or invocation has been implemented. Reuse the existing delegate fixtures only under their exact authority and rerun affected coverage when the corresponding mechanism changes.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.
