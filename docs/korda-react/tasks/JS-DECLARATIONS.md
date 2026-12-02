# JS-DECLARATIONS — normalize source and emitted managed declarations

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement proposed declaration contracts 0.4.0 from Design `ff1d120571ac15e0e197b8bbbda0308d734e60e1`.
The authoritative declarations are `public-contracts-core.md`,
`public-contracts-backend.md` and `public-contracts-ecosystem.md`; selected language
architecture is `compiler-frontend.md` and `language-implementation.md`.
Product implementation remains unauthorized. Linux is the build-host scope.

Start after **JS-FOUNDATION**, which seeds real contract types and project/fixture
registration without domain algorithms. Acceptance requires **JS-IR, JS-VALIDATION**.
Use frozen real interface fixtures to begin in parallel; substitute components
cannot establish emitted C# language coverage. This packet owns no graph, registry,
solution-wide edits or another module's source.

## Exclusive paths

- `src/JavaScript/Korda.JavaScript.Frontend.Roslyn/Declarations/**`
- `src/JavaScript/Korda.JavaScript.Lowering/Declarations/**`
- `tests/JavaScript/Declarations/**`
- `tests/JavaScript/Conformance/Fixtures/declarations/**`

## Ownership and mature sources

Roslyn1324e1d34a0490454837a22370e75bbaeecffb87 MethodCompiler,
SynthesizedRecordEquals/CopyCtor/GetHashCode, union symbols and closure/state-machine
symbols explain actual emitted declarations. The main route consumes their real
synthesis. Runtime deae2e32 Ecma metadata/type-system algorithms define declaration
and signature interpretation. Preserve MIT attribution and adapted test names.

JS-TYPE-DISPATCH now owns constructed descriptors, generic dictionaries, slots,
static storage and type equivalence. JS-CLOSURES-DELEGATES owns capture preservation
and delegate algorithms. This packet supplies their exact definitions; it does not
resynthesize records or maintain another runtime type registry.

## Ordered implementation

1. Join source symbols to actual TypeDef/MethodDef/Field/Property/Event metadata.
   Include implicit constructors, accessors/backing fields, primary captures,
   record/union members, delegate members, display classes and state machines.
   Record generated-parent/source relationships and exact accessibility.
2. Normalize TypeShape, base/interfaces, ordered generic parameters/constraints,
   MethodImplementation pairs and execution flags. Keep custom modifiers ordered
   at their signature paths, including nested generic/function/ref positions;
   they do not become a different runtime TypeId merely by being annotations.
3. Preserve initializers and constructor chain/body identity from actual Emit.
   Mark static initialization triggers and module initializers explicitly.
   An extern/internal-call/runtime body must resolve to an exact registered
   implementation; absent IL is not a legitimate no-op.
4. Preserve record equality/copy/PrintMembers, unions' ordinary managed storage/
   boxing and closed-hierarchy case dependencies. No automatic native union
   erasure or invented Roslyn IsUnion/IsClosed API. React native types are
   explicitly marked C08 policies applied after ordinary declaration semantics.
5. Store type layout/inline-array length, immutable FieldRvaData, constants,
   required/init/nullable annotations, properties/events/attributes and exact
   accessor identity. Do not execute custom attributes to extract their data.
6. Emit signature/type-shape/generic/static-init dependency facts. A private body
   change does not rename symbols; public shape/constraint/case changes invalidate
   actual dependent clients. Reject conflicting binary identities in one scope.

## Acceptance

Compile the declaration fixtures directly with the pinned public Roslyn API and
read their emitted PE through the real declaration normalizer. This test host is
independent of the JS-FRONTEND orchestration: it passes actual Compilation/PE
inputs, compares source and emitted metadata, and exercises the canonical symbol
resolver. It does not replace the normalizer with expected JSON. The declaration
module can therefore be accepted before JS-STATIC-IL-IMPORT; that importer then
uses these real symbols, and JS-FRONTEND accepts the complete marker-to-import
path. This is the actual validation chain, not a deferred integration waiver.

