# JS-PORTABLE-IL — load and execute verified portable emitted code

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C03 0.3.0 and JS-C02/04/05 0.2.0 from Design `becba34ecf8c7d369d65f2c0dcfabca9a819fc22`,
`runtime-semantics.md` portable dynamic-code route, profile B32 and SV-10.
Source compilation remains primary. A secondary portable IL lane handles binary
methods and Reflection.Emit bodies through the same managed types, locations,
arithmetic, calls and EH contracts. Runtime-created bodies use an independently
linked no-eval executor; ordinary source output remains static JavaScript.

Start after JS-FOUNDATION with frozen token/type/IR/loader contracts. Acceptance
requires JS-STATIC-IL-IMPORT, JS-DECLARATIONS, JS-TYPE-DISPATCH,
JS-CLOSURES-DELEGATES, JS-LOCATIONS, JS-MEMORY-SPANS, JS-NUMERICS,
JS-EXCEPTIONS, JS-IR and JS-VALIDATION. JS-DYNAMIC consumes this component; this component does not depend
on JS-DYNAMIC. Reflection's public MemberInfo APIs are not prerequisites for typed
metadata tokens. Final source/linker/public-API integration is independently
required by JS-BCL and JS-LANGUAGE-COVERAGE.

## Ownership and mature source

| Owned path | Responsibility |
| --- | --- |
| `packages/javascript/runtime/portable-il/` | Portable PE/metadata/body decoder, verified program executor, builders and synchronous load registry |
| `src/JavaScript/Korda.JavaScript.Library/PortableIL/` | Exact Reflection.Emit/assembly-load member mappings and RuntimeFeature reports |
| `tests/JavaScript/PortableIL/`, `tests/JavaScript/Conformance/Fixtures/portable-il/` | Emit/PE/oracle inputs, verifier failures and dynamic retention cases |

