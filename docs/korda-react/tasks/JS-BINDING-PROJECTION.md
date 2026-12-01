# JS-BINDING-PROJECTION — Semantic TypeScript-to-C# projections

Status: `planned_candidate`; implementation authorization: `not_authorized`.
Design revision: `f10b12afe0a182a6996b892bf0b8686486a999d8`; JS-C07 wire 0.3 in Design
`docs/korda-react/public-contracts-ecosystem.md` and
`interop-implementation.md`. The complete shared declarations are authoritative.
This task implements projection algorithms; it does not define another graph.

## Dependencies and exclusive scope

Start dependency: JS-FOUNDATION. Acceptance dependencies: JS-BINDING-IR,
JS-TS-EXTRACT and JS-INTEROP. Work can start from the frozen shared graph and
conversion contracts. Final acceptance consumes real normalized Checker graphs
and the actual optional-write analyzer. It does not depend on
JS-BINDING-GENERATOR: its independent C# compilation fixtures exercise the
projection result without requiring the complete source-generator/package driver.
JS-BINDING-GENERATOR consumes this task in the opposite direction.

Own `src/JavaScript/Korda.JavaScript.BindingProjection/`,
`tests/JavaScript/Bindings/Projection/`, and
`tests/JavaScript/Conformance/Fixtures/binding-projection/`.
JS-BINDING-IR remains the sole owner of
`src/JavaScript/Korda.JavaScript.Contracts/Binding/`; JS-INTEROP owns native
conversions and KJSI1203. Do not edit the Checker adapter, C# naming/emission
driver, React facade, npm library corrections or shared conformance runner.

## Concrete input and output

`Project(BindingGraph graph, ImmutableArray<ClosedProjectionRequest> requests,
ProjectionPolicy policy, CancellationToken cancellation)` returns an immutable
projection model, specialization requests and diagnostics. The projection model
contains source `BindingTypeId`/`BindingSignatureId`, the proposed C# type/member
shape, exact native property key, separate read/write/presence rules, generic
constraints, required adapter IDs and origin chains. It contains no Roslyn syntax
tree and no printed TypeScript expression used as semantic input. Its serializer
version, policy hash and input graph/options hash participate in caching.

The implementation's closed projection variants include scalar, literal family,
explicit native unknown/any, array ownership, typed union, structural view,
delegate/callable object, tuple/indexer, generic parameter/instantiation and
dependent key witness. Deferred relations are explicit requests, never successful
object/dynamic substitutions. A failed root cannot publish a success manifest.

## Exact mature code and reuse

TypeScript 6.0.3, Apache-2.0,
`050880ce59e30b356b686bd3144efe24f875ebc8`:

- `src/compiler/checker.ts`: `getTypeOfPropertyOfType`, `getTypeOfAccessors`,
  `getWriteTypeOfAccessors`, mapped/conditional instantiation and signature APIs.
  Query the real Checker for closed types; do not transplant its private objects.
- `isValidNumberString`, `isValidTypeForTemplateLiteralPlaceholder`,
  `inferTypesFromTemplateLiteralType` and
  `inferFromLiteralPartsToTemplateLiteral`: preserve tested literal membership,
  including finite-number lexical cases and delimiter choices.
- `src/compiler/utilities.ts:isValidBigIntString`: scanner-backed bigint lexical
  acceptance. A translated validator must retain its notice, source SHA and
  adapted positive/negative tests; JavaScript BigInt parsing alone is insufficient.

Karakum alpha.133, Apache-2.0,
`64c35307615e4a8b45af736cbb1a2c6afbf8861c`, its mapped-type, declaration-merging
and TypeScript service plugins provide extension/provenance patterns. Its broad
Any fallback is not adopted. Kotlin Wrappers 2026.11.5
`8b01510fcad3e6dc985fdc759f5f52e3a9ca3f40` actually uses TypeScript 6.0.3 in the
inspected generator locks; a package name containing `7` is not proof of a TS7
Checker API migration. Roslyn 5.12.0
`1324e1d34a0490454837a22370e75bbaeecffb87`, MIT, is the real C# compilation oracle.

## Algorithms

1. Intern a projection before visiting its children. Key it by canonical graph
   identity, closed arguments, selected members and projection policy. Keep
   recursion finite and retain distinct unique-symbol keys even if display names
   coincide. Parameter scopes and substitution environments are explicit.
