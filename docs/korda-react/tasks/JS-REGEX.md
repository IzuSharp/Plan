# JS-REGEX — provide .NET regular-expression semantics without eval

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C05 version 0.1.0 from Design `35a2f96fd5d0f567671989b9daf4d0eb426846ad`, target profile
B20 and the regex source additions in `dotnet-sources.md`. The default route is
the portable .NET parser -> typed regex program -> interpreter/runner, with a
symbolic nonbacktracking engine for that option. Native JS RegExp is a verified
subset optimization, not the universal implementation.

Start after JS-FOUNDATION with UTF-16/culture/time-provider contract fixtures.
Acceptance dependencies: JS-TEXT, JS-TIME-GLOBALIZATION and JS-VALIDATION. Generated
Regex source enters the normal Roslyn pipeline; its code must resolve to the same
runner/member contract, not a separate incompatible engine.

## Owned files and exact source

| Owned path | Work |
| --- | --- |
| `packages/javascript/runtime/regex/` | Parser/tree/opcodes, interpreter/runner, captures/replacement, symbolic matcher and timeout/cache policy |
| `src/JavaScript/Korda.JavaScript.Library/Regex/` | Member/intrinsic mappings and generated-regex recognition |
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

## Ordered implementation

1. Parse .NET regex syntax/options/capture naming and replacement grammar into
   typed nodes, with culture-aware case handling and original error positions.
   Support right-to-left, lookarounds/backreferences, balancing/conditional groups
   and other advertised engine constructs according to their .NET contracts.
2. Compile the tree to owned versioned opcode/data records using RegexWriter's
   semantic control flow. FindFirstChar/FindOptimizations chooses the next
   candidate without skipping valid matches. No JavaScript source string/eval is
   required for execution.
3. Implement runner state: text bounds/start/current, stack/track/crawl arrays,
   capture/uncapture history, backtracking and timeout checks. Preserve all
   captures in repeated groups and Match/Group/Capture collection behavior.
4. Implement replacement/split/match enumeration, zero-length advancement,
   start/count ranges and lazy/error timing. The replacement language is not
   JavaScript String.replace's token language.
5. Implement NonBacktracking using the symbolic matcher/derivative-state route,
   with its actual supported/unsupported constructs and option restrictions.
   Do not silently run a potentially exponential backtracking engine after the
   user requests NonBacktracking.
6. Treat RegexOptions.Compiled as an implementation hint with the documented
   interpreter fallback; no mandatory dynamic code generation under CSP.
   Source-generated regex may emit portable runner operations during the build.
7. Recognize a conservative native-RegExp subset only after proving syntax,
   options, character/capture/replacement/error/timeout observability equivalent.
   All other valid expressions use the managed engine; no scope reduction.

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
