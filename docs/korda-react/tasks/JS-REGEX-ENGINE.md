# JS-REGEX-ENGINE — Regex backtracking and symbolic execution engines

Status: `planned_candidate`; `implementation_authorized: false`.

## Frozen outcome, source pin and dependency boundary

Implement Design round-three **0.4.0 candidate**, publication pin `a4967eddcb34071b99845e155bc181843df4473e`,
`docs/korda-react/public-contracts.md`, `public-contracts-core.md`,
`bcl-members.md`, `bcl-implementation.md` and `bcl-validation.md`, for **B20**.
Historical 0.1.0 remains at `35a2f96fd5d0f567671989b9daf4d0eb426846ad`; it is not a
license to duplicate superseded contract declarations. Linux is the host baseline.

Start dependency: **JS-FOUNDATION**. Final acceptance dependencies:
**JS-DECLARATIONS, JS-LOCATIONS, JS-NUMERICS, JS-EXCEPTIONS, JS-JS-AST, JS-VALIDATION, JS-UNICODE, JS-STATIC-IL-IMPORT**.
Use the actual frozen interfaces and contract fixtures immediately after Foundation;
full dependency implementations are acceptance gates, not reasons to serialize all work.
The generated-C# caller gate consumes JS-LOCATIONS → JS-FRONTEND →
JS-STATIC-IL-IMPORT transitively. Frozen source-free IR fixtures can establish
local protocol invariants, but cannot substitute for that real compiler chain.
Foundation seeds specified declarations in their final owner files, then transfers them.
It never edits those domain files concurrently afterward. JS-INTEGRATION owns shared
solution/workspace registration and lockfiles; this packet changes none of them.

## Exclusive product ownership

| Path | Responsibility |
|---|---|
| `packages/javascript/runtime/regex/engine/` | Algorithm, owned typed state and data assets |
| `src/JavaScript/Korda.JavaScript.Library/Regex/Engine/` | Exact member contribution and helper registration |
| `tests/JavaScript/RegexEngine/` | Generated C# oracle/negative/cost fixtures |
| `tests/JavaScript/Conformance/Fixtures/regex-engine/` | Generated C# oracle/negative/cost fixtures |

No wildcard parent runtime directory is owned. Parent facade tasks consume this
module's contribution without duplicating its algorithms or exact-member registry.
Shared IDs/records come only from `Korda.JavaScript.Contracts`; provider objects,
reflection handles and prototype case names never become public protocol fields.

## Mature-source and present research evidence

Source pin: **dotnet/runtime v11.0.0**,
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT, preserving upstream notices and any
separate data license. Paths: **System.Text.RegularExpressions/src/System/Text/RegularExpressions/{RegexInterpreter,RegexInterpreterCode,RegexRunner,Match,RegexOpcode}.cs; Symbolic/{SymbolicRegexMatcher,SymbolicRegexRunnerFactory,SymbolicRegexBuilder}.cs**.
Source functions: **RegexInterpreter.TryMatchAtCurrentPosition/Backtrack/TrackPush/StackPush/MatchRef; RegexRunner.Capture/TransferCapture/Uncapture/CheckTimeout; Match.AddMatch/BalanceMatch; Symbolic matcher state transitions**.

Research status: BCL-R2-E10 compiles the selected RegexInterpreter, capture/backtrack state and character-class algorithms: 8 C# files, 17 types, 81 methods and 3,506 typed nodes; all 1,666 match/capture requests agree with original .NET in both emitted variants. E11 adds real generated dynamic parser/writer production before that engine and passes its 2,564 combined match/parse requests. These batches establish the named backtracking paths and table policies, not symbolic execution, complete public facade, every optimization or production timeout. E10's temporary .NET program extractor is not a production dependency; E11 receives runtime patterns directly.
That status is distinct from this future product task's acceptance. A fixed source
file or a passing fixture does not certify every overload/branch on its containing type.

### Selected source-compilation route

The owned `Library/Regex/Engine/` subtree contains versioned source-port recipes
and the selected managed Runtime bodies. Official Roslyn synthesis, verified
static IL import and common lowering produce ordinary JavaScript functions.
The Regex opcode program is the upstream domain representation; it is not a
fallback interpreter for ordinary C# or IL. Preserve source order and managed
EH behavior of its dependency calls. JS-UNICODE owns immutable category and
Regex-specific case datasets; runner objects own only per-match mutable state.

The experiment uses conservative start scanning, UTF-16 scalar access and a
research-only step guard. Production must implement the original timeout checking
contract and declared clock/resource policy. The successful 1,666 match requests
include the complete 1,101-row interpreter portion of the selected upstream
Match_MemberData_Cases dataset plus 565 focused edge requests; this does not imply
coverage of every possible opcode/branch or any symbolic engine branch.

## Input, representation and result contract

Input is an already-bound `SymbolReference` with its owning module, exact canonical
signature, explicit closed type/method arguments, checked/ref semantics and ordered
evaluated arguments. Use `IRuntimeHelperCatalog.Find(SymbolReference,
ImmutableArray<TypeId>, ImmutableArray<TypeId>)`; its resolver has an explicit owning
module for local IDs. Return `RuntimeMemberImplementation` and `RuntimeTypePolicy`
from the complete C05 declarations. Each implementation records source authority/path/
symbol, content hash, exact helper signature, effects, ABI version and dependencies.
The call boundary is **Managed**. Source callbacks run through exact managed slots;
BCL-private catches are real EH activations before callback invocation.

Owned internal state: **Runner: input bounds/start/position, opcode and code position/direction, track/group/crawl stacks, capture histories, timeout state. Backtrack records contain code position plus exact payload; second-backtrack frames are distinct. Symbolic engine owns automaton state/transition/capture state under the NonBacktracking option. Program is immutable and schema-verified; runner is per execution.**