2. Preserve `CanOmit`, `ReadType` and `WriteType` independently. A required
   `string | undefined` remains required. An optional string getter permits
   undefined while its write rule forbids explicit undefined under exact optional
   semantics. Asymmetric accessors retain their independent declared types.
   Index signatures do the same: unchecked reads include undefined while writes
   retain the declared value domain. Emit a read indexer plus typed SetIndex when
   C# cannot express the two accessor types. Readonly indexes omit the write
   operation; native-array views preserve out-of-range presence.
3. Evaluate a closed mapped/conditional/keyof/index/infer relation by issuing a
   synthetic alias through the actual Checker service. Construct that alias with
   AST factories. Preserve distributivity, modifiers, remapped keys, variance,
   constraints, recursive references, overload order and expansion provenance.
   Unbound relations keep symbolic nodes and a concrete specialization request.
4. For a closed shape and `K extends keyof T`, produce
   `JsPropertyKey<TShape,TValue>` witnesses. Each witness names a real property
   key and result projection. `Pick<TValue>(witness)` cannot infer an arbitrary
   TValue from an unvalidated string. Numeric and unique-symbol keys remain
   different key kinds; heterogeneous index signatures retain their constraints.
5. Represent finite literal families by typed immutable native handles with
   controlled construction. Represent overlapping object unions with explicit
   alternatives and guards; preserve native discriminants and original C# value
   semantics. Neither C# 15 union syntax nor a common base class proves erasure.
6. For open template-literal families, retain structured literal segments and
   interpolation operands. Use source-derived literal membership algorithms for
   validated constants/runtime factories, not regex over `typeToString`. Nested
   unions, boolean/null/undefined, number/bigint and string mappings have explicit
   rules. A symbolic proof failure requests specialization or reports KJSB12xx.
7. Project callable objects and constructors separately. Retain `this`, readonly
   properties, overloads, optional/rest/variadic tuples and predicates. An explicit
   upstream any stays labelled any; it never propagates merely because projection
   is difficult. Propagate native conversion and lifetime requirements to C06.
8. Run cancellation/budget checks between expansion nodes. Return the complete
   source relation and expansion path on error. A versioned package correction
   may change an upstream declaration only before this stage with a recorded
   applicability proof; this module contains no MUI/TanStack/Zod name switches.

## Mandatory input/output and diagnostics

| Input | Expected projection or rejection |
| --- | --- |
| ``{ [K in 'save'\|'close' as `on${Capitalize<K>}`]?: (x: Values[K]) => void }`` | Two exact callback properties with numeric/string payloads and distinct read/write presence |
| `T extends Promise<infer U> ? U : T` with Promise<number>, string and a union | Checker-derived number/string/distributed alternatives; original relation retained |
| Unbound conditional without a proven generic representation | KJSB1201 plus closed-request repair; no Any/Object facade |
| `Box<{id:number;name:string}>.pick<K extends keyof T>(K):T[K]` | Numeric Id and string Name witnesses; wrong witness/result assignment fails actual C# compilation |
| Read getter string; write setter string or number | Getter remains string; setter accepts the declared union; boolean fails |
| Number dictionary and readonly number dictionary under unchecked reads | Optional numeric read; typed numeric SetIndex only on mutable; wrong Undefined/string writes fail actual C# |
| Recursive tree and mutually recursive generic nodes | Finite named references and stable identity; no expansion overflow |
| Optional string, required undefined union and nullable string | Three different descriptors and actual required/init/undefined-write negatives |
| Variadic tuple, readonly tuple and overloaded callable | Ordered parameters/overloads and exact tuple element kinds; invalid arity/type rejected |
| Number/bigint template families and separator edge cases | Membership agrees with pinned Checker, including rejected NaN/Infinity and bigint separators |
| Two same-display-name unique symbols | Different generated witnesses and native keys; no text-key collapse |
| Literal/union refinement with unsupported ambiguous shape | Origin-rich KJSB12xx and explicit adapter/projection route |

## Validation, provenance and costs

```bash
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/Bindings/Projection/Korda.JavaScript.BindingProjection.Tests.csproj -c Release
node tests/JavaScript/Bindings/Projection/compare-checker.mjs
python3 tests/JavaScript/Bindings/Projection/compile-consumers.py
node tests/JavaScript/Conformance/run.mjs --suite binding-projection --configuration Release --require-generated
```

Reconstruct the round-two baseline: ten valid/two invalid closed requests,
186 literal membership comparisons and thirty independent C# positive/negative
consumer cases, then add actual declaration roots for MUI, AntD, TanStack,
React Router, Zustand, Redux Toolkit, form/validation and chart packages.
Record each package version/integrity and each projection's source hash. These
metadata/C# compilation lanes do not count as generated-JS runtime success;
JS-NPM-CONFORMANCE and JS-REACT-ECOSYSTEM accept that separate obligation.