| Input | Expected fact |
| --- | --- |
| Record class and record struct with with-expression | Distinct real copy/equality bodies and correct nominal type |
| C#15 union with int case | Actual Value/boxing/constructor metadata, not TS-style erasure |
| Partial field-backed property and required init member | One final accessor/body, original binding errors retained |
| Explicit I<int>/I<string> implementation | Two declaration/body pairs with exact instantiated contexts |
| readonly ref return with modreq and nested function signature | Ordered modifier paths survive normalization |
| InlineArray and Char RVA containing U+D800 | Exact count/layout and bytes, no scalar replacement |
| Unknown extern/internal-call target | Exact-member diagnostic, no fabricated body |

Future commands:

```sh
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/Declarations/Declarations.Tests.csproj -c Release --disable-build-servers
node tests/JavaScript/Conformance/run.mjs --suite declarations --configuration Release --require-generated
```

One canonical declaration per logical key; preserve source order only where it is
semantic. Metadata normalization is linear in retained declarations/signatures.
Compare complete positive/negative declaration shapes from real source/PE inputs,
including the actual synthesized record/union/state-machine definitions and
bodies referenced by exact metadata identity. Execution of those bodies belongs
to the importer, semantic modules and language-coverage gates. This declaration
result alone does not accept runtime dispatch or all language features.


## Round-three bounded dispatch increment

R3-L05/L07 in Design's language-validation-round3.md imports actual PE MethodImpl
rows and propagates override aliases from base to derived types. A three-level
covariant-return program exposed an incorrect intermediate-body selection
(23 instead of 33); both generated variants pass after the shared dispatch repair.
Do not reduce covariant override identity to GetBaseDefinition or a name match.
The separately owned multi-assembly experiment adds exact scoped descriptor
identity, metadata display names, derived exception construction and explicit
per-module initializer dependencies. Its executed inputs and scope belong to
toolchain-validation-round3.md; single-assembly language counts do not absorb
that corpus. Broader variance/equivalence/layout combinations remain acceptance
obligations, and these research changes do not authorize product implementation.

## Fourth-round saved-field and value-receiver evidence

