# JS-MEMORY-SPANS — implement spans, inline storage and typed memory arenas

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependency boundary

Implement the proposed 0.3.0 declaration contracts from Design `72bb20aaf9f48ec89b44aa493c679e9bcbd35265`.
`public-contracts-core.md`, `public-contracts-backend.md`,
`compiler-frontend.md`, `language-implementation.md`, `runtime-semantics.md`
and `language-validation-round2.md` define the shared data and experimental limits.
Contracts: JS-C01, JS-C03, JS-C05, JS-C13. Linux is the only build-host scope.

Start dependency: **JS-FOUNDATION**. Foundation seeds the actual declaration
assembly, project registrations and fixture protocols; it implements no domain
algorithm. Work may begin using those real interfaces and independently verified
frozen inputs. No duplicate BoundModule/TypeId/runtime ABI is permitted.
Acceptance dependencies: **JS-LOCATIONS, JS-TYPE-DISPATCH, JS-NUMERICS, JS-VALIDATION**. Acceptance consumes their actual
modules. A mock run cannot establish generated C# language coverage.

JS-LOCATIONS owns generic value copying/boxing/location capture. This packet owns
contiguous storage/layout/slices and consumes those location identities. BCL
encoding/regex/collections consume this one memory contract, with no private Span
reimplementation.

## Exclusive files

- `src/JavaScript/Korda.JavaScript.Lowering/Memory/**`
- `packages/javascript/runtime/memory/**`
- `tests/JavaScript/MemorySpans/**`
- `tests/JavaScript/Conformance/Fixtures/memory-spans/**`

The shared contract declaration files retain their separately named original
owners. This packet does not edit project/solution registration, another domain's
algorithms, graph, conformance runner or registry. JS-INTEGRATION owns final joins.

## Mature source and adaptation

Runtime deae2e32 Span.cs, ReadOnlySpan.cs, MemoryMarshal.cs, Unsafe.cs and
Array.CoreCLR.cs supply constructor/bounds/copy/array rules; Roslyn1324e1d3
InlineArray and CollectionBuilder emitted helpers are real import inputs. DS-31
covers portable unsafe execution alternatives. Preserve exact UTF-16 and primitive
layout rather than using JS Number as all memory representations.

## Concrete algorithm and handoff

1. Represent span as copied value descriptor (typed base location,length), not a
   copied array. Array, inline-array and arena bases retain owner/path identity.
   Default/empty spans have null pinnable refs; a single-byref constructor length
   is one. Slice validates range and then offsets the same base.
2. InlineArray uses metadata element count and actual element type. Copy its value
   slots recursively while retaining reference fields. Unsafe.As from inline
   storage yields the first typed location; offset only contiguous storage.
3. Implement primitive byte arenas with target byte order and exact widths from
   TargetProfileDefinition. Reinterpret through typed bits, not numeric casts.
   Validate alignment/lifetime/layout or emit explicit diagnosed unsupported shape
   while the remaining implementation stays in scope. Pointers never pretend to
   be a host process address; native function pointers use a declared function table.
4. Preserve readonly/volatile/unaligned prefixes and ref escape lifetime metadata.
   A writable vector location requires the actual element type. Managed internal
   inline slots may have a separate known type from a host array property; do not
   discard that type when using the shared array store helper.
5. Rectangular arrays retain rank,lengths,lower bounds and row-major strides. Get,
   Set,Address,Length and dimension errors are separate from vector operations.
   FieldRvaData uses immutable bytes/hash and decodes char/numeric widths exactly.
6. Integrate managed memory/ReadOnlyMemory/MemoryManager leases with explicit owner
   retention and release. Stack arena storage cannot survive a prohibited escape;
   pooled memory cannot be reused while a retained view is live. SharedArrayBuffer
   and Atomics are a separately enabled host profile with explicit memory-order
   and alignment tests, not an inference from single-agent success.

## Required positive, negative and combination fixtures

| Input / operation | Required result / observation |
| --- | --- |
| Copy InlineArray[3] then mutate copy | Original3, copy9, final original4 |
| Span slice/ref writes over array and single byref | Shared storage mutation, exact length/bounds |
| Unsafe.AreSame on same/different locals/fields/elements | true,false for each independent location pair |
| Unsafe.As<int,float> then write2f | Original integer bits1073741824, no numeric conversion |
| String[] exposed as writable Object Span/ref | ArrayTypeMismatchException |
| int[2,3] ref traversal, Char RVA lone surrogate | Correct row-major addresses; char units65,233,55296 |
| Escape stack ref across forbidden await or use released owner | Roslyn/verifier diagnostic or declared lifetime guard, never silently dangling |

