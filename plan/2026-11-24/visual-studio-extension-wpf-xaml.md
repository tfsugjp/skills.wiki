# Visual Studio Extension and WPF XAML Plugins

[日本語](https://github.com/tfsugjp/skills/wiki/visual-studio-extension-wpf-xaml_ja)

## Summary

Add two plugins: `visual-studio-extension`, with lessons for building out-of-process Visual Studio extensions with `VisualStudio.Extensibility` and Remote UI, and `wpf-xaml`, with WPF and Remote UI XAML rules. The source material was a pair of project-specific GitHub Copilot agent definitions. This work turns them into reusable skills in the repository's Rule / Check / Why format.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #120](https://github.com/tfsugjp/skills/issues/120) |
| Sub-issue | [Issue #121](https://github.com/tfsugjp/skills/issues/121) |
| Sub-issue | [Issue #122](https://github.com/tfsugjp/skills/issues/122) |
| Sub-issue | [Issue #123](https://github.com/tfsugjp/skills/issues/123) |
| Sub-issue | [Issue #124](https://github.com/tfsugjp/skills/issues/124) |

## Background

The source agent definitions captured real failures from an out-of-process Visual Studio extension: build errors from the Extensibility SDK analyzers, F5 deployment through legacy VSSDK properties, stale Experimental Instance identities, silent Remote UI binding failures, unthemed interior controls, and shutdown races. They could not be published as they were:

- They are agent profiles without a `name` field, and their tool lists use VS Code tool names.
- They name one product, its publisher, VSIX ID, classes, and regression tests.
- Several sections are duplicated, and a few rules contradict each other or the existing `vs-extension-remote-ui` skill.

## Design

- **Two plugins.** `visual-studio-extension` 0.1.0 holds Visual Studio specific skills. `wpf-xaml` 0.1.0 holds WPF rules so that WPF-only projects can install it alone.
- **visual-studio-extension skills.**
  - `vs-extensibility-project`: out-of-process first and in-process fallback criteria, code-based commands, Extensibility SDK build errors, raw XAML as `EmbeddedResource`, test project TFM, VSIX manifest, and the options/settings experience.
  - `vs-extension-deployment`: SDK-owned F5, legacy VSSDK properties to avoid, the LoaderLock MDA, duplicate Experimental identity cleanup with approval gates, packaged-VSIX validation, and end-to-end hash comparison.
  - `vs-extension-lifecycle`: idempotent disposal and worker shutdown ordering.
  - `vs-extension-remote-ui-theming`: Visual Studio theme keys through `DynamicResource`, paired foreground and background per state, and controls re-based on Visual Studio styles.
  - `vs-extension-oauth`: MSAL public-client sign-in; provider inputs are gathered only when authentication is in scope.
  - Agent `vs-extension-reviewer`: read-only (`read`, `search`). It routes a diff to the applicable skills and reports when a referenced skill is not installed.
- **wpf-xaml skill.** Applicability check (WPF versus .NET MAUI, WinUI 3, UWP), MVVM, threading, virtualization, resources, theming, and accessibility, with explicit Remote UI exceptions.
- **Existing skill stays the owner.** `dotnet-azure-lessons/vs-extension-remote-ui` keeps ownership of Remote UI binding, selection, and layout rules. It gains serialization pitfalls and the `CanContentScroll` / virtualization tradeoff, and `dotnet-azure-lessons` moves to 0.1.2.
- **Cross-plugin references by name.** Each plugin can be installed alone, and relative links may not leave a plugin root, so related skills are named with their plugin and marked "if installed".
- **Improvements over the source.**
  - Remove product-specific identifiers and generalize version pins to "the repository's pinned TFM and SDK".
  - Merge duplicated string-resources, theming, and data-contract sections into single rules.
  - Drop the implicit `TextBlock` foreground setter that the source itself warns breaks selected rows.
  - State that CommunityToolkit `[RelayCommand]` commands are not `IAsyncCommand` and that `[ObservableProperty]` fields need `[property: DataMember]` under Remote UI.
  - State that `StaticResource` preference, `Freeze`, and merged dictionaries do not apply to Remote UI shared resources.
  - Label repository policies such as test framework choice as examples.
  - Tag claims that Microsoft Learn does not document as "observed in practice".
  - Keep the separate approval gate for a full Experimental Instance reset.

## Implementation phases

1. Add the `visual-studio-extension` skills and reviewer agent (Issue #121).
2. Add the `wpf-xaml` skill (Issue #122).
3. Extend `vs-extension-remote-ui` and bump `dotnet-azure-lessons` to 0.1.2 (Issue #123).
4. Register both plugins in both marketplaces and update AGENTS.md, README, CHANGELOG, and `docs/plan` in English and Japanese (Issue #124).

## Verification

- Run `scripts/validate_marketplaces.py`.
- Search the new and changed files for product-specific identifiers from the source.
- Confirm that every skill named by the reviewer agent and AGENTS.md exists.
- Spot-check API claims against Microsoft Learn and record which ones are tagged "observed in practice".
- Review the diff with a reviewer agent before opening the pull request.
