# Stacked reviews and work tracking

[日本語](https://github.com/tfsugjp/skills/wiki/stacked-pr-tracking_ja)

[#132](https://github.com/tfsugjp/skills/issues/132) · [#133](https://github.com/tfsugjp/skills/issues/133) · [#134](https://github.com/tfsugjp/skills/issues/134) · [#135](https://github.com/tfsugjp/skills/issues/135) · [#136](https://github.com/tfsugjp/skills/issues/136)

## Purpose and design

Keep reviews focused by separating design decisions, implementation with tests, and user documentation in dependency order. Use GitHub stacks or target each Azure Repos parent source branch. Verify every PR association and keep incomplete parents open.

Separate tasks, automated checks and manual checks in the tracking record. Verify and commit each task, mark evidenced items and comment with the commit ID and test results. Reference an existing commit for verification alone. Reconcile records after history changes. Maintain task.md only by explicit request.

Keep standing instructions short and route each phase to its own skill. Load `github-work-tracking` or `azure-devops-work-tracking` for implementation, resumption and evidence updates. Load planning, Wiki and PR guidance only for those operations. Check shared text length, client-specific instructions and skill references.

## Delivery order and verification

1. Update GitHub issue and PR validation. Exercise evidence and cleanup in a test repository.
2. Review Azure Boards, Repos and Wiki linking and retargeting instructions.
3. Align shared guidance and initialization templates. Run plugin validation and regression tests.
4. Compare English and Japanese guides and release notes.

## PR stack #141

| Review and merge order | Layer | Issue | PR | Head | Base | Depends on |
|---|---|---|---|---|---|---|
| 1 | GitHub | [#133](https://github.com/tfsugjp/skills/issues/133) | [#137](https://github.com/tfsugjp/skills/pull/137) | `codex/133-github-stack` | `main` | — |
| 2 | Azure DevOps | [#134](https://github.com/tfsugjp/skills/issues/134) | [#138](https://github.com/tfsugjp/skills/pull/138) | `codex/134-azure-stack` | `codex/133-github-stack` | #137 |
| 3 | Shared rules | [#135](https://github.com/tfsugjp/skills/issues/135) | [#139](https://github.com/tfsugjp/skills/pull/139) | `codex/135-shared-policy` | `codex/134-azure-stack` | #138 |
| 4 | Documentation | [#136](https://github.com/tfsugjp/skills/issues/136) | [#140](https://github.com/tfsugjp/skills/pull/140) | `codex/136-workflow-docs` | `codex/135-shared-policy` | #139 |
