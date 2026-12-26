# Implementation Plan: [FEATURE]

**Branch**: `feature/[short-name]` | **Date**: [DATE] | **Spec**: [link to spec.md]

## Summary

[PRD use case, requirements covered, reviewed spec, intended outcome and technical approach]

## Technical Context

<!-- Verify against the affected application roots. Mark unknowns NEEDS CLARIFICATION. -->

- **Language/Version**: [From the affected build files]
- **Primary Dependencies**: [Existing dependencies and required changes]
- **Storage**: [Data, migrations and integration environment, if applicable]
- **Testing**: [Test sets, tools, fixtures and dependencies]
- **Target Platform**: [Affected runtimes and devices]
- **Project Type**: [Affected parts of the API/UI monorepo]
- **Performance Goals**: [Measurable targets from the spec, if any]
- **Constraints**: [Feature-specific constraints and risks]
- **Scale/Scope**: [Boundaries and affected consumers]

## Constitution Check

Check `.specify/memory/constitution.md` and the delegated sections of
`.github/copilot-instructions.md` before research and again after design.
For each row, record evidence or a specific reason for non-applicability.
Resolve conflicts before proceeding; a rationale alone cannot waive a rule.

| Check | Before research | After design |
| --- | --- | --- |
| PRD use case, requirements covered, reviewed scope, acceptance scenarios and results | [Evidence] | [Evidence] |
| API module boundaries, DTOs and service-owned relationships | [Evidence] | [Evidence] |
| UI reuse boundaries, SSR, hydration and consumers | [Evidence] | [Evidence] |
| Environment, persistence and migrations | [Evidence] | [Evidence] |
| Tests and explicit approval per set before production code | [Plan] | [Plan] |
| Branch route, QA evidence and manual acceptance | [Plan] | [Plan] |

## Project Structure

### Documentation (this feature)

`specs/[feature-directory]/`: [Identify the spec and plan, research decisions,
data model, contracts and quickstart that apply. Generate tasks only after plan review.]

### Source Code (repository root)

[List actual paths under api/ and/or ui/ for each module, consumer, test and migration.]

## Validation and delivery

- [Map each story and its FR/SC identifiers to test sets, expected RED result,
  owner approval checkpoint, GREEN check and regression run.]
- [Identify affected roots, build/test commands and migration evidence for the PR to QA.]
- [Plan evidence for all four QA categories and all four E2E modes in the promotion PR.
  Identify the main and error/boundary scenarios and how to capture expected vs.
  observed outcomes, tested revision and subsequent manual acceptance.]

## Complexity Tracking

[Explain design trade-offs, rejected simpler approaches and any required amendments.]
