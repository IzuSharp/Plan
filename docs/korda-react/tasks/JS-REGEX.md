# JS-REGEX — provide .NET regular-expression semantics without eval

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Canonical declaration source: Design `public-contracts.md` and its core/backend/ecosystem units.
Use the single `Korda.JavaScript.Contracts` assembly; do not duplicate earlier draft records.
Foundation seeds the specified interfaces in final owner files and hands them off before
parallel domain edits; JS-INTEGRATION owns shared registration and workspace lockfiles.

Implement JS-C05 round-three declaration candidate version 0.4.0 from Design `d48d1b88375e2018b77c16e8fd896f5fe0670c5a`, target profile
B20 and the regex source additions in `dotnet-sources.md`. The default route is
the portable .NET parser -> typed regex program -> interpreter/runner, with a
symbolic nonbacktracking engine for that option. Native JS RegExp is a verified
subset optimization, not the universal implementation.

Start after JS-FOUNDATION with UTF-16/culture/time-provider contract fixtures.
Acceptance dependencies: JS-TEXT, JS-TIME-GLOBALIZATION, JS-REGEX-PARSER,
JS-REGEX-ENGINE, JS-EXCEPTIONS, JS-JS-AST and JS-VALIDATION. Generated
Regex source enters the normal Roslyn pipeline; its code must resolve to the same
runner/member contract, not a separate incompatible engine.

## Owned files and exact source

| Owned path | Work |
| --- | --- |
| `packages/javascript/runtime/regex/facade/` | Regex/Match/Group/Capture public objects and overload validation |
| `packages/javascript/runtime/regex/cache/` | Pattern/options/culture/data-version cache and ownership |
| `packages/javascript/runtime/regex/replacement/` | Apply parsed replacement/evaluator plans with managed callback timing |
| `src/JavaScript/Korda.JavaScript.Library/Regex/Facade/` | Exact public member/intrinsic mapping and aggregate closure |
| `tests/JavaScript/Regex/`, `tests/JavaScript/Conformance/Fixtures/regex/` | Engine/option/capture/timeout/native-subset fixtures |

