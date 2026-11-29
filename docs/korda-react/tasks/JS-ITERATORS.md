# JS-ITERATORS — preserve lazy iteration and disposal across suspension

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C03/05 version 0.1.0 from Design `35a2f96fd5d0f567671989b9daf4d0eb426846ad`,
`runtime-semantics.md`, `compiler-ir.md` and `language-coverage.md` F14/CB-15/16.
Use explicit enumerator/state-machine contracts; JS generators are only a
proven-compatible specialization. Enumerable creation must not execute its body.

Start after JS-FOUNDATION using frozen iteration/Task/EH interfaces. Acceptance
requires JS-EXCEPTIONS, JS-ASYNC, JS-IR and JS-VALIDATION. JS-COLLECTIONS consumes
the enumerator protocol, so it can start independently against these contracts.

## Ownership and sources

| Owned path | Work |
| --- | --- |
| `src/JavaScript/Korda.JavaScript.Lowering/Iterators/` | Yield states, foreach protocol/fast paths, async iteration and cleanup |
| `packages/javascript/runtime/iterators/` | Enumerable/enumerator interfaces, Current/lifetime/disposal and host adapter primitives |
| `tests/JavaScript/Iterators/`, `tests/JavaScript/Conformance/Fixtures/iterators/` | Lazy, repeatable, ref and async iteration oracles |

Roslyn `1324e1d34a0490454837a22370e75bbaeecffb87`: IteratorRewriter,
LocalRewriter_ForEachStatement, GetForEachStatementInfo, CodeGenIterators and
CodeGenAsyncIteratorTests. Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`
enumeration interfaces and ValueTask-source contracts. Port selected MIT
algorithms/test inputs and replace CLR IL assertions with observable traces.

## Ordered algorithm

1. Capture iterator parameters/required receiver values at invocation without
   running the body. Create an enumerable whose enumerations have the required
   independent state and correct Current validity.
2. Build states for yield return/break and live locals. Associate each suspension
   with active cleanup regions; MoveNext resumes at the correct point. Dispose
   executes pending finally blocks exactly once and marks the iterator completed.
3. Lower foreach using the bound enumeration pattern, ref kind and Dispose member.
   Allocate fresh foreach capture storage per iteration. Array/string/span fast
   paths retain bounds, UTF-16 and ref/readonly behavior.
4. Async iterators use MoveNextAsync/DisposeAsync and the selected ValueTask source
   contract, cancellation-token combination and EnumeratorCancellation behavior.
   Awaited cleanup can suspend while preserving a pending transfer.
5. Detach synchronous EH activation state while suspended; restore only during
   MoveNext/MoveNextAsync continuations. Exception filters and finally replacement
   use JS-EXCEPTIONS, never a separate ad hoc iterator protocol.
6. Expose Iterable/AsyncIterable adapters through JS-C06 with explicit copy/view
   and disposal rules. A native early return calls the managed disposal bridge.
   JS generator reuse/current differences are tested before selecting a shortcut.

## Acceptance and cost gates

| Input/scenario | Required result |
| --- | --- |
| Iterator logs start before first yield; create then break after first item | `created,start,1,dispose`; no start at creation |
| Enumerate same IEnumerable twice and interleave enumerators | Independent position/state and repeatable body effects |
| Current before first/after completion; repeated Dispose | Contract-correct error/state, cleanup once |
| try/finally around multiple yield points, break/exception at each point | Exact pending cleanup set and order |
| foreach captures 0,1,2 versus for captures | Fresh `[0,1,2]` foreach captures, no shared-cell regression |
| `ref foreach` over span and readonly iteration | Mutates original for ref, rejects forbidden writes for readonly |
| Async iterator with canceled combined token and await using | Correct token/error, DisposeAsync completes and cleanup order preserved |
| Native JS for-of/for-await-of breaks through an adapter | Managed enumerator disposal invoked once |
| Invalid iterator syntax/ref suspension | Original compiler diagnostic or KJSIR lifetime error, no malformed state machine |

Future commands: `dotnet test tests/JavaScript/Iterators/Iterators.Tests.csproj -c
Release --disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs
--suite iterators --configuration Release --require-generated`.

Streaming iteration has O(live iterator state) memory, not O(total sequence
length). Yielding one value does not copy the remainder of a sequence. No extra
Promise on synchronously completed MoveNextAsync fast paths. Disposal releases
captured resources and cancellation registrations. Record state/frame counts and
measure large/infinite-prefix sequences to detect accidental eager materialization.
Proposed regression gate is 15% against the same correct iterator baseline,
separately for array/span fast paths and general interface enumeration.

## Result and review

Record state/cleanup coverage and generated source provenance. The manual SV-04
single-yield model is only starting evidence. Shared project/graph registration
remains foundation/coordinator-owned.
