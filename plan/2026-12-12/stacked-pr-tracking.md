# Stacked reviews and work tracking

[日本語](https://github.com/tfsugjp/skills/wiki/stacked-pr-tracking_ja)

[#132](https://github.com/tfsugjp/skills/issues/132) · [#133](https://github.com/tfsugjp/skills/issues/133) · [#134](https://github.com/tfsugjp/skills/issues/134) · [#135](https://github.com/tfsugjp/skills/issues/135) · [#136](https://github.com/tfsugjp/skills/issues/136)

## Purpose and design

Keep reviews focused by separating design decisions, implementation with tests, and user documentation in dependency order. Use GitHub stacks or target each Azure Repos parent source branch. Verify every PR association and keep incomplete parents open.

Separate tasks, automated checks and manual checks in the tracking record. Verify and commit each task, mark evidenced items and comment with the commit ID and test results. Reference an existing commit for verification alone. Reconcile records after history changes. Maintain task.md only by explicit request.

## Delivery order and verification

1. Update GitHub issue and PR validation. Exercise evidence and cleanup in a test repository.
2. Review Azure Boards, Repos and Wiki linking and retargeting instructions.
3. Align shared guidance and initialization templates. Run plugin validation and regression tests.
4. Compare English and Japanese guides and release notes.