Each generated case records original source, .NET control, compiler/profile/body
hashes, canonical IR verification, emitted output and actual runtime/provider
closure. Preserve failure observations before repair. Record method/member IDs
and scenario IDs separately from input permutations, variants and assertion count.
The component lane may validate an owned artifact; only the generated lane may
claim C# -> IR -> JS behavior. Negative input must produce a structured diagnostic
at the responsible boundary, not an unexpected host exception.

Future commands:

```sh
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/MemorySpans/MemorySpans.Tests.csproj -c Release --disable-build-servers
node tests/JavaScript/Conformance/run.mjs --suite memory-spans --configuration Release --require-generated
```

These are implementation acceptance commands, not a claim the product projects
already exist. Use the named pinned upstream tests and add the adversarial
combinations below; do not substitute only the research happy-path examples.

## Costs and completion gate

Span copies are fixed-size descriptors; inline-array copy cost is element-count
linear. Allocations and retained owners are measured. Arena limits are explicit
profile/host constraints. Test primitive aliasing and lifetime independently from
pointer arithmetic; do not count unsafe parse success as executed memory support.

Completion requires source/license mapping, exact implemented symbols/shapes,
actual command results, unresolved branch/member inventory and independent peer
review. Research experiments do not authorize product implementation. Any real
platform constraint requires a precise failing operation plus tested alternate
routes; difficulty is not evidence of impossibility.


## Round-three exact Empty accessor evidence

Design R3-L11 records the real Encoder dependency failure at
ReadOnlySpan<T>.Empty and the shared repair for both Span<T> and ReadOnlySpan<T>.
The exact accessor returns the default descriptor of its declared closed type.
Six separate source inputs (Int32, String and a source struct for both families)
exercise length, emptiness, null reference, zero slice, ToArray and invalid index
through two methods/130 imported nodes. Both generated variants match .NET with
zero EH frames. The BCL lane retains its original 48 accessor failures and its
separate 1,124-input rerun; its other binding repairs are not attributed here.
This does not discharge the packet's general memory/lifetime requirements.

## R3-L18 live byte-view algorithm and acceptance

Use one storage identity with byte offset and access type for primitive managed
arrays, scalar locations and raw arenas. Array element width describes physical
storage; the current indirect operation describes read/write width. Preserve live
aliases when a Char array is read as UInt32 or an Int32/Double slot is viewed as
bytes. Partial writes update the affected original cells. Ordinary writes made
after view creation must remain visible. No persistent snapshot buffer or numeric
cast may replace reinterpretation.

Reference formation must not read storage. Preserve null and one-past references
through Unsafe.As/AsRef and compare their storage identities without loading.
Handle both `p + n` and `n + p`; same-storage subtraction yields a byte difference
before element-size division. Keep same-storage order separate from opaque
physical-address ordering. The exact byref ReadUnaligned<T>(Byte&) intrinsic
uses this same typed load; its void-pointer overload requires its own admission.

| Required control | Observation |
| --- | --- |
| Original String/Marvin hash bodies over UTF-16/byte inputs | All 124 original inputs, including 102 retained initial differences, equal actual .NET results |
| Mixed-width Char/Byte/Int32/Double views and unaligned writes | Original storage and all existing aliases reflect the exact bytes |
| Scalar/array/Span views followed by ordinary writes | Read current values; retain signed-zero and signaling-NaN bits where no arithmetic consumes them |
| Null and one-past Unsafe.As, same-storage pointers and reversed addition | Form aliases without reading; original sixteen independent failures match .NET after repair |
| Original memory, span bounds and pinning/zero-clear corpus | Preserve all 131 inputs and exact original PE bytes |

The reviewed private candidate has 359 input executions per output and nineteen
fresh same-PE publications. Its checkpoint SHA-256 is
0b43aef84f1eb66bfc926dadc7cf09e96df90116589f178a89e6bc6023c037b2;
independent review is
68618496f9576ba72c79bfcf3a64d44a4c7a864c95ff8d91cd5abc645f1b2918.
The reviewer executed the first 212 inputs and both versions of the sixteen
extra controls, then checked every final observation, frame record and gate.
General aggregate layout, noncanonical managed Boolean bytes, physical-address
interop and allocation budgets remain in scope. This private evidence requires
controlled shared composition; it does not change task status or authorization.

The separate research composition is now complete for the affected corpus:
Design language-validation-round3 §29 records fresh import/emission and actual
native/dual-JS execution of 63 publications / 8,547 executions per output on the
reviewed combined core. Its source/record/replay review scopes are explicit;
original private publications retain their identities. Future product integration
and any subsequent changed core still require their affected acceptance gates.
