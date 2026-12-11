# .NET reliability skills

Agent skills for C# and F# property testing, integration workloads, mutation testing, and runtime failure analysis.

The skills use existing .NET libraries and repository conventions. They do not require a hosted testing service.

## Skills

| Skill | Purpose |
| --- | --- |
| [dotnet-review-inputs](plugins/dotnet-reliability-skills/skills/dotnet-review-inputs/SKILL.md) | Review generator distributions, shrinking, state, and timing |
| [dotnet-reliability-research](plugins/dotnet-reliability-skills/skills/dotnet-reliability-research/SKILL.md) | Discover concrete properties and select suitable test methods |
| [dotnet-feature-workload](plugins/dotnet-reliability-skills/skills/dotnet-feature-workload/SKILL.md) | Build a workload for one feature |
| [dotnet-workload](plugins/dotnet-reliability-skills/skills/dotnet-workload/SKILL.md) | Implement a property from an existing catalog |
| [dotnet-coyote](plugins/dotnet-reliability-skills/skills/dotnet-coyote/SKILL.md) | Explore .NET task schedules and replay a race in compiled code |
| [dotnet-fstar](plugins/dotnet-reliability-skills/skills/dotnet-fstar/SKILL.md) | Prove a contract in F* and call the extracted function from F# |
| [dotnet-mutation-testing](plugins/dotnet-reliability-skills/skills/dotnet-mutation-testing/SKILL.md) | Check whether realistic defects are detected |
| [dotnet-test-setup](plugins/dotnet-reliability-skills/skills/dotnet-test-setup/SKILL.md) | Prepare local hosts and real dependencies |
| [dotnet-test-setup-k8s](plugins/dotnet-reliability-skills/skills/dotnet-test-setup-k8s/SKILL.md) | Prepare a scoped Kubernetes test environment |
| [dotnet-test-audit](plugins/dotnet-reliability-skills/skills/dotnet-test-audit/SKILL.md) | Audit test value and preserve contracts during cleanup |
| [dotnet-test-triage](plugins/dotnet-reliability-skills/skills/dotnet-test-triage/SKILL.md) | Investigate failures using runtime evidence |
| [dotnet-library-documentation](plugins/dotnet-reliability-skills/skills/dotnet-library-documentation/SKILL.md) | Verify version-specific APIs and runtime contracts |
| [dotnet-skills-feedback](plugins/dotnet-reliability-skills/skills/dotnet-skills-feedback/SKILL.md) | Prepare a reviewable issue for this repository |

## Install

### Install in Devin

```sh
devin plugins install TheAngryByrd/dotnet-reliability-skills#plugins/dotnet-reliability-skills
```

In Devin Customize, add the repository `TheAngryByrd/dotnet-reliability-skills` with subdirectory `plugins/dotnet-reliability-skills`.
The subdirectory contains the skills, not the repository instructions.

**Upgrade from a repository-root install**

Remove the existing repository-root plugin first. Devin rejects duplicate plugin names.
Run `devin plugins install TheAngryByrd/dotnet-reliability-skills#plugins/dotnet-reliability-skills`. Start a new session and check that the skills appear.
For organization or other managed installs, replace the root source with the subdirectory source in Devin Customize.

### Install in Claude Code

```sh
claude plugin marketplace add TheAngryByrd/dotnet-reliability-skills
claude plugin install dotnet-reliability-skills@dotnet-reliability-skills
```

### Install in Codex

```sh
codex plugin marketplace add TheAngryByrd/dotnet-reliability-skills
codex plugin add dotnet-reliability-skills@dotnet-reliability-skills
```

### Install with the skills CLI

```sh
npx skills add TheAngryByrd/dotnet-reliability-skills
```

Select the skills and agents you need. Restart the agent if it does not discover new skills automatically.

Each skill is self-contained. Installation does not install .NET packages, change test frameworks, or provision services.

## Use

```text
/dotnet-reliability-research Identify reliability properties in src/ and select suitable tests.
/dotnet-review-inputs Review the FsCheck generators in tests/ for unexplored behavior.
/dotnet-feature-workload Exercise cancellation and capacity limits in our new queue feature.
/dotnet-mutation-testing Check whether the F# parser properties detect realistic boundary defects.
/dotnet-test-audit Review these C# and F# suites for redundant or ineffective checks.
/dotnet-test-triage Investigate this failed run using its logs and minimized counterexample.
```

Start with a focused feature workload, or research the system before building a broader catalog. Review findings before adopting new dependencies or infrastructure.

See the [usage guide](docs/usage.md) for skill selection, C#/F# library choices, and the limits of runtime observations.

## Library and runtime choices

- Reuse the repository's test framework, SDK, and package versions.
- Use FsCheck or Hedgehog for generated cases and shrinking when useful.
- Use `TimeProvider` and `FakeTimeProvider` for code that accepts an injected clock.
- Use Testcontainers or an existing Aspire/Compose environment for real dependencies.
- Use Stryker.NET where the source language, project, and runner are supported. Use isolated manual mutations otherwise.
- Consider Coyote only after checking support for the actual execution path.

Seeded input generation does not reproduce thread scheduling or external systems. A timeout does not prove cancellation. A model-only test does not establish production behavior.

## Verification

```sh
python scripts/validate-skills.py
pwsh -NoProfile -File scripts/verify-examples.ps1
```

The executable [C# and F# examples](plugins/dotnet-reliability-skills/skills/dotnet-feature-workload/assets/examples/README.md) check FsCheck APIs, timer boundaries, and wait-timeout behavior. Their deliberate boundary defects must fail.

These checks validate structure and examples. They do not certify every library integration or guarantee an agent's decisions.

[Repository evaluations](docs/evaluations/README.md) apply the skills to real source with pinned revisions, executable checks, and explicit limits.

The [eval harness](evals/README.md) runs tasks with and without each skill on Claude Code, Codex, and opencode, and grades both results.

Each skill follows the [Agent Skills format](https://agentskills.io/home). Install either tool skill on its own to get its F# reference and runnable example.

See [prerequisites](PREREQUISITES.md), [contributing](CONTRIBUTING.md), and [license notices](NOTICE).
