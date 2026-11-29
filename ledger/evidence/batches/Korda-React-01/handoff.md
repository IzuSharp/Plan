# Korda-React-01 maintained handoff

Status: research in progress. Revision 0.1, 2026-11-29.

## Authoritative scope

Read [research-plan.md](research-plan.md) first. The task is a new, independent
modern C# JavaScript compiler/ecosystem study with Kotlin/JS + Kotlin Wrappers as
the minimum capability reference and a full, independently inventoried C# target.
React uses one declarative, strongly typed Props API; React Fluent Builders are
not the primary or an equivalent maintained authoring surface.

Only Korda-Design and Plan may be modified on `task/Korda-React-01`. Product Korda
is read-only. No main push, automatic merge or production implementation is
authorized. All future delivery tasks are candidates, not authorized work.

## Repository checkpoints

| Repository | Starting main | Task branch / PR |
| --- | --- | --- |
| IzuSharp/Korda-Design | ca66e1150122377a893d44b0c6456cabaa2e4233 | task/Korda-React-01; no PR yet |
| IzuSharp/Plan | ab712769a54d1870a73c07f2b8f356aa4821d545 | task/Korda-React-01; this is the initial publication |

The commit containing this handoff is identified by Git history; no self-referential
commit hash is invented. Subsequent checkpoints record the actual prior published
commit and the exact Design version consumed by the plan.

## Confirmed conclusions

- Startup branch/PR lookup found no existing Korda-React-01 checkpoint.
- Both repositories grant read/write access. Latest main snapshots above were
  used to create independent task-named worktrees.
- Existing history and the ORM direction remain separate from this study.
- Plan startup documents match the existing prose classification and need no CI
  change. The independent graph mechanism already exists and should be reused.
- No compiler route, runtime, stable language version or Props type representation
  has been accepted yet. Verify releases and source before deciding them.

## Research state

| Area | State | Next evidence |
| --- | --- | --- |
| Kotlin/JS and complete capability baseline | Pending | Verified release, pinned compiler/stdlib sources and tests |
| Roslyn, C# semantics and minimal runtime | Pending | Route comparison and differential experiments |
| TypeScript, interop, npm and Props | Pending | Real checker/library and React experiments |
| Full Stack, shared logic and tooling | Pending | Serialization, filtering, build and debugging experiments |
| Design, detailed task graph and review | Pending | Stable contracts, source ownership and independent review |

## Evidence and reproduction

Formal evidence belongs under the independent Design direction and records pinned
sources, meaningful conclusions, environment and concise reproduction instructions.
There are no technical experiment results at this first checkpoint. Do not infer
validation from the plan's existence. Temporary work is deliberately not preserved
in Git; recreate tools and upstream sources from the formal pinned instructions.

## Next work and parallelism

After this initial plan/handoff commit is pushed, start up to three independent
research agents alongside the coordinator. Separate Kotlin/compiler, C# semantic
frontend/runtime, and TypeScript/npm/React work; coordinate Full Stack, tooling,
document contracts and review. Tool availability must be checked before claiming
local execution. No technical dependency requires these independent source studies
to run serially.

Maintain this handoff after every meaningful source, experiment, design, planning
or review milestone. Save only maintained progress, decisions, evidence pointers,
actual repository commits/PRs and continuation work. No raw output, agent reports,
temporary environment state or execution recovery cache belongs here.