Use Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`,
`src/libraries/System.Text.RegularExpressions/src/System/Text/RegularExpressions/`:
RegexParser.Parse/ScanRegex, RegexWriter.Write/Emit, RegexInterpreter.Scan/
Backtrack/TryMatchAtCurrentPosition, RegexRunner capture/uncapture/timeout,
RegexFindOptimizations, RegexCharClass, RegexReplacement and Symbolic/ matcher
sources. Regex.cs selects SymbolicRegexRunnerFactory for NonBacktracking and
otherwise can fall back from Compiled to RegexInterpreterFactory. The interpreter
checks timeout during backtracking. Port MIT algorithms and the corresponding
System.Text.RegularExpressions tests with exact source-method records.

## Present research boundary

BCL-R2-E10/E11 now demonstrate compiled upstream parser/writer/interpreter and
capture algorithms, including 2,564 dynamic match/parse requests, with the exact
source adaptation and exclusions in Design `bcl-validation.md`. BCL-R3-E10 adds
the real public invariant-culture construction, metadata, match/capture/collection
and split integration: 2,242 requests in each generated variant, no differences,
60 exact keys actually invoked and 58 directly referenced keys. Fifty-one B20 rows
and one B09 dependency row join the selected inventory; Regex.ToString and
Capture.ToString are separately observed exact virtual-slot entries. Twelve
original collection test methods supply 73 literal assertions, and 32 original
Split data rows supply 81 applicable-overload expectations. The 1,101 reused
upstream match inputs retain their recorded capture observations as a separate
evidence category. Design `bcl-validation-round3.md` records the source and failure
controls, including the shared AsSpan ParamName correction.

E11 adds six instance Replace signatures and Match.Result(String) through the
original replacement parser, rule builder, simple/non-simple output and evaluator
callback loops. Its 10,548 requests per variant have no differences or residual
EH frames; 257 original expected results are independently checked. Seven new B20
rows and five String dependency rows are exact joins. The original callback
helpers reach source-based invariant casing and String/null-argument format
grammar, with their separate declared limits. Native weak storage is a private
dependency; forced GC, concurrent cache publication and pooling/performance are
not covered. The unchanged nested-finally evaluator fixture helped expose and
verify the shared compiler's pending-completion fix.

This bounded facade leaves static caches, remaining overloads and generic
interfaces/copy operations, arbitrary cultures, symbolic mode,
GeneratedRegex/RegexRunner closure and production timeout open. The Compiled flag
uses interpreter semantics in this experiment; the research step guard does not
prove a public timeout. Selected managed source bodies use the common
source-compilation route, not a second ordinary-code VM. The ordered implementation
and acceptance gates below remain required for the complete task.

## Ordered facade implementation

1. Bind exact Regex constructors/static/instance overloads and validate options,
   pattern/null/start/length/timeout arguments in source order. Resolve the real
   JS-REGEX-PARSER program and JS-REGEX-ENGINE runner; no facade-owned second parser.
2. Cache immutable programs by pattern UTF-16 units, options, culture/data/schema
   identity and source revision. Runner state is per execution; cache eviction or
   reuse cannot share mutable captures/track/crawl stacks across matches.
3. Expose Match/Group/Capture histories, named/numbered lookup, zero-length and
   next-match behavior using the child engine's exact ranges. Managed String
   identities/substring behavior come from JS-TEXT.
4. Apply parsed replacement plans and source MatchEvaluator callbacks in exact
   order with the BCL-owned exception scopes. The parser owns grammar; this facade
   owns public output construction and callback invocation.
5. Route NonBacktracking and GeneratedRegex to the matching child contract.
   Generated C# still goes through the ordinary compiler. `Compiled` is a policy
   selection, not permission to eval arbitrary JavaScript.
6. Publish exact member/helper/type/data roots and test the joint real parser +
   engine + text/culture path. Kernel tests alone do not accept this public facade.

## Acceptance and resource gates

| Fixture | Required result |
| --- | --- |
| `(?<n>a)+` against `aaa` | Group n has the correct final value and all three captures |
| RightToLeft pattern `a` against `aba` | First match begins at index 2 |
| Replacement `$+`, named groups, before/after-match tokens | .NET replacement semantics, not literal JS substitutions |
| Balancing/conditional groups, backreferences and lookarounds | Selected .NET engine result or its documented option-specific diagnostic |
| Zero-length matches and UTF-16/surrogate input | Correct advancement, indices and no infinite loop |
| IgnoreCase with Turkish/culture-invariant options | Pinned culture data determines result; ambient browser locale does not |
| Catastrophic backtracking with finite timeout | RegexMatchTimeoutException within the documented checking granularity |
| NonBacktracking plus unsupported pattern/option combination | Correct construction diagnostic; no hidden engine downgrade |
| CSP disallows eval | Interpreter and generated-regex execution still succeed |

Future commands: `dotnet test tests/JavaScript/Regex/Regex.Tests.csproj -c Release
--disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs --suite
regex --configuration Release --require-generated`. Run the same .NET pattern/
input/option datasets against the interpreter, symbolic route and any claimed
native specialization; preserve engine-specific expected differences.

Caches are bounded by declared capacity and keyed by pattern/options/culture/
timeout semantics. Track/crawl growth is measured and released per match; timeout
checks cannot disappear in optimization. NonBacktracking tests verify linear
growth on adversarial inputs. A program without regex retains no regex parser,
runner or culture-table dependency. Performance gates compare identical engine
semantics, report warm/cold separately and review >15% regressions.

## Result and review

Record engine coverage, exact source/test ports, timeout/resource measurements and
all native-subset proofs. A successful simple JS RegExp example does not accept
this task. The coordinator owns graph/shared registry/project files.
