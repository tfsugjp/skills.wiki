# Assignment and schedule proposals at creation

[日本語](https://github.com/tfsugjp/skills/wiki/creation-assignment-schedules_ja)

## Summary

Assign new GitHub issues and Azure Boards work items to the authenticated user. Offer a schedule before creation when the selected type supports both dates.

## Tracking

Parent [#142](https://github.com/tfsugjp/skills/issues/142)

### PR stack

| Order | Layer | Head | Base | Issue | Depends on | PR |
|---|---|---|---|---|---|---|
| 1 | Skills and tests | codex/creation-assignment | main | [#143](https://github.com/tfsugjp/skills/issues/143) | — | #145 |
| 2 | User guides | codex/creation-guidance | codex/creation-assignment | [#144](https://github.com/tfsugjp/skills/issues/144) | 1 | #146 |

## Background

Different creation paths can leave ownership blank or invent a deadline. Check the writer and type before any create.

## Design

Resolve repository owner type. Read user settings only for the authenticated owner of a personal repository, or organization settings for an organization repository. For a personal repository owned by another user, use verified repository-scoped type metadata. Verify the GitHub login or Entra UPN against the writing session and check assignability. Respect explicit overrides and retain GitHub template owners by default. Ask before proceeding if identity or assignment fails. Apply to single items, parents and children.

Require writable Start date and Target date on the type for scheduling. Otherwise explain and continue assignment. Respect the plan and capacity, default to eight hours per weekday, account for leave and dependencies, and roll up child hours and date ranges once. Present hours, person-days, assumptions and dates. Write only approved dates, never points or effort. Verify stored values and recover by ID after partial failures.

## Implementation phases

1. Update both plugins, CLI and agent routes, mirrors and tests for 0.5.0.
2. Update English and Japanese guides and release notes.

## Verification

Check identity failures, field availability, calendar and hierarchy calculations, approval and readback offline. Validate packages and translations. Check approved and declined dates on both services and confirm existing items remain unchanged.