Design `switch-state-flow-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.
Preserve the actual finite Struct TypeDef and every physical FieldDef, including exact ordinary accessibility and declaration order. Sequential/Pack 0/no declared size, two mutable Int32 fields, no declared value constructor/cctor/static field/interface, and exact metadata-only CoreLib ValueType/Object relations are public declaration facts. Do not infer absence of fields from a demanded subset or silently normalize unsupported PrivateScope/reserved access. The source access finding was corrected before the first build; the present public-field fixture does not independently exercise that negative gate.

Retain direct TypeShape and all FieldSignature dependencies for every owner, signature and caller storage/copy use. Actual and synthetic locals/captures must have the same layout closure. The six current definitions establish their exact two-field shape, not general metadata/layout, generic or constructor acceptance.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round ordinary argument and return value copies

Design `value-copy-boundaries-round4.md` records finite current-core execution
and its remaining source/metadata obligations.

Retain exact ordinary by-value signatures for the public Run(Int32,Int32)->Int32 root and private Pass(Pair,Int32)->Pair. The same fixed PE contains a nongeneric Sequential Pair with two mutable Int32 fields, physical field order and the exact ValueType base; CoreLib contributes metadata only. Preserve full module/type/member identities and all direct layout/signature dependencies when value arguments or returns appear. This publication changes no declaration record or metadata capability.

Do not equate source variables with physical locals: optimized Run has two Pair locals and a retained evaluation-stack result, while Pass has one. The separately captured public locals are a different domain. Wider/nested/readonly/generic values, reference fields, constructors, boxing and interface dispatch remain existing acceptance obligations, without new BCL credit.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original C10 disposal component

Design `c10-dispose-component-round4.md` records the exact original-PE
component, completed independent evidence and remaining acceptance boundaries.

Retain the exact original constructor, instance DisposeAsync and get_CanRead entry selection by pinned PE, MVID, MethodDef and full signature. The five-body closure also includes the actual synthesized MoveNext and SetStateMachine. Preserve nested declaring-owner identity, complete physical field order, readonly flags, optional/default parameter metadata, actual generic constraints, MethodImpl pairs and execution attributes. Seven CoreLib value families and the original state-machine value remain distinct from twenty partial runtime-owned reference policies.

Bodyless interface slots retain MetadataImport and Binary=null, independently joined to their unique physical zero-RVA MethodDefs. The precise empty readonly Sequential/Pack0 VoidTaskResult alone retains DeclaredSize1; this is a metadata fact with no host byte-layout claim. Keep the F01/F04/F05/F06 corrections and the exact `<Module>`/interface routing fixes visible. Declared fields, interfaces or methods are not automatic executable coverage, and public Contracts remain unchanged.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round explicit identity-tree representation

Design `identity-tree-round4.md` records exact structural identities,
completed codec and affected-component evidence, and remaining acceptance gates.

Preserve exact UTF-16 metadata names as TextAtoms and declaring-type ownership as explicit FrameNode children. Type, NestedType, Field and Method keys keep their existing schemas, generic arity, calling convention, signature and static/instance distinctions. Text resembling F1 or JSON is still literal text. A digest accompanies the complete canonical identity and never replaces it. The public Canonical/Sha256 SymbolKey shape is unchanged.

The finite prototype reconstructs nine metadata recipes and binds five to real physical keys, including the nested Dispose state machine and the long constructor. A future declaration/import acceptance must derive keys from the actual PE and preserve exact physical owner/module identity, rather than relabeling old C03 strings. Different internal sorting/ordinals require an explicit full-identity correspondence. This increment changes no declaration coverage, value layout, optional metadata or public ownership contract.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original Memory ReadAsync component

Design `c10-readasync-component-round4.md` records the original component contracts,
completed reference/admission evidence, actual generated execution and separate
result-review gates.

Preserve all four roots and their exact PE/MVID/MethodDef/raw signatures,
including the real Optional/HasDefault flags and Constant metadata on the
by-value CancellationToken parameter of the original ReadAsync body. Metadata
NullConstant for that default is not a runtime null reference or permission to
omit arguments. Physical checked type/default identity must survive body-bearing
and bodyless headers alike; preserve the actual V1 profile rejection and narrow
V2 correction rather than erasing the original flags.

Retain complete fields, metadata order, readonly/layout information and nested
owners for all twelve value families. Constructed uses retain explicit arguments;
they do not acquire fabricated declarations. Keep the original MethodImpl slots,
exception base chains and exact mapped ObjectDisposedException.ThrowIf header.
Public Contracts/C03 and product ownership remain unchanged.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original official Math managed-body selection

Design `math-min-managed-body-round4.md` records the actual selected framework
body, native reference, independent source/build/admission and generated results.
The required next research direction is automatic BCL batches by shared mechanism;
the prepared batch index is not admitted or executed coverage.

Preserve the exact pinned CoreLib assembly/module identity, PE hash, MVID,
System.Math owner TypeDef 0200006b, MethodDef 060005dd and raw signature
0002080808. Its public static Int32(Int32,Int32) header is nongeneric and ordinary
by-value. Retain the original four component roots and their physical metadata
unchanged, including the already reviewed optional CancellationToken declaration.
A declaration identity or an IL digest alone does not authorize a framework body;
the selected managed permission is a separate exact decision.

Mandatory next batch obligation:

Restore the machine index from formal member tables and exact reference-to-runtime
forwarding. Distinguish declaration/accessor rows from distinct MethodDefs;
property/field/event/pseudo rows cannot inflate executable-method counts. Pin
complete signatures and generic contexts. Historical 30,762/380,720 totals remain
documented-not-recounted while the raw graph is absent.

The first manifest is prepared, not executed: 2,048 distinct MethodDefs, including
1,895 managed IL bodies. Preserve the 196 unknown joins and full
physical-identity/context obligations; no author-only index check supplies
admission or execution credit.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Keep physical declaration identity, logical value-field schema and executable constructor/type-initializer closure separate. Normalizing an owner or producing its default field storage does not prove that its initializer executed correctly. Generic ordinary-body selection must inspect applicable metadata and supported mechanisms rather than require a bespoke per-member source certificate. Runtime-supplied, intrinsic and internal-call semantics retain their distinct authority requirements. The all-43 qualification includes four Debug and four Environment roots whose owner .cctor/BeforeFieldInit metadata is present but initializer execution is unobserved. Keep this boundary explicit; do not erase a guard or promote static publication into initializer evidence.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.
