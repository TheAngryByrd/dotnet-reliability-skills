# Contributing

Add skills as `plugins/dotnet-reliability-skills/skills/<skill-name>/SKILL.md`. Devin, Claude Code, and `npx skills` discover skills in `plugins/dotnet-reliability-skills/skills/`. Keep references and assets inside each skill so individual installation works.

## Required checks

```sh
python scripts/validate-skills.py
pwsh -NoProfile -File scripts/verify-examples.ps1
```

`make validate` and `make test` provide the same checks. Python 3.11+ and PowerShell 7 are used in CI.

Use realistic tasks to review agent behavior. Structural validation cannot establish that instructions select the correct tool or interpret a failure correctly.

Follow the [repository evaluation method](docs/evaluations/README.md) for substantial skill changes. Record exact source and skill revisions and retain reproducible workload or mutant patches.

Use the [eval harness](evals/README.md) to compare agent runs with and without a skill. The harness README describes how to run it and how to add a task.

Keep evaluated repositories isolated. Do not publish their source or build output in this package. Include only the evidence and small patches needed to repeat the task.

## Writing and compatibility

Write direct instructions. Include source-language, package-version, test-runner, and runtime limits where they affect decisions.

Keep C# and F# guidance equally explicit. Do not assume C# tool support implies F# source support.

Keep repository history and attribution in license notices rather than skill instructions. Preserve license files when distributing individual skills.

Do not add prose-matching tests. Verify machine-readable metadata, runnable examples, and observable behavior.

## Pull requests

Describe the behavior change and relevant evidence. Include limitations that affect use.

Use `changelog - breaking` for renamed or removed skills and `changelog - non-breaking` for additions and compatible fixes. Version and changelog automation runs after labeled PR merges. Do not edit `metadata.version` or `CHANGELOG.md` manually.

## Local development

On systems with symbolic-link support, `make install-dev` links skills into existing Codex and Claude directories. Do not run it unless you intend to change your installed skills.
