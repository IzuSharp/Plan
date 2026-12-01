# JS-DYNAMIC — integrate dynamic capability and metadata retention closures

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement proposed declaration contracts 0.4.0 from Design `c09ffaf1ddf258f34aebf0e6f445347ba5f84c96`.
The authoritative declarations are `public-contracts-core.md`,
`public-contracts-backend.md` and `public-contracts-ecosystem.md`; selected language
architecture is `compiler-frontend.md` and `language-implementation.md`.
Product implementation remains unauthorized. Linux is the build-host scope.

Start after **JS-FOUNDATION**, which seeds real contract types and project/fixture
registration without domain algorithms. Acceptance requires **JS-METADATA-REFLECTION, JS-EXPRESSION-TREES, JS-DYNAMIC-BINDER, JS-PORTABLE-IL, JS-MODULE-LINK, JS-VALIDATION**.
Use frozen real interface fixtures to begin in parallel; substitute components
cannot establish emitted C# language coverage. This packet owns no graph, registry,
solution-wide edits or another module's source.

## Exclusive paths

- `src/JavaScript/Korda.JavaScript.Library/Dynamic/**`
- `tests/JavaScript/Dynamic/**`
- `tests/JavaScript/Conformance/Fixtures/dynamic/**`

## Narrow integration ownership

JS-METADATA-REFLECTION owns retention analysis/public reflection algorithms;
JS-EXPRESSION-TREES owns graph factories/execution/provider contracts;
JS-DYNAMIC-BINDER owns C# call-site binding/rules; JS-PORTABLE-IL owns dynamic
assemblies/builders/execution. This original packet remains their exact-member
manifest and real combined-runtime acceptance owner. It no longer owns all four
algorithm directories or asks one engineer to design them afresh.

## Integration algorithm

1. Register exact members, generic instantiations, runtime helper dependencies and
   type policies under IRuntimeHelperCatalog. Preserve managed/foreign boundaries,
   source/license pins and declared effects. Publish an exact supported/admitted/
   unresolved member ledger; do not mark a whole family complete from nine sites.
2. Join reflection retention, portable load scopes and linker roots before DCE.
   Runtime-created derived types invalidate closed-world dispatch assumptions.
   Missing previously trimmed members are explicit closure failures, not silent
   fallback lookup. Synchronous reflection/load APIs require prepared dependencies.
3. Exercise generated C# reflection -> dynamic call -> expression -> loaded method
   paths with the same descriptor identity, copy/boxing/location and EH services.
   Normal static code retains no dynamic executor merely because the package can
   supply it. Inspect closure bytes and root reasons.
4. Validate provider failures and API restrictions independently: C# expression
   lambda restrictions, richer API-created graphs, IQueryable translation and
   portable IL verification are different boundaries. Native JS calls remain C06.
5. Preserve capability/RuntimeFeature reports from the resolved profile. No OS or
   native JIT claim is inferred from the portable executor. Record exact native-only
   loader/interop requirements separately from portable code features.

## Acceptance

| Combination | Required result |
| --- | --- |
| Reflection Invoke on ref/out method called from dynamic-selected body | Correct closed target, copy-back and exception wrapper staging |
| Expression calls generated method that uses dynamic checked operator | Exact overflow and shared EH; no eval/Function requirement |
| Runtime load adds a virtual/interface implementation | Retained closure resolves new slot and invalidates unsafe specialization |
| Unknown reflection name without root | Useful link diagnostic, no silent resurrection |
| Static-only sample | Zero reflection/binder/expression/portable-executor closure bytes |
| JS native object accessed by C# dynamic without declared bridge | Managed binder policy; no arbitrary JS property coercion |

```sh
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/Dynamic/Dynamic.Tests.csproj -c Release --disable-build-servers
node tests/JavaScript/Conformance/run.mjs --suite dynamic --configuration Release --require-generated
```

The current bounded reflection/expression and nine dynamic-site experiments are
starting evidence. All child algorithm gates and exact member closures must pass;
mock aliases cannot accept this integration. Report cache/metadata/executor bytes
and sources, adapted tests, generated observations, failed branches and remaining
platform investigations. No production permission is implied.
