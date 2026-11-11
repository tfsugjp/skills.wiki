# .NET / Azure Lessons Plugin

[日本語](https://github.com/tfsugjp/skills/wiki/dotnet-azure-lessons_ja)

## Summary

Add a `dotnet-azure-lessons` plugin that turns recurring corrections from past agent sessions into checkable rules for .NET, Azure, and PowerShell work. Eleven skills (nine that load by phase and two that load by situation) and a read-only reviewer agent keep the same mistakes from coming back.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #107](https://github.com/tfsugjp/skills/issues/107) |
| Sub-issue | [Issue #108](https://github.com/tfsugjp/skills/issues/108) |
| Sub-issue | [Issue #109](https://github.com/tfsugjp/skills/issues/109) |
| Sub-issue | [Issue #110](https://github.com/tfsugjp/skills/issues/110) |
| Sub-issue | [Issue #111](https://github.com/tfsugjp/skills/issues/111) |

## Background

- Redo requests, user corrections, and reviewer, Copilot, and Codex findings were extracted from agent sessions across 17 projects; about 70 cases remained after merging duplicates.
- The rules were cross-checked against Claude Code and Codex sessions from a second workstation (13 projects). This added lessons on bounded external waits, fork pull-request and release settings, package installation checks, testing on the user's instance with their exact command, checklist synchronization, stacked PR retargeting, and respecting what the user reserved; corrected rules the history contradicted; and merged rules duplicated between skills so each has one owner.
- The rules were then cross-checked against Claude Code sessions from a macOS workstation (about 115 sessions in 13 project directories; that machine's Codex history was not read). This added the two situation skills for macOS work and for commands that fail because of the agent session, rules for validation before side effects, hypotheses versus established causes, test-framework migration, companion files and image review, runner cost, and remote checks before a push, and replaced the done checklists with a check on every rule.
- The most frequent groups were review-thread and issue handling (about 20), UI and real-instance verification, documentation drift, CI/CD secrets and platform coverage, and Visual Studio Remote UI binding.
- Many failures were reported as done after a build or a fake-server test passed, and were then found on the real CLI or in the Experimental instance.

## Design

- Placement: new plugin `plugins/dotnet-azure-lessons/`, registered in the Claude/Copilot and Codex marketplaces. Skills are written in English under the MIT license; plans have Japanese translations.
- Skills, split by the phase or situation in which they load:

| Skill | Loads when |
|---|---|
| `dotnet-architecture-design` | Designing or revising .NET / Azure architecture, ADRs, or version support |
| `dotnet-coding` | Writing C# for async RPC, notifications, collections, parsing, or CLIs |
| `vs-extension-remote-ui` | Editing VisualStudio.Extensibility Remote UI view models or XAML |
| `powershell-scripting` | Writing PowerShell scripts that filter, write files, or locate tools |
| `dotnet-debugging` | Investigating a failure, a CI break, or behavior that differs from tests |
| `dotnet-testing` | Writing tests or deciding whether a change is verified |
| `dotnet-documentation` | Editing README, setup guides, XML docs, or Wiki content alongside code |
| `dotnet-ci-cd` | Editing GitHub Actions or Azure Pipelines definitions and packaging |
| `pr-issue-workflow` | Handling review threads, commits, pushes, merges, and issue closure |
| `dotnet-macos-development` | Building, testing, packaging, or debugging .NET and Azure projects on macOS or Apple silicon |
| `agent-sandbox-troubleshooting` | A command fails inside the agent session with a permission, sandbox, or credential error |

- Each SKILL.md contains: a description that says when to use it, when not to use (with hand-offs to `windows-shell-safety`, `github-pull-request`, `github-plan-issues`, `azure-devops-pipelines`, `project-documentation`, `nuget-validate`, and `native-container-cli`), and rules. Every rule has a check and a reason, and the skill ends with one line that says to confirm the applicable checks before reporting done. There is no separate done checklist, because it restated the rules. Cross-references between skills name the rule by title, not by number.
- Rules that must hold for every command (for example the shape of commands under permission rules) cannot depend on a skill being triggered. `agent-sandbox-troubleshooting` covers the diagnosis after a failure; standing command rules belong in the user's or repository's agent instructions.
- Agent `dotnet-lessons-reviewer.agent.md`: chooses the applicable skills for a diff, tests the diff against each rule's check, and reports findings without editing files.
- Project names, host names, domains, and URLs from the source sessions are generalized and not published.

## Implementation phases

1. Design and coding skills (#108).
2. Verification skills (#109).
3. PR/Issue workflow skill and reviewer agent (#110).
4. Manifests, marketplace registration, and repository docs (#111).

## Verification

- `python3 scripts/validate_marketplaces.py` succeeds.
- A search for URLs and private host names under the plugin directory finds nothing.
- Each skill description names its phase, or the symptoms that trigger it, and distinctive terms, and its when-not-to-use section names the neighboring skills, so that one prompt does not load every skill.
- The reviewer agent checks the diff before the work is reported as done.
