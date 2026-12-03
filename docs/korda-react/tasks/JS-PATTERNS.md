# JS-PATTERNS — lower typed patterns and deconstruction decisions

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C03 0.3.0 and JS-C02/05 0.2.0 from Design `becba34ecf8c7d369d65f2c0dcfabca9a819fc22`,
`compiler-frontend.md`, `compiler-ir.md`, `language-coverage.md` F09/F10 and
`runtime-semantics.md`. Preserve the bound pattern tests, conversions, member
selections, variable scopes and legal evaluation order. C# patterns are not
textual JavaScript `typeof` substitutions.

Start after JS-FOUNDATION with typed decision fixtures and descriptor mocks.
Acceptance requires JS-FRONTEND, JS-STATIC-IL-IMPORT, JS-IR and JS-VALIDATION. Actual record/union/type
runtime integration is required later by JS-LANGUAGE-COVERAGE; mock descriptors
prove only the pass's decision semantics.

## Owned files and exact source basis

| Owned path | Responsibility |
| --- | --- |
| `src/JavaScript/Korda.JavaScript.Frontend.Roslyn/Patterns/` | Public pattern/member extraction and narrow source-backed adapters |
| `src/JavaScript/Korda.JavaScript.Lowering/Patterns/` | Typed decision DAG, temporaries, tests, branch bindings and lowering |
| `tests/JavaScript/Patterns/`, `tests/JavaScript/Conformance/Fixtures/patterns/` | Pattern/deconstruction/exhaustiveness fixtures |

Roslyn source `1324e1d34a0490454837a22370e75bbaeecffb87`,
Binder/DecisionDagBuilder.cs, DecisionDagBuilder_ListPatterns.cs,
Lowering/LocalRewriter/LocalRewriter_SwitchExpression.cs and public
GetDeconstructionInfo are the selected DS-02/12 sources. Use the accepted C#
pattern, list, span-string, union and closed-hierarchy specs at the pinned
csharplang revision. Port algorithms/tests with MIT notices; retain the distinct
license policy for specification text.

## Ordered implementation

1. Reuse Roslyn binding for selected types, conversions, Length/Count/indexer/
   Slice/Deconstruct methods, diagnostics and variable scopes. Keep nullable,
   generic and union case information; do not re-resolve a method by name.
2. In the hybrid main route, consume actual Roslyn-emitted decision branches,
   temporaries and exact protocol calls through JS-STATIC-IL-IMPORT. Verify the
   corresponding null/type/value/relational/list/guard effects and scope facts.
   Optional targeted SourceOperations import may construct canonical decision
   nodes directly, but does not require duplicating the full Roslyn DAG builder.
3. Share a test/extraction only when the source/compiler semantics allow it;
   preserve mutable getters and guard effects. Track branch-specific bindings
   and don't evaluate later branch expressions after a match.
4. Preserve emitted deconstruction declarations/assignments in their bound order, including
   mixed existing/new variables, discards, tuples and user-defined methods.
5. Lower decisions to structured conditional/switch regions with exact managed
   type/comparer operations. Native switch is allowed only for compatible
   constant semantics; decimal/NaN/union tests use the required operations.
6. Record closed-hierarchy/union case dependencies so a new case invalidates
   exhaustive consumers. Preserve compiler diagnostics for non-exhaustive or
   unreachable patterns rather than manufacturing a default arm.

## Acceptance and cost gates

| Source shape | Expected result |
| --- | --- |
| `value switch { int i => i, null => 0, _ => -1 }` | Correct managed type/null classification; JS Number alone cannot distinguish all managed numeric types |
| Recursive property and positional patterns with traced getters/Deconstruct | Trace matches the selected .NET oracle; no extra getter evaluation introduced |
| `xs is [1, .. var middle, 4]` | Bound length/index/slice protocol, correct short/empty cases and slice value |
| `ReadOnlySpan<char> s; s is "abc"` | Character-content comparison, not reference equality |
| Generic/nullable input with relational and and/or/not patterns | Correct flow/bindings and lifted/null behavior |
| C# 15 union and closed hierarchy exhaustive switch | Each declared case works; a changed case-set fingerprint invalidates the consumer |
| Mixed `(existing, var created)=value` with side effects | Correct assignment/extraction order and discard behavior |
| Unreachable arm, illegal variable binding or missing exhaustive arm | Original Roslyn diagnostic at the proper source location |

Future commands: `dotnet test tests/JavaScript/Patterns/Patterns.Tests.csproj -c
Release --disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs
--suite patterns --configuration Release --require-generated`.

Imported branch/decision graphs retain shared subgraphs without exponential text
duplication; targeted direct-import DAGs use memoized nodes. Record node/test counts for overlapping-pattern stress inputs and
fail accidental superlinear duplication relative to the source decision DAG.
Simple constant/type switches should not allocate runtime decision objects;
those are compiler data. Getter/guard execution counts are correctness gates,
not only performance measurements.

## Result and review

Record the exact semantic API gaps bridged, source/test ports, emitted decision
shape and independent generated results. Current C#15 .NET syntax validation does
not establish generated union-pattern support. Shared project/graph registration
remains foundation/coordinator-owned.