Track unique visited graph edges, memo hits, expansion depth, source/declaration
bytes, cold/warm time and peak memory. A no-op request returns the cached immutable
result; changing one argument invalidates its dependency closure. Termination and
determinism are hard gates. Never meet a budget by widening a failed type.

## Third-round tuple projection and execution baseline

Design R3-N03 connects 65 Checker roots to 77 generated C# declarations, 25
positive/negative C# consumers and 21 actual tuple scenarios per emitted variant.
Generate legal-arity constructors, read types including optional undefined and
write methods using the declared write domain. Required undefined is not omitted;
readonly views expose no setter. Resolve fixed suffix indices from actual rest
length, including empty rest. A rest-destructuring result is a declared snapshot,
not a hidden live view. Retain native tuple identity for direct reads/writes.

Reproduce tuple-union length/element guards and symbol alternatives; do not turn
finite guards into general recursive assignability or invent exclusive tags for
overlapping alternatives. Open variadic relations continue through closed Checker
specialization or a verified generic facade, with an exact diagnostic when no
projection has yet been proved. They are not widened to object/any.


R3-N09 also exercises the existing C07 wire records through an independent typed
consumer before this projection stage. Optional tuple reads are derived from the
declared element type and Optional kind without widening the write domain. Raw
native text retains its explicit UTF-16 carrier until the emitter receives exact
code units. Keep recursive native-handle identity separate from a recursive
assignability proof. Presence-only object union guards are insufficient: the four
actual wrong-tag/member-value negatives must remain rejected. Retain thirty C#
surface checks and the closed-profile diagnostic instead of projecting an open
generic node into Any/Object. Full scope/symbolic validation remains planned.

Independent N09 review found and repaired silent predicate erasure and duplicate
cross-module export overwrite. Keep (module, exact export name) in lookup and
report KJSB2008 when an unqualified request has multiple matches. Pass predicate
kind, parameter index/name and optional target through the private projector
input; unsupported narrowing is KJSB1214. The actual two-module twelve-export
fixture preserves five predicates, successfully projects seven ordinary roots,
and compiles two distinct same-name source facades. Do not reject all valid
module or predicate transport merely because a particular C# projection is absent.

R3-N10 exposes a concrete optional-object write gap not accepted by the earlier
tuple checks. CounterPatch's optional read is JsOptional<double>, but its actual
write domain is double. Generate a separate SetCount(double); do not let an init
accessor reuse the read domain or exempt CanOmit from asymmetric projection.
Preserve absent own properties and reject explicit Undefined writes in actual
C# consumers. Also preserve the effective calls and optional properties of the
closed StateCreator intersection; emit a typed delegate factory only for the
proved single-call policy, with no public empty-object constructor. Keep exact
merge/replace overload and literal domains. The two error-free TS/native number
declaration violations are explicit runtime-domain rejections, not successful
value-equivalence scenarios.

## Fourth-round open binders and admitted closed projections

Design `npm-round4-validation.md` R4-N01–N04 adds research against the shared
807-type aggregate candidate 0.4.0 and C07 wire 0.3. Keep this task
`planned_candidate`; no product authorization follows from those probes.
GenericAliasType retains the declaration's symbol, scope, ordered parameters and
target. The actual Checker erases unused Phantom parameters from its number body,
so body traversal cannot substitute for declaration binding. Preserve nominal
alias identity separately from structural result identity and reject 0.3 on a
0.2 reader before reading new kinds.

Retain the 16-root/83-type/27-scope open fixture, 31 negative controls and ten
source variants as reproducible inputs. Keep infer true/false branch scope,
repeated inference, nested generic callbacks, mapped key binding, earlier-parameter
defaults, nominal recursion and unused arity. Binding diagnostics for these
controls use KJSB1160–1184; old experimental KJSB24xx labels are historical only.
Reference validation includes unreachable table entries and explicit signature
receivers. Same-owner binder revisits are idempotent; foreign owners still fail.
Canonical identity must use the specified ordinal UTF-16 JSON encoding, including
non-BMP declaration names and lone-surrogate native literals.

