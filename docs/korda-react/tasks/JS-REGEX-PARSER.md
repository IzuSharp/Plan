# JS-REGEX-PARSER — Regex grammar, capture binding and program production

Status: `planned_candidate`; `implementation_authorized: false`.

## Frozen outcome, source pin and dependency boundary

Implement Design round-three **0.4.0 candidate**, publication pin `962282510ecb0123532a889b9d3d37c0a5b993a8`,
`docs/korda-react/public-contracts.md`, `public-contracts-core.md`,
`bcl-members.md`, `bcl-implementation.md` and `bcl-validation.md`, for **B20**.
Historical 0.1.0 remains at `35a2f96fd5d0f567671989b9daf4d0eb426846ad`; it is not a
license to duplicate superseded contract declarations. Linux is the host baseline.

Start dependency: **JS-FOUNDATION**. Final acceptance dependencies:
**JS-DECLARATIONS, JS-LOCATIONS, JS-NUMERICS, JS-EXCEPTIONS, JS-JS-AST, JS-VALIDATION, JS-UNICODE, JS-TEXT, JS-TIME-GLOBALIZATION, JS-STATIC-IL-IMPORT**.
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
| `packages/javascript/runtime/regex/parser/` | Algorithm, owned typed state and data assets |
| `packages/javascript/runtime/regex/program/` | Algorithm, owned typed state and data assets |
| `src/JavaScript/Korda.JavaScript.Library/Regex/PatternCompiler/` | Exact member contribution and helper registration |
| `tests/JavaScript/RegexParser/` | Generated C# oracle/negative/cost fixtures |
| `tests/JavaScript/Conformance/Fixtures/regex-parser/` | Generated C# oracle/negative/cost fixtures |

No wildcard parent runtime directory is owned. Parent facade tasks consume this
module's contribution without duplicating its algorithms or exact-member registry.
Shared IDs/records come only from `Korda.JavaScript.Contracts`; provider objects,
reflection handles and prototype case names never become public protocol fields.

## Mature-source and present research evidence

Source pin: **dotnet/runtime v11.0.0**,
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT, preserving upstream notices and any
separate data license. Paths: **System.Text.RegularExpressions/src/System/Text/RegularExpressions/{RegexParser,RegexNode,RegexTree,RegexWriter,RegexOpcode,RegexCharClass,RegexCaseEquivalences,RegexFindOptimizations,RegexReplacement}.cs**.
Source functions: **RegexParser.Parse/ScanRegex/ScanCharClass/ScanBackslash/ScanDollar/CountCaptures; RegexWriter.Write/Emit; RegexNode.Reduce; RegexCharClass.CharInClass; RegexFindOptimizations constructor**.

Research status: BCL-R2-E11 compiles the selected Runtime parser, writer, node normalization, character-class and execution source closure: 20 C# files, 35 types, 228 emitted methods and 13,573 typed nodes. All 2,564 runtime-pattern requests match the original .NET Regex in both emitted variants, and the adapted source assembly also matches the original oracle. This includes 1,666 match requests plus 898 official parser cases (431 valid / 467 invalid, 30 distinct parse error codes). Replacement parsing, complete optimizer, symbolic engine, public constructor option validation and production timeout behavior are not credited by that batch.
That status is distinct from this future product task's acceptance. A fixed source
file or a passing fixture does not certify every overload/branch on its containing type.

### Selected source-compilation route

Keep selected upstream C# bodies in the owned `PatternCompiler/` subtree with an
explicit source-port recipe: upstream full SHA, symbol/span, conditional branch,
required adaptation and dependency replacement. Compile them through official
Roslyn synthesis and verified static IL into the same canonical region IR. The
`runtime/regex/parser` package is the emitted module/facade boundary; it is not a
second handwritten pattern grammar. Only leaf intrinsics and host/data policies
receive exact managed helper mappings. Array-backed private builders may replace
pooling when semantic behavior is unchanged; record the allocation/cost difference.

The experiment retained capture prescan and all pattern scanners, source RegexWriter
code production, conservative node normalization and original class range merging.
It omitted FindOptimizations and aggressive node optimization, so fallback scanning
is required rather than silently omitting patterns. Regex-specific property-block
and case-equivalence tables are typed datasets in JS-UNICODE's one versioned data
pack; they are not interchangeable with general String casing/normalization data.
JS-TIME-GLOBALIZATION supplies selected culture policy. The replacement grammar is
still a separately required source port.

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