Type-policy copy/default operations are semantic, not JSON cloning. Ref/out accesses
use managed locations. Runtime results include exact values, managed exceptions and
observable post-failure state. Helper registration cannot rewrite a signature's meaning
based on the requested fixture. Generic dictionaries and runtime descriptors remain
available even if a specialization erases some proven unnecessary work.

## Ordered algorithm implementation

1. Port every declared RegexOpcode with exact operand widths, forward/backward text movement, greedy/lazy/atomic behavior, first and second backtracking arms. Check timeout at source backtracking/lookaround/candidate points; never spin on nullable loops.
2. Port capture, balancing transfer and uncapture histories. Group.Value exposes the last successful capture while Group.Captures retains all surviving captures. Backtracking restores input and capture state together.
3. Implement anchors/boundaries using pinned Unicode/ECMAScript policies, including final-newline EndZ and UTF-16 indices. Backreferences use selected culture case equivalence, not generic JS lowercase.
4. Implement candidate scanning and zero-length next-match advancement in each direction. A conservative scan may replace an unported find optimization without changing accepted matches.
5. Port symbolic/nonbacktracking execution and its option/construct limitations from Runtime; do not falsely emulate unsupported backreferences by falling back without preserving the requested option behavior. GeneratedRegex-generated code shares runner/capture semantics.
6. Expose a frozen-program execution seam so the engine can be accepted independently of the dynamic parser, with actual generated C# wrappers invoking it. JS-REGEX later requires the real parser+engine+text/culture joint path. Native RegExp is an optional proven subset optimization only.

## Per-overload admission and diagnostics

Join the exact BCL member ledger by full assembly/load scope/canonical signature,
including accessors and explicit interface implementations. For each admitted overload
record input layout, source function, selected branch, validation order, helper/body
closure, copy/identity requirements, data/host policy and actual conformance IDs.
A registered but uncalled helper is not observed invocation; an observed call is not
complete branch/assertion coverage. Source-derived generic bodies can implement many
overloads, but every public mapping remains exact and auditable.

Malformed module-local type/member references or incompatible runtime ABI are rejected
before execution (`KJSB3101`). A missing exact overload or dependency reports the member
and dependency path (`KJSB3102`); no `any`, stub result, native coercion or broad catch
is inserted. An unprovided required data/host policy reports its explicit requirement
(`KJSB3103`). Ordinary invalid managed API arguments raise the source-defined managed
exception; they are not compiler diagnostics and must retain timing/ParamName/identity.

## Positive, negative and integration fixtures

| Input/operation | Required observation |
|---|---|
| Repeated named capture and backtracking alternation | Exact match index/length/value and all capture histories. |
| Balancing group / conditional group / positive-negative lookaround | Transfer/uncapture and branch state match .NET. |
| Greedy/lazy/atomic bounded and empty-body repetitions | Preference and termination agree in both directions. |
| Unicode word boundary, final newline anchors, case-insensitive backreference | Pinned .NET data/options semantics, not JavaScript ASCII shortcuts. |
| Catastrophic input with timeout; corrupted program target | Managed RegexMatchTimeoutException at declared checks; invalid artifact rejected before execution. |
| NonBacktracking supported/unsupported constructs | Actual symbolic result or the same option-specific construction rejection. |

Official test adaptation anchors: **System.Text.RegularExpressions/tests/FunctionalTests Regex.Match/Matches/Groups/Captures/NonBacktracking/Timeout datasets and RegexGenerator output cases; exact program fixtures preserve pattern/options/source identity**. Preserve test method and data
provenance. Generate .NET oracle and ordinary/optimized JS from the same real C#
source. Assert return values, mutation/copy/identity, callback order, exception phase
and cleanup. Handwritten IR fixtures are allowed for malformed protocol verification,
with an explicit structural-fixture label; they do not satisfy source-to-JS acceptance.
The generated lane must have actual compiler/helper provenance and complete publication,
not stale files left by a failed previous compilation.

Expected IR has bound exact calls and typed locations/copies; after representation
lowering it has declared helper requirements and no unrecognized fallback. Expected JS
contains ordinary generated functions calling the managed helper/descriptor ABI, with
source maps and stable module identities. No browser CLR/Wasm or ordinary-code interpreter
is introduced. Domain interpreters such as Regex execution have their separately specified
purpose and are not a substitute for compiling ordinary C#.

## Validation commands and cost gates

```sh
dotnet test tests/JavaScript/RegexEngine/RegexEngine.Tests.csproj --configuration Release
node tests/JavaScript/Conformance/run.mjs --suite regex-engine --configuration Release --require-generated
```

Cost contract: Backtracking worst-case remains pattern-dependent; timeout/resource gates required. Symbolic supported patterns have their selected linear-time contract. Record steps, stack/crawl peak and allocations; no per-character full capture-history clone when a stack delta suffices.
Measure cold/warm construction, steady operations and failure paths on declared Linux
Node/browser versions. Publish operation counts, allocated bytes and data/module bytes;
avoid arbitrary millisecond thresholds without a recorded hardware baseline. Regression
gates compare the chosen algorithm's growth/complexity and the accepted measured baseline.

## Completion evidence and handoff

Deliver the exact implementation contribution, canonical protocol/asset hashes, upstream
port/license map, generated positive/negative reports, observed invocation records and
unresolved member list. Domain acceptance requires all its declared fixtures and zero
unexpected EH/suspension leaks; JS-BCL/parent facade/JS-INTEGRATION later verify combined
closure. Any remaining algorithm or host/data difference stays named with its alternative
route and next concrete experiment; implementation difficulty is not impossibility.
