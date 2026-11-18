# .NET Mutation Testing Plugin

[日本語](https://github.com/tfsugjp/skills/wiki/dotnet-mutation-testing_ja)

## Summary

Add a `dotnet-mutation-testing` plugin that runs Stryker.NET mutation testing against the existing MSTest unit tests of a .NET consumer repository. It coexists with the normal unit test run and is executed once, right before a pull request is opened, rather than on every build or test run.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #113](https://github.com/tfsugjp/skills/issues/113) |
| Sub-issue | [Issue #114](https://github.com/tfsugjp/skills/issues/114) |
| Sub-issue | [Issue #115](https://github.com/tfsugjp/skills/issues/115) |
| Sub-issue | [Issue #116](https://github.com/tfsugjp/skills/issues/116) |
| Sub-issue | [Issue #117](https://github.com/tfsugjp/skills/issues/117) |

## Background

Mutation testing measures how well unit tests detect behavior changes: Stryker.NET introduces small code changes (mutants) and reruns the tests, and a mutant that survives points to a missing or weak assertion. The approach follows [Mutation testing on Microsoft Learn](https://learn.microsoft.com/dotnet/core/testing/mutation-testing).

A mutation run rebuilds and reruns the test suite for many mutants, so it is far slower than a normal test run. A prototype using the Microsoft Learn `PriceCalculator` sample with MSTest 4, net11, and Stryker.NET 5.1.0 took about one and a half minutes for a single small class. Running it on every build would waste time; running it once per pull request on the changed code gives the useful signal.

## Design

- **Separate plugin.** `dotnet-azure-lessons` holds phase-based rules; mutation testing is a tool workflow with a helper and templates, so it is a separate plugin. `dotnet-testing` and `pr-issue-workflow` cross-reference it, when available.
- **Pinned local tool.** `dotnet-stryker` is pinned in the repository's local tool manifest, reusing an existing `.config/dotnet-tools.json` when present. It is never installed globally. The version is validated with `nuget-validate` before pinning.
- **Configuration.** A root `stryker-config.json` holds `thresholds`, `mutate` excludes for generated code (`*.Designer.cs`, `Migrations`), and `since.ignore-changes-in` for `stryker-config.json`. The PR base branch is not stored in the file; it is passed as `--since:origin/<base>` after `git fetch`. `StrykerOutput/` is added to `.gitignore`. The skill asks before adding files to the consumer repository.
- **Runner detection.** VSTest and Microsoft.Testing.Platform (MTP) modes are detected from the repository root, because `global.json` is resolved from the current directory. Both modes were verified.
- **Diff mode and fallback.** Diff mode limits mutation to changed code and includes uncommitted changes. Any changed non-C# file in a test project (for example `global.json` or a `.csproj`) makes Stryker test all mutants. The helper detects that fallback, stops, and asks the user, and it enforces a time budget.
- **Results.** The JSON report is written to a fixed `--output` path. The helper lists Survived and NoCoverage mutants (file, line, mutator, replacement), and the agent proposes MSTest tests for high-risk survivors without chasing a 100% score. Pass/fail relies only on the Stryker exit code from `thresholds.break`.
- **Not every run.** Mutation testing is never added to `dotnet test`, pre-commit hooks, or every-build CI. Optional CI templates use `workflow_dispatch` and, for non-draft PRs, `pull_request: types: [opened, reopened, ready_for_review]` with `fetch-depth: 0`, plus a manual Azure Pipelines pipeline whose `base` parameter is set to the PR's target branch. Both run a copy of the helper (`eng/mutation-run.cs`), so the fallback stop, time budget, and runner detection apply in CI, and pass the base branch through a validated environment variable instead of interpolating it into script text.
- **Helper.** A single-file C# app (`dotnet run <file>.cs -- ...`), so consumer .NET repositories need no other runtime. It is resolved from the skill directory, not from a repository path.

## Implementation phases

1. Add the skill and the `mutation-run.cs` helper (Issue #114).
2. Add the optional GitHub Actions and Azure Pipelines templates (Issue #115).
3. Register the plugin in both marketplaces and update README, CHANGELOG, AGENTS.md, and `docs/plan` in English and Japanese (Issue #116).
4. Add cross-references in `dotnet-azure-lessons`, with a version bump and CHANGELOG entry (Issue #117).

## Verification

- Execute every `SKILL.md` command against an MSTest sample: full run, diff run, break threshold failure (exit code 2), fallback detection, VSTest and MTP modes, and the survivor summary.
- Run `scripts/validate_marketplaces.py` and check English and Japanese consistency.
- Report checks that could not run separately from failures.
