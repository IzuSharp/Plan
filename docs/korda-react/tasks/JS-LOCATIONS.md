# JS-LOCATIONS — implement values, aliases, spans and explicit memory

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C03/05 version 0.1.0 from Design `35a2f96fd5d0f567671989b9daf4d0eb426846ad`,
`runtime-semantics.md`, `compiler-ir.md`, `csharp-target-profile.md` and
`language-coverage.md` F03/F06/F20. Preserve C# copies, boxing, ref lifetimes and
single evaluation; stable unsafe code has an arena-backed implementation track.

Start after JS-FOUNDATION using frozen type-descriptor/IR fixtures. Acceptance
requires JS-FRONTEND, JS-DECLARATIONS, JS-IR and JS-VALIDATION. JS-ASYNC consumes
the lifetime/copy contract without taking ownership of it. Integration tests must
later verify refs and copies across actual generated calls/suspensions.

## Ownership and source basis

| Owned path | Work |
| --- | --- |
| `src/JavaScript/Korda.JavaScript.Lowering/Values/` | Copy, nullable, boxing/unboxing and defensive receiver copies |
| `src/JavaScript/Korda.JavaScript.Lowering/Locations/` | Location capture, ref/out/in, alias and evaluation-order lowering |
| `src/JavaScript/Korda.JavaScript.Lowering/Memory/` | Span/inline-array/arena/layout/pointer/function-table lowering |
| `packages/javascript/runtime/values/`, `packages/javascript/runtime/locations/`, `packages/javascript/runtime/memory/` | Typed boxes/cells/slices/arenas and debug lifetime checks |
| `tests/JavaScript/Locations/`, `tests/JavaScript/Conformance/Fixtures/locations/` | Generated value/ref/layout fixtures and negative lifetime cases |

Use Roslyn source `1324e1d34a0490454837a22370e75bbaeecffb87`, DS-06
TransformCompoundAssignmentLHS/instance compound operator, DS-07 object/with
creation, DS-09 foreach; Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`,
Nullable.cs and EqualityComparer source. Normative pointer/layout/ref rules are
DN-S unsafe-code/conversions/variables and the accepted ref-safety specs. Public
Operation.None recovery is owned by JS-FRONTEND, not duplicated here.

## Ordered algorithms

1. Make each assignable storage explicit: local/capture cell, field, constructed
   static field, array/span element, ref dereference or arena slot. Capture
   receiver/index expressions once in source order before load/store/ref passing.
2. Insert CopyValue at by-value boundaries and defensive readonly receivers.
   Recursively copy value fields, retain reference fields, and resolve generic
   copy behavior through descriptors. Escape/alias analysis may later remove a
   copy; default object reuse or recursive deep clone is invalid.
3. Box a copied value into a distinct typed object; exact unbox/type checks follow
   the requested operation. Nullable absent boxes to null and present boxes T.
   Use an explicit presence representation when a nullable sentinel can collide.
4. Preserve ref aliases across arguments/returns/reassignment, readonly rights,
   out initialization, scoped lifetime and ref fields. Property access is a call
   unless the bound accessor returns a reference. Lower compound assignments with
   the selected getter/operator/conversion/setter sequence.
5. Implement spans as owner/type/offset/length slices, with readonly and lifetime
   facts. Array-backed spans alias the original elements; inline arrays have a
   compile-time length. Bounds failures are managed exceptions.
6. Implement explicit byte arenas with layout/alignment/endian policy, stackalloc
   lifetime and pointer arithmetic. TypedReference stores location + descriptor.
   Managed function pointers use typed table entries; unmanaged conventions and
   arbitrary OS addresses require declared host adapters and precise diagnostics.
7. Lower single-agent lock reentrancy and shared-buffer atomic operations through
   the declared B16 capability. Do not pretend worker agents share arbitrary JS
   object identity. Blocking restrictions attach to specific host operations.

## Acceptance and cost limits

| Fixture | Required outcome |
| --- | --- |
| `struct S{public int X; public List<int> L;}`; copy, change X, append L | Original X unchanged; both observe the append |
| `object a=42,b=42;` | ReferenceEquals false; Equals true; wrong-type unbox throws |
| `int? n=null,z=0; object? a=n,b=z;` | a null, b an Int32 box |
| `Alias(ref x,ref x)` sets first to 2 then adds 3 via second | x = 5 |
| `a[Next()] += F()` with trace | Next executes once; receiver/index/getter/operator/setter order matches .NET |
| `in S` calls a mutating instance member | Defensive copy prevents mutation of readonly original |
| Span slice writes and `ref foreach` | Original backing storage changes; out-of-range access throws |
| `int* p=stackalloc int[2]; p[0]=7; return *(p+0);` | Arena-backed result 7, no native process address assumption |
| Ref escapes local or survives a forbidden await | Original Roslyn lifetime diagnostic; transformation cannot weaken it |
| Native calling convention/address without adapter | Source diagnostic names exact ABI/capability; no generic ban on unsafe syntax |

Future commands: `dotnet test tests/JavaScript/Locations/Locations.Tests.csproj -c
Release --disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs
--suite locations --configuration Release --require-generated`; the suite
on Node and browser, plus worker atomic cases where enabled. Adapt relevant
CodeGenStructsAndEnum, compound-assignment, ref-safety and span tests by exact test
method/source pin with IL-only assertions replaced by behavior oracles.

No allocation for an ordinary nonescaping scalar location. At most one shared cell
per escaping storage activation, not per ref argument. Copy cost is proportional
to the value layout and never to referenced graph size. Slice indexing/alias
loads are O(1); debug lifetime checks can be removed only after proof. Arena
allocation/release counters must balance on normal, return and exception exits.
Helper reachability tests ensure an Int32-only program does not retain memory,
boxing or span modules.

## Result and review

Record actual generated fixtures, lifetime/alias counterexamples, source ports and
host-specific boundaries. SV-04 currently proves only manually lowered minimal
cases. The coordinator owns Plan registration/graph and shared project files.