The actual 18 closed AST requests now pass through a separate public 50-type C07
graph and independent typed/hash admission before C# facts are exported. The
29 Checker objects reduce to 28 value classes, with one named recursion anchor.
Mapped readonly comes from the effective expanded TypeNode, not a missing or
outdated source property modifier. The finite output has four shape classes,
nine literal carriers and 18 facade methods; the two independently installed
packages retain the open-to-closed source relation. Fifteen positive/thirteen
negative C# compilations, fourteen TS6/TS7 consumers and sixteen native .NET
observations are separate lanes. They do not execute generated JavaScript.

The readonly optional constructor profile covers a finite literal subset and
retains complete read/write/presence facts. General creation domains, asymmetric
accessors, open generic callables, full ClosedProjectionRequest service transport,
merged declarations, intersections/indexers and resource/cancellation behavior
remain explicit work. Do not erase an unresolved relation or infer a general write
rule by stripping undefined from a readonly read. Next mature-package requests
must establish their own exact source/version and native-runtime evidence.

## Real Zod and private-facts admission increment

Design R4-N05 extracts 14 actual Zod 4.6.7 schema input/output roots into 40 public
C07 types from 171 tracked inputs, then independently admits 26 projected values.
Preserve the distinct input/output domains of transforms/defaults, exhaustive
record keys, partial/required mapping, readonly members and explicit null.
Ordinary Zod optional permits present undefined; exactOptional retains CanOmit but
forbids that write. Keep the independent write domain, including its complete
undefined union, and represent omission separately. The actual two-compiler
TS2375 and generated C# CS0029 exact-optional negatives are mandatory regressions.

A private projection fact file cannot prove its own admission with a success flag
and copied graph hash. Bind it to the precise typed consumer result; the research
bridge now reruns the fixed consumer and compares output bytes before generation.
Retain its actual string-to-number fact mutation refusal. The original R4-N04
consumer/producer and 0.0.4 package bytes remain frozen; its added bridge guard is
a separate increment, not a silent replacement of the old artifacts.

Pass exact native keys and all read/write/presence facts to JS-BINDING-GENERATOR.
Its emitter owns collision-free managed names, escaped parameters and mutable/
readonly carrier surfaces across the complete type, method and member scopes.
R4-N05's real case-distinct/keyword/mutable-array counterexamples and keyword,
carrier-name and facade-container root aliases must compile after projection; do not drop a property or broaden
its type to avoid an emission failure. The 24 TS and 28 C# baseline consumers,
plus separate exact-optional positives/negatives, are data-projection evidence.
The 22 original-library Node observations belong to the native lane; they do not
prove C06/C03 execution or a general open-library facade.


## Zustand selector overloads: additional implementation prerequisites

Design `npm-round4-validation.md` R4-N08 extends the research boundary to one real
Zustand 5.1.0 nonempty `subscribeWithSelector` mutator endpoint. This task remains
`planned_candidate`; the research facades have no foreign-call implementation.
Consume the actual public 25-type/12-signature/15-scope/three-alias graph and
preserve the generic method's U through selector return, both listener inputs,
options and both equality inputs. The upstream parameters with the same spelling
in Write or StateCreator are different owners. Number, string, record and
function examples do not authorize universal runtime generic projection.

The projection model must retain optional argument, optional property read and
exact-optional property write as separate domains. R4-N08's optional options
argument admits explicit undefined or omission; its local C# representation is
an absent JsOptional<SubscribeOptions<U>>. Property reads include undefined, but
the declared writes are bool or Func<U,U,bool>. Some(JsUndefined) is a C# negative;
an undefined property initializer is TS2379. Keep CanOmit independently from the
write domain. Resetting a local presence carrier to default is a data-shape
operation, not proof of a foreign setter, property deletion or actual omission.
R3-N10's native-facing SetCount rule and R4-N05's explicit-undefined unions remain
unchanged. The eventual foreign route needs its own executed presence/conversion
policy; data-carrier compilation cannot discharge it.

Do not equate the accepted TS and C# callback source sets. The real TS listener
accepts a fewer-parameter, value-returning function, and a two-parameter arithmetic
return, for a void callback. Matching C# expressions produce CS1593 and CS0201;
a suitable two-parameter statement/block lambda compiles. Preserve public void
unsubscribe semantics even though the original JavaScript callback happens to
return Set.delete's boolean. Local managed equality delegate execution is neither
an npm call nor generated-C03 execution.

