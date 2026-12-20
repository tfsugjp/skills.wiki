# Cross-agent PR reviews

[日本語](https://github.com/tfsugjp/skills/wiki/cross-agent-pr-reviews_ja)

## Tracking

Parent [#148](https://github.com/tfsugjp/skills/issues/148), implementation [#149](https://github.com/tfsugjp/skills/issues/149), integration [#150](https://github.com/tfsugjp/skills/issues/150).

## Design

Before creating a GitHub or Azure Repos PR, identify the implementing agent and request a read-only review from the other agent. Claude Code uses the installed Codex review commands with `--wait`. Codex uses the configured Claude review MCP tool. Review the PR base-to-head diff, including documentation. Prevent recursive reviews. Report unavailable integrations or failed reviews and ask the user how to proceed. Evaluate findings, fix justified issues, and verify the final diff before creation.

## PR stack

| Layer | Head | Base | Issue | Dependency |
|---|---|---|---|---|
| Shared skill and tests | codex/149-cross-agent-review | main | #149, [PR #151](https://github.com/tfsugjp/skills/pull/151) | None |
| PR workflow integration | codex/150-pr-review-integration-ready | codex/149-cross-agent-review | #150, [PR #152](https://github.com/tfsugjp/skills/pull/152) | #149 |

Verify agent selection, read-only behavior, failure reporting and both PR entry points. Verify live integrations where available.