Owned internal state: **Versioned RegexProgram: UTF16 pattern and source offsets, option bits, culture/data identity, canonical capture names/numbers/slot map, node graph, packed opcode/operand array, UTF16 string/class pool, track count, find-start plan and minimum length. Replacement plan has literal/group/special-substitution nodes. Parser/engine share one upstream-derived internal program schema owned and implemented by this task in regex/program. JS-REGEX-ENGINE consumes that schema through pinned fixtures. Foundation seeds only the already enumerated canonical C05/shared declarations; it neither owns nor creates this RegexProgram format.**

Type-policy copy/default operations are semantic, not JSON cloning. Ref/out accesses
use managed locations. Runtime results include exact values, managed exceptions and
observable post-failure state. Helper registration cannot rewrite a signature's meaning
based on the requested fixture. Generic dictionaries and runtime descriptors remain
available even if a specialization erases some proven unnecessary work.

## Ordered algorithm implementation

1. Port capture pre-scan, named/numbered/explicit capture binding, inline option scopes and .NET escape/class grammar. Error offset/code comes from the original UTF-16 pattern, including nested subtractions and conditional/balancing groups.
2. Parse into typed nodes; preserve greedy/lazy/atomic counts, right-to-left and lookaround direction, backreference slots, ECMAScript option differences and culture-aware ignore-case data. Unknown syntax receives the exact parse error, not a native RegExp reinterpretation.
3. Port node reductions only with source invariants: capture numbering, empty-loop behavior, alternation preference and timeout opportunities remain observable. Build packed RegexWriter code and string/class pools with checked operand/target references.
4. Generate conservative FindOptimizations; a missed optimization is a cost difference, skipping a valid candidate is a semantic error. Record unsupported optimization as fallback scan rather than unsupported syntax.
5. Parse replacement grammar separately and preserve special groups/prefix/suffix/last-capture behavior. Constant pattern and GeneratedRegex recognition may precompute the same versioned program; dynamic patterns run the ordinary-JS parser.
6. Verify schema, option combinations, code boundaries, capture maps, bounded counts, source/data hashes and required engine mode before publishing an artifact. Do not use eval or JavaScript source as the regex program.

## Per-overload admission and diagnostics

Join the exact BCL member ledger by full assembly/load scope/canonical signature,
including accessors and explicit interface implementations. For each admitted overload
record input layout, source function, selected branch, validation order, helper/body
closure, copy/identity requirements, data/host policy and actual conformance IDs.
A registered but uncalled helper is not observed invocation; an observed call is not
complete branch/assertion coverage. Source-derived generic bodies can implement many
overloads, but every public mapping remains exact and auditable.

Malformed module-local type/member references or incompatible runtime ABI are rejected
before execution (`KJSB3001`). A missing exact overload or dependency reports the member
and dependency path (`KJSB3002`); no `any`, stub result, native coercion or broad catch
is inserted. An unprovided required data/host policy reports its explicit requirement
(`KJSB3003`). Ordinary invalid managed API arguments raise the source-defined managed
exception; they are not compiler diagnostics and must retain timing/ParamName/identity.

## Positive, negative and integration fixtures

| Input/operation | Required observation |
|---|---|
| Named, numbered and balancing captures with forward/backreferences | Exact slot/name map and source parse errors. |
| Character-class subtraction, categories, escapes and inline options | Same .NET tree/program semantics; native JS grammar not consulted. |
| Greedy/lazy nullable loops and right-to-left lookarounds | Program targets/counts/direction valid; no eliminated capture/effect. |
| Malformed group/escape/range and invalid option combinations | Exact managed parse error code/offset, not SyntaxError. |
| Const and dynamic same pattern/options/data | Equivalent canonical program and engine behavior; cache key differs when data/culture does. |

Official test adaptation anchors: **System.Text.RegularExpressions/tests/FunctionalTests/{RegexParserTests,RegexParserTests.netcoreapp,Regex.Ctor.Tests,Regex.Match.Tests,Regex.Replace.Tests}.cs and RegexGenerator tests; actual initial methods are RegexParserTests.ParseCheckOffset / Parse_Netcoreapp and RegexMatchTests.Match_MemberData_Cases**. Preserve test method and data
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
dotnet test tests/JavaScript/RegexParser/RegexParser.Tests.csproj --configuration Release
node tests/JavaScript/Conformance/run.mjs --suite regex-parser --configuration Release --require-generated
```

Cost contract: Parsing O(pattern size) except explicitly documented reduction work; code size and recursion/stack bounded with clear resource limits. Expensive static optimization cannot run on every Match. Data/program caches include culture/options/schema/hash.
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
