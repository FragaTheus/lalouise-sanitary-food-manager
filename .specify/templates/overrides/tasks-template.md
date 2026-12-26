---
description: "Lalouise feature tasks with explicit test approval and release evidence"
---

# Tasks: [FEATURE NAME]

**Input**: Reviewed `spec.md` and `plan.md` in `specs/[feature-directory]/`,
plus applicable contracts, research, data model and quickstart.

**Tests are mandatory.** Follow `.github/copilot-instructions.md` sections
"Tests and approval", "Branches and pull requests" and "QA and release".

## Format: `[ID] [P?] [Story] Description`

<!-- Replace examples with concrete tasks and exact paths. Number sequentially.
Repeat the story phase by priority and the RED-to-refactor sequence per test set,
including shared production work. Cite data-model.md and Entity.field for every
constrained field in its implementing task. Never pre-check approvals. -->

## Phase 1: Setup

- [ ] T001 Verify [affected build files and test prerequisites] against [plan path].

## Phase 2: Foundational (Blocking Prerequisites)

- [ ] T002 Prepare [shared test fixtures at exact paths] for [scenarios].

## Phase 3: User Story 1 - [Title] (Priority: P1)

**Goal**: [Independent user outcome and FR/SC identifiers]

**Independent Test**: [How to verify the story in isolation]

### Tests and approval

- [ ] T003 [US1] Write tests in [test paths] for [main and error/boundary scenarios and contracts].
- [ ] T004 [US1] RED: run [targeted command] and present cases, expectations and observed behavioral failure for [test paths].
- [ ] T005 [US1] STOP: wait for explicit project owner approval of [test set from T004]. Record the decision only when received.

### Implementation

- [ ] T006 [US1] GREEN: after T005, implement [approved behavior in exact paths], rerun [tests] and report results.
- [ ] T007 [US1] Refactor [paths] as needed and rerun [affected tests] to confirm behavior.

## Final Phase: Polish & Cross-Cutting Concerns

- [ ] T008 Update [affected documentation paths] and check coverage against [spec path].
- [ ] T009 Run full tests and builds from [affected roots] and collect applicable PostgreSQL migration evidence for the PR to QA.
- [ ] T010 Prepare [feature quickstart path] with reproducible scenarios and evidence fields for the promotion PR.

## Dependencies & Execution Order

[Identify blockers, independent stories and the delivery order. For each set,
tests precede RED evidence, which precedes explicit approval, which blocks all
corresponding production work until granted. Setup and shared work have no exemption.]

## Parallel Example: User Story 1

[Mark tasks with [P] only for independent files and satisfied dependencies.
Never schedule implementation in parallel with its tests or approval.]

## Implementation Strategy

[Identify the first independently testable increment and subsequent stories.]

## Release evidence

Keep release decisions separate from local implementation tasks. Record actual
results in the relevant PR, not as assumed outcomes in this file.

- PR to `QA`: [Tests/builds by root and applicable Flyway evidence]
- Promotion PR: [Tested QA revision, main and error/boundary scenarios, expected
  and observed results and separate evidence for isolated, integration, black-box
  and E2E checks. Include UI-only, API-only, integrated without UI and integrated
  with UI results separately.]
- Manual acceptance: [Owner decision in the promotion PR after all categories pass]
