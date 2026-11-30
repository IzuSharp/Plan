# ORM-FOUNDATION: Implement the fixed shared surface and module ownership

Status: `planned_candidate`; product implementation remains unauthorized.

Use the immutable Design commit in `../implementation-graph.json`, contracts v0.4.0,
and `docs/korda-orm/implementation-spec.md`. The packet fixes implementation work;
contradictions return to the contract owner before changing an interface or policy.

## Consumer archive

Use the [single public package boundary](ORM-PACKAGE.md#public-release-boundary).
Record the exact `Korda.Orm` archive and its input fingerprint for public
consumer evidence. The per-component fixtures and four provider profiles remain
independently verifiable. Final consumer examples use one Korda.Orm reference.

## Inputs and gate

Start only after the user accepts the paired Design/Plan revisions and authorizes
product changes. There is no historical R/D/A/B prerequisite. Read the current
product AGENTS, CONTRIBUTING and `eng/ci/modules/README.md`; preserve existing
products. This task implements the specified data contracts and project seams.
It does not select an execution backend, invent public API names, or defer those
choices to the other task owners.

Normative inputs: implementation-spec §§1–9; contracts ORM-C01–C09;
`mature-execution.md` public Runtime protocol; `generation-integration.md` schema,
mapper and analyzer-host contracts; the six execution/provider task signatures.

## Exact files and initial ownership

| File / directory | Deliverable |
| --- | --- |
| `src/Orm/Contracts/Korda.Orm.Contracts.csproj` | net11.0/C#15, nullable, deterministic, XML, BCL only; no driver/Dapper/Roslyn reference |
| `src/Orm/Contracts/{Identity,SqlTypeDescriptor,Field,Condition,Query,Projection,ParameterValues,ParameterLayout,ResultShape,Diagnostics}.cs` | Immutable data handles and the exact shared signature surface from Design |
| `src/Orm/Contracts/{SqlArray,JsonText,JsonbText}.cs` | Shared readonly array/JSON/JSONB carriers in namespace Korda.Orm with the value/ownership rules of [ORM-ADVANCED-TYPES](ORM-ADVANCED-TYPES.md). Test their defining assembly and portable CLR identities, array snapshot isolation, JSON null and invalid input using Contracts alone. |
| `src/Orm/Contracts/Nodes/` | Shared immutable node records/tags listed by Design; records carry data, not SQL emission or I/O |
| `src/Orm/Contracts/AssemblyInfo.cs` | Exact named friend assemblies from implementation-spec, including four dialects/AdvancedTypes/Nested/Parser/SchemaModel and provider leaves; no wildcard access |
| `src/Orm/*/*.csproj` and Dialects/Providers leaf project files | The fixed project/reference map; later implementation owners fill their scoped sources |
| `tests/Orm/Contracts/Surface.Reference/` | A compile-only reference declaration of the reviewed public surface for positive/negative API fixtures; never packaged or executed as a working library |
| `tests/Orm/Contracts/Program.cs`, `verify.py` | Native data-contract assertions plus positive/negative compiler fixtures |
| `Korda.slnx`, `eng/ci/modules/orm.json` | Initial project membership and actual path/dependency registration; ownership transfers to ORM-CI after this task |

Foundation creates project files once. It does not create placeholder successful
executors, renderers or database tests. A not-yet-implemented module has no passing
behavioral acceptance entry. Its independent owner compiles against the shared
Contracts and its own implementation; integration waits for real peers.

## Ordered implementation

1. Copy the declared names, generic constraints, nullability/default values and
   accessibility from Design. Core data handles remain in Contracts; Fluent
   operators are Language extension methods; rendering/binding extensions live in
   Rendering. Do not put partial classes in different assemblies.
2. Add immutable record descriptors, NodeKind and node data records with exactly
   the ordered fields in Design. Every collection constructor copies to an
   ImmutableArray. Construction validates empty IDs, negative facets, duplicate
   ordinals and malformed names before publishing a usable descriptor.
3. Allocate new runtime DSL SlotId and RelationId values with Interlocked.Increment.
   Keep the specified public readonly record struct value constructors; generated
   and declared template metadata require that public surface. The constructors
   are not an unforgeable capability. Runtime handles own allocated process
   identities; generated normalized ordinals are local to one frozen template.
   A raw metadata ID from another template is not a bindable Param handle.
   Neither form is a schema ID or emitted SQL name.
   Two parameters with the same label must still receive distinct IDs. Include
   TableKeyDefinition and both Table.Define overloads from Design; freeze ordered
   key columns, reject empty/duplicate columns and multiple primary keys, preserve
   metadata through As, and keep expression/partial keys outside proof eligibility.
4. Implement typed `BoundValue<T>` cells and the generic visitor protocol from
   ORM-EXECUTION. ParameterValues.Build consumes a builder once and freezes its
   lookup/array; With returns an independent replacement snapshot; Add rejects a
   duplicate. SqlType<T> carries the exact nullable snapshot callback from Design;
   Contracts calls it at capture and never resolves a Types registry. Input and
   returned NULL checks precede/follow that one call. Missing/throwing policy is
   BIND-005; required NULL is BIND-004. Frozen cells are not recopied by Bind/Merge.
   List inputs enumerate once and copy each element through its declared policy.
   Never store an active DbCommand, reader, driver type or unbounded runtime type factory here.
5. Put one shared atomic InvocationState inside each BoundCommand. Expose only the
   internal admission seam to Execution; copying a public record must not create a
   second token. Templates remain reusable, and Bind creates a new invocation.
6. Add the eight public-product project/dependency records specified by ORM-PACKAGE;
   no internal assembly gets a separate tiny NuGet package. Core has no Dapper
   dependency; Execution owns the one shared Dapper.AOT-backed runtime assembly.
   Record the eight orm-package-* aggregates and their includes/depends in orm.json.
   FND-28 verifies their exact public IDs and owned dependency graph. Activate
   executable package registration in the change that delivers its real packer,
   consumer and required product inputs. The existing runner schedules a package
   immediately when its public ID is registered. Keep the ordinary Contracts
   verification enabled as soon as its executable fixtures are present.
   Commit the NuGet-generated lock beside each new project for locked CI restore.
7. Register source/test roots and literal ProjectReference dependencies using the
   existing registry format. Use the CI packet's module IDs and command arrays.
   Put the complete Foundation verification command on the test-only
   `orm-foundation-tests` module. Register its source and project inputs as
   specified in ORM-CI. The `orm-contracts` module retains ownership of the pure
   Contracts sources.
8. Compile the exact public declarations and consumer fixtures, then publish/run
   the actual data-contract consumer natively. The reference-only declaration
   compile is a signature check; it does not satisfy a missing behavioral module.
9. Record the shared-contract commit, API baseline and ownership transfer. Dependent
   owners use that concrete commit; a contract change has a versioned coordinated
   patch, not local divergent copies.

## Mandatory fixtures

| ID | Input | Expected result |
| --- | --- | --- |
| FND-01 | Two Param<long> values both named `id` | Distinct SlotId values |
| FND-02 | Mutate caller array after constructing a descriptor/list binding | Frozen contract stays unchanged |
| FND-03 | Copy then replace one ParameterValues slot | New snapshot changes; original does not |
| FND-04 | Builder Add same SlotId twice | KORM-BIND-002; no partially frozen value set |
| FND-05 | Field<long>.Eq(Param<string>) | Compile failure; no implicit object widening |
| FND-06 | Matching Field<long>/Param<long> and nullable long slot | Positive consumer compiles |
| FND-07 | Concurrent identity allocation, 10,000 IDs | All unique; no reliance on labels |
| FND-08 | Contracts dependency closure | No Dapper, provider, Roslyn, hosting or old native engine |
| FND-09 | Same BoundCommand admission token claimed twice | First succeeds; second fails; new template Bind has a fresh token |
| FND-10 | All declared project edges | No cycle; unrelated provider absent from each leaf closure |
| FND-11 | Table.Define with a nonpartial key; alias twice; mutate input key array | Aliases have distinct RelationIds and equal frozen key metadata; original array mutation has no effect |
| FND-12 | Empty/duplicate key columns or two primary keys | KORM-TYPE-001 before exposing a Table; manual keys remain declared assertions, never an implicit database query |
| FND-13 | External `new Table(...)` or a user subclass of TableLike | Compile failure; only Contracts-owned handles can create relation identity and immutable nodes |

## Local validation, integration and stop

Create the maintained `tests/Orm/Contracts/verify.py` entry to compile the positive
and negative fixtures, publish `Korda.Orm.Contracts.Tests.csproj` with
`dotnet publish -c Release -r linux-x64 -p:PublishAot=true`, and execute the produced
native binary. Assert RuntimeFeature.IsDynamicCodeSupported is false. Use the
repository's actual toolchain and lockfile conventions; outputs stay under artifacts.
Run `python3 eng/ci/worker.py check-index` and inspect
`python3 eng/ci/impact.py origin/main --output artifacts/orm-plan.json`.

Acceptance requires the actual shared data contracts and the listed fixtures,
not complete queries or databases. Stop after the reviewed foundation commit and
ownership handoff. It does not authorize beginning another task, merging or publishing.


## Third-round shared compiler and coverage declarations

The retained third-round ORM-C01–ORM-C08 additions (originally version0.3.0),
compile-time-design and precompile-coverage extend
this task's exact surface. Add Contracts/Compilation/ClrTypeIdentity.cs,
PlatformAssemblyIdentityCatalog.cs, CapturedParameter.cs, ParameterCapture.cs,
SqlPrecompileAttribute.cs and CompiledSchemaAttribute.cs. The last declaration is
exactly the assembly chunk attribute in compile-time-design section4.5, namespace
Korda.Orm; it carries the existing canonical SchemaSnapshot JSON, not a new model.
Update
SqlTypeDescriptor to the exact portable-identity/runtime-payload declaration,
explicit structural equality/hash and metadata-safe ToString. Do not create a
second descriptor or use object as a source-defined type placeholder.

Add all shared extended nodes/handles from precompile-coverage, including
AggregateCallNode, NamedFunctionNode, TableFunctionNode, SQLLambdaNode,
DdlCommandNode and DdlCommand. Row9–22/N declarations follow that document's
mechanical arity/shape rules; old Row1–8 declarations remain compatible. Shared
SqlSemanticBuilder entry declarations belong to Language/Semantics; compiler
MethodBinding/QuerySite/BoundOperation/CaptureSlot/EvaluationStep,
EvaluationGroupInput/EvaluationGroup/GroupResultSlot/GroupResult and
VariantPlan/CompiledSitePlan, ExplicitParameterInput, BindingBoundaryPlan and
OccurrenceTokenBinding records belong to Compiler/Model. The separate BCL-only
C08 request/result records live in Precompile.Build/Protocol and are source-linked
into Compiler; never link Roslyn-bearing C07 models into the MSBuild task.
Add Contracts/Rendering/DialectCapabilitySet.cs and the exact enums/records and
IDialectRules.DescribeCapabilities declaration from precompile-coverage section3.3.
This task freezes their signatures and data
invariants, not their downstream transformation algorithms.

Create Compiler/Korda.Orm.Compiler.csproj and
Precompile.Build/Korda.Orm.Precompile.Build.csproj and add the eighth public package
registration. Compiler is net11 and references the same pure semantic/render/schema
assemblies, never Execution/drivers/business assemblies. The lightweight build task
uses MSBuild and the source-linked JSON protocol; it does not load Roslyn. Add
Korda.Orm.Compiler to the exact Contracts/Language/Rendering friends needed for
metadata-only construction; add no consumer friendship. Register actual linked
schema-emitter inputs and disjoint owner paths from the six new task packets.

FND-14 checks metadata-only descriptor construction, structural equality/hash and
printing without a runtime Type getter. FND-15 checks the runtime identity adapter
against the published canonical byte vectors, including nested generics and
forwarded/public/internal platform types. Actual metadata-driven rendering and
Roslyn/runtime adapter equivalence belong to Render/Frontend/Verify acceptance,
after those implementations exist; they are not hidden Foundation prerequisites.
FND-16 rejects accidental same-name/different-assembly equality.
FND-17 validates initialized/default typed capture tokens and one shared snapshot
algorithm. FND-18 compiles generated public factory consumers against original
Dapper.AOT without internal access. FND-19 checks full extended node/arity signatures
and negative generic cases. Compile the existing typed `Sql.Select` projection
for degrees 1–22 (degree 1 produces `Query<T1>`, higher degrees produce
`Query<Row<T1,...,TN>>`). For each degree also compile a call to the exact
`DmlOperations.Values<T1,...,TN>` INSERT overload from ORM-DML. Explicit
generic arguments exercise its positional field types. Include a mismatched
field carrier as a negative case and a separate `IField[]` consumer for the
runtime-degree overload. FND-20 checks Auto/Require/Off attributes and schema
chunk declarations; FND-21 verifies all compiler/runtime/project directions
remain acyclic and no runtime package acquires Roslyn/EF/build-host assemblies.

The compiled-factory declaration test is a signature check. It does not accept an
unimplemented compiler, renderer, coverage catalogue or provider. Start and
acceptance dependencies remain separate so each new owner can work against these
fixed declarations before the final product is complete.

The final C03/C07 surface also includes ParameterValueConstraint,
ParameterOccurrence.Constraint, ListParameterShape and both template kinds'
ListParameters; the public frozen-token/list-shape helpers; ParameterCapture.Validate;
and CompiledArgumentValidator<TArgs>(in TArgs) supplied before createFactory in
CompiledQuery/CompiledCommand constructors. The validator delegate lets the shared
execution path perform pure Bind checks before codec/factory/mapping preparation.
Foundation implements the Contracts-owned frozen-cell reads, list-shape checks,
ParameterCapture.Validate and ParameterConstraintValidator with the fixed C03/C07
algorithms, alongside their exact declarations and data invariants. These are
pure Contracts behavior; the Types owner consumes them and supplies concrete
snapshot policies and its integration fixtures without acquiring Contracts files.
Render/Frontend/Emit/Execution implement their separately owned algorithms. Add FND-22
five-positional-argument occurrence constructor compatibility plus Constraint
initialization, and FND-23 list-shape/opaque-token/delegate public surface consumers
plus pure missing/type/count/negative-constraint data cases using explicit snapshot
delegates. No renderer, provider or compiler implementation is needed for those cases.


## Fourth-round shared surface and public replay bridges

The current combined contract is ORM-C01–C09 version 0.4.0. Retain the complete
third-round SQL catalogue and rules_version=0.3.0. Compile the new common Execution
surface from implementation-spec section12 and ORM-EXECUTION, Raw signatures from
raw-sql section3, and Batch/ResultReader signatures from execution-batch-results.
Keep ExecutionCommand construction internal, ParameterTarget a readonly single
command/batch-command union, IExecutionArguments internal, and output staging
separate from publication. Include RegisterGenerated and the three-argument
CompiledRowAttribute, CompiledRawBindingsAttribute and static raw binding roots.
The reference-declaration fixture proves exact public accessibility; Execution,
Raw, Batch and MultipleResults owners implement their actual algorithms later.
Do not put ADO.NET/Dapper declarations into pure Contracts or count stub methods
as completed execution behavior.

Freeze these public generated-infrastructure declarations in the Language
assembly, namespace Korda.Orm.Compilation (not in the internal semantic builder):

```csharp
public static class CompiledSqlValues
{
    public static Field<T> FromCaptured<T>(in CapturedParameter<T> value);
    public static Condition In<T>(Field<T> value,
        ImmutableArray<CapturedParameter<T>> elements);
    public static Condition NotIn<T>(Field<T> value,
        ImmutableArray<CapturedParameter<T>> elements);
}
public static class CompiledSqlReplay
{
    public static Query<TRow> Limit<TRow>(Query<TRow> query,
        in CapturedParameter<int> count);
    public static Query<TRow> Offset<TRow>(Query<TRow> query,
        in CapturedParameter<int> count);
}
```

Contracts supplies the internal frozen-cell reuse primitive without Capture;
Expressions owns CompiledSqlValues in its directory, Query owns CompiledSqlReplay
in its directory. Foundation freezes signatures and typed-cell invariants only;
actual AST reconstruction belongs to those owners. Application-generated source
has no friendship and cannot call internal SqlSemanticBuilder. Replay recipes name
the exact accessible overload and preserve original validation/capture barriers.
A missing recipe keeps the whole site on original source and internal coverage
failed. Do not introduce a public arbitrary AST constructor or replay interpreter.

Extend the maintained Foundation suite:

| ID | Required check | Expected outcome |
| --- | --- | --- |
| FND-24 | Independent public consumer compiles every new C09 signature, marker and five replay bridges | No consumer friendship/internal calls; no accidental extra generic constraint or nullable-only overload |
| FND-25 | Caller-mutated scalar/list, repeated opaque token reads, real empty versus absent list and normalized occurrence ID | One original snapshot/enumeration; no recapture or false lookup; retained logical list shape |
| FND-26 | Negative constrained occurrence followed by a throwing session-expression sentinel | Pure validation fails before the later sentinel or any codec preparation; unconstrained same-typed occurrence remains legal |
| FND-27 | Required NULL, nullable bypass, missing/throwing snapshot policy and default/wrong-carrier token | Exact diagnostics and original cause; no provider dependency |
| FND-28 | New project/module/package dependency map | Execution aggregate/core/three leaves are acyclic; only private tool assets cross provider build edges; pure Core stays independent |
| FND-29 | Manual versus generated mapping registration signatures and producer/raw binding markers | One mapping plan/identity protocol; anonymous binding registrar can be rooted without typeof(anonymous) in an attribute |

The fourth-round disposable pure probe passed 36 representative assertions;
it does not pre-accept these final signature or downstream implementation gates.
Keep Foundation start/acceptance independent of unfinished databases/compiler
behavior, while downstream tasks require their real peers before acceptance.

### E05 offset-time integration

Contracts defines the immutable SqlOffsetTime carrier and structural literal payload for E05. Test signed offset seconds, nanoseconds of day and the 24-hour endpoint independently of provider code.

### Q03 PostgreSQL tuple identifiers

Define the immutable Contracts SqlTupleId(uint BlockNumber, ushort OffsetNumber) and the closed TypedLiteral.TupleIdValue alternative for Q03. Reserve structural tag 17 and its little-endian component order in the canonical contract. Check component-wise equality, zero and maximum bit patterns, and isolation from provider dependencies. The Types owner consumes this shared declaration.