Retain the actual authored overlapping-overload counterexample. Two independent
`<U>` signatures share selector/listener/optional-options parameters; one adds an
optional marker:U. TS6 chooses the first generic overload and TS7 accepts the
call, but the former C# emission builds an assembly whose two-argument caller is
CS0121. Current research conservatively refuses KJSB1201 before source publication
when an accepted arity has equal alpha-normalized C# parameter prefixes. This is
a bounded rejection policy, not implemented general overload dispatch. A future
resolved-overload adapter must preserve source selection and pass actual C#
callers; it must not turn a successful declaration build into a callable-surface
acceptance. Keep two same-named ordinal-zero U owners distinct and retain the
KJSB1173 foreign-binder negative.

Private facts must be bound to the exact public typed consumer result. The fixed
research bridge reruns that consumer and compares output bytes; forged number to
string facts are KJSB1183 without changing existing generated source or DLL.
The original-package graph remains admitted after the overlap guard and its three
generated source/project/metadata files remain byte-identical. This increment
changes no public graph kind or Contracts assembly.

Use the complete Design input matrices as implementation prerequisites: 25 TS
units in each compiler, 27 C# units, 24 managed metadata/carrier checks, and the
separately labelled graph/admission controls. The coordinator independently reruns
that author suite using a new actual generated DLL and checks the loaded identity.
The independent legal-API reviewer contributes two native groups and five
compile-only TS6 witnesses, not another C# or generated runtime route. Keep those
lanes separate. Full assignability, constructors/indexers/intersections, nested
open callable policies, arbitrary middleware combinations, C06 conversion and
actual generated C# invocation remain unaccepted work.

## Fourth-round typed original-package subscription evidence

Design `runtime-native-subscription-round4.md` records the current finite research route.
Project the actual closed plain-subscribe signature into nominal StateListener,
Unsubscribe and StateView types. Preserve caller, ABI-owner and header type
ownership through semantic re-interning. A raw header TypeId that happens to exist
in the imported module is insufficient. Keep TS callback assignability and C#
nominal surface controls separate. StateView currently validates only the native
object carrier; property reads/writes and number/string validation remain open.

This adds bounded research evidence and required implementation behavior; task
status and product implementation authorization remain unchanged.

## Fourth-round native-input failure evidence

Design `runtime-native-input-failures-round4.md` records the new finite execution evidence.
Execute native-to-managed parameter conversions in source parameter order and
finish both before invoking the managed delegate. C01 separately fails current
null and then previous null; one successful first-parameter view does not authorize
body entry after the second conversion fails. This finite object-carrier policy
adds no property-typing, arbitrary structural-conversion or TS-assignability pass.

This adds research evidence and implementation obligations only. Task status and
product implementation authorization remain unchanged.

## Fourth-round managed/native exception composition

Design `runtime-managed-native-eh-round4.md` records the current finite research route.
Declare the reverse state conversion with its real direction, exact managed/native types and unchanged incoming Validate/GetView references. Require the unique corresponding incoming conversion. The separate state.unwrap helper is a real bodyless View_DemoState-to-Object method, explicitly required by the state policy and runtime catalog. Never substitute an inverse helper into the public incoming-reference fields.

Generate real Object-to-Exception wrap and Exception-to-Object restore methods with their exact C05 signatures/effects/dependencies. The runtime-owned exception remains opaque. Preserve the distinction between registered view identity and raw carrier validation: revisiting a revoked Proxy during unwrap would incorrectly move N01's package failure into conversion. The executed cases add no count/label property read/write or arbitrary structural conversion coverage.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round returned-native-callable source and lifetime evidence

Design `runtime-returned-native-failures-round4.md` records this finite source/admission/execution result.
The returned-callable study compiles a real binding PE once from accepted public C07 and then independently extracts bodyless C06 metadata. Preserve actual MethodDef owner, raw signature, flags, zero RVA and MVID; a projection JSON alone is not a physical declaration. This finite subscribe-only projection has nominal listener and returned-callable types, incoming view declarations, five conversions and two callback contracts. It needs no inverse-state helper because there is no outgoing structural-view conversion. Required wrap/restore declarations remain exact real helper methods. The retained Uncompiled source comment is historical and must not replace actual compilation/header evidence.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round pending-cleanup and finite source-control evidence

Design `full-stack-pending-cleanup-round4.md` and `runtime-returned-native-failures-round4.md` §12
record separate native and frozen-core admission evidence.

The source controls retain the exact real bodyless C06/managed binding and do not rebuild or widen its API. Selected-source, selected-output and authored-source relationships must stay joined through actual C07 inputs and physical emission receipts. The positive compiler-copy calibration and five semantic refusals do not create new projection shapes or allow path-name substitution for metadata identity. No TypeScript/C# compilation or generated runtime target is rerun in this study.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.