Runtime source `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, DS-31/32:
`src/coreclr/tools/Common/TypeSystem/IL/ILReader.cs` and `ILImporter.cs`
(FindBasicBlocks, FindJumpTargets, FindEHTargets and pending-block import),
`System.Reflection.Metadata/.../IL/MethodBodyBlock.cs` Create,
CoreLib `Reflection/Emit/ILGenerator.cs` typed Emit overloads, and CoreCLR
`DynamicMethod.CoreCLR.cs` CreateDelegate/GetMethodDescriptor. Reuse the official
System.Reflection.Metadata package in the .NET build host. Port bounded decoding,
validation and semantic algorithms to the runtime parser; CoreCLR native handle
and JIT machinery are not reusable JavaScript implementations. Retain MIT notices
and identify adapted upstream Reflection.Emit/Metadata tests by method/data set.

## Interface and ordered implementation

1. Normalize PE methods and builder streams into the same portable method record:
   scope/module/type/member tokens, exact signature, generic context, locals and
   init-locals flag, instruction offsets/operands, max-stack declaration, EH clauses
   and source/IL origin. Stable identity uses assembly identity plus load scope
   and signature; content hashes validate revisions separately. Use actual shared
   TypeId/MethodRef/BoundModule records, not an IL-specific managed type universe.
2. Parse PE headers, sections/RVAs, metadata streams/tables, signatures, compressed
   integers, user strings and tiny/fat method headers with bounds/overflow checks.
   Reject malformed offsets/tokens before reading or allocating from them. The
   build-host and JavaScript readers consume the same golden binary fixtures.
3. Decode all instruction boundaries and prefix groups, discover basic blocks,
   branch/switch targets and EH/filter boundaries. A typed worklist propagates
   evaluation-stack states; merge compatible verification types into block input
   temporaries. Preserve exact managed types, unsigned/checked flags and byref
   categories beyond the coarser CLI stack type. Validate call signatures,
   accessibility, return shape, region transfers and admitted storage lifetimes.
   Import stack operations into the existing semantic BoundModule. This is a
   target semantic validator; unsafe CIL is not rejected merely for being outside
   the CLI's verifiable subset when its explicit arena operations are supported.
4. Implement numeric/conversion, locals/arguments, branch/switch, object/array/
   field/call/virtual dispatch, boxing/unboxing/type checks, generic constrained
   calls, managed refs, TypedReference, admitted arena and block-memory operations
   using existing helper contracts. Preserve type initialization and value-copy
   points. Prefixes constrained/readonly/volatile/unaligned carry their real
   access/order semantics and validity checks. Never silently ignore a prefix.
5. Implement EH/filter/finally/fault/leave through JS-EXCEPTIONS' two-pass protocol.
   Interpreted and statically generated frames may call one another and must
   preserve filters before managed finally. Internal dispatch tokens never become
   user values. Managed calli uses a typed function-table entry; unmanaged calling
   conventions require an explicit host adapter. Implement legal tail/jmp
   transfers with frame replacement/trampolining after the required lifetime and
   signature checks, rather than depending on host tail-call optimization.
6. Implement DynamicMethod/ILGenerator labels, locals, typed Emit overloads and
   exception-region builders. CreateDelegate freezes/resolves/verifies a body and
   returns a typed managed delegate over the verified executor. AssemblyBuilder/
   ModuleBuilder/TypeBuilder record definitions; CreateType freezes layout, generic
   constraints, slots, interfaces, constructors and static initialization using
   JS-DECLARATIONS/JS-TYPE-DISPATCH. CreateDelegate uses the real
   JS-CLOSURES-DELEGATES typed delegate representation; arena/constrained-storage
   execution uses JS-MEMORY-SPANS. Mutation after the corresponding freeze follows the selected
   API's error contract. Collectible scopes track outstanding instances/delegates;
   do not claim deterministic GC or premature unloading.
7. Interpret genuinely runtime-created bodies using typed frames/locals/stack and
   the same C05 helper calls; no eval, Function constructor or hidden CLR. Build-time
   known bodies flow into the ordinary IR pipeline and can specialize normally.
   The executor remains a separate reachability family. RuntimeFeature reports
   interpreted dynamic-code support and does not claim a native JIT exists.
8. Assembly.Load(byte[]) resolves a complete compatible portable dependency
   closure in an explicit load scope. Load, CreateType and CreateDelegate remain
   synchronous: dependencies/helpers must be preinstalled in the scope's
   synchronous registry. A separate explicit asynchronous prepare operation may
   retrieve/verify permitted modules before these managed calls; no implicit ESM
   import or Promise changes their return/error timing. Native mixed-mode images,
   arbitrary process addresses and unprovided ABIs get exact member/capability
   diagnostics, with the available native-host adapter alternative named.
9. Publish load-scope retention/open-dispatch requirements to JS-C04. Runtime
   subclasses prevent closed-world devirtualization based only on current
   constructed types. Tokens resolve against explicitly retained existing members
   or a new compatible module with a complete dependency closure. A trimmed
   required member is an actionable retention diagnostic. Updates invalidate
   affected call/binding caches without inventing new type identities from hashes.

## Acceptance

| Fixture | Required result |
| --- | --- |
| SV-10 AddChecked/ClampPositive/AbsChecked/Min/SumTo Emit streams | Same .NET DynamicMethod result/error for 612 cases through actual component import and executor; also static IR route through the compiler when integrated |
| Real PE assembly with locals, branches, generic call and value return | Header/metadata/body decoding and selected signature/identity correct; generated and interpreted observations match .NET |
| TypeBuilder creates a subclass with field, constructor and virtual override | Correct type identity, cctor/instance order and open dispatch; no lost override from prior devirtualization |
| Emitted method calls generated method whose caller has a filter | Cross-lane filter-before-finally trace matches the managed protocol |
| Managed function pointer, constrained value-type call, TypedReference and admitted arena loop | Correct signature/copy/ref lifetime; no implicit object-to-address conversion |
| Two load scopes contain an assembly with the same full name | Declared scope isolation; stable members within each scope and no content-hash identity drift |
| Synchronous Load/CreateType needs an unprepared dependency | Deterministic missing-dependency failure before execution; never a hidden Promise or network request |
| Malformed RVA/metadata signature, branch into operand, stack underflow/merge, invalid EH exit | Structured loader/verifier diagnostic with token and IL offset; no emitted/executed partial body |
| Missing retained token or incompatible profile/schema revision | Explicit dependency/ABI diagnostic with retention chain |
| Native mixed-mode image or unmanaged call without adapter | Exact host-capability diagnostic; portable managed code remains usable |

Future commands: `dotnet test tests/JavaScript/PortableIL/PortableIL.Tests.csproj
-c Release --disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs
--suite portable-il --configuration Release --require-generated`. Keep PE input,
builder-stream input, static compiler output and runtime interpreter lanes
separate. A static bounded prototype is not acceptance of the public loader.
Port upstream tests for exact opcode/API families, including every prefix and
valid/invalid EH transition, and preserve each unimplemented member as a visible
coverage failure until its implementation or evidenced host adapter is complete.

Resource gates: parser work and memory are bounded by validated metadata/body
sizes; execution frames scale with declared locals/stack and live calls. The
verifier terminates via finite type-state worklist joins. Tail transfers do not
grow interpreter call frames. Repeated token resolution uses scope caches that
invalidate on revisions. A program without reachable dynamic-code APIs imports
zero parser/executor/builder bytes. Measure interpreter cost against the same
semantics, separately from statically generated JS; proposed reviewed regression
budget is 15% from each accepted host-specific baseline.

## Result and review

Report opcode/member coverage, source ports, binary/builder fixture provenance,
all dependency retention decisions and actual generated/interpreted execution.
SV-10 validates only a small Int32 mechanism. Shared registration, graph changes
and cross-component acceptance are coordinator-owned; no production work is
authorized by this research packet alone.

## Round-two static-import split

JS-STATIC-IL-IMPORT uniquely owns the build-host Frontend.IL implementation and
untrusted decoded-input verification/canonical region freeze. Add it as an actual
acceptance dependency here. This packet consumes that service and owns the
optional runtime portable loader/executor plus Reflection.Emit builders. Ordinary
source compilation uses the static importer without retaining this executor.
Public records remain in the pure Contracts assembly under their named owner;
no competing Runtime.Contracts assembly or duplicate TypeId/MethodReference is
introduced. Existing synchronous prepared-load and open-dispatch obligations above
are unchanged.
