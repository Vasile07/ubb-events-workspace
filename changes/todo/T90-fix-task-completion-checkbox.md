# T90 - Fix task completion checkbox

<!-- Do NOT rename, remove or reorder the section headings below. -->

## Metadata

- **Task ID:** T90
- **Type:** workflow
- **Owner:** 
- **Requirement(s):** ORGZ-03
- **Use case(s):** 
- **Workflow:** my-tasks
- **Drive doc / ADR:** 
- **Repo(s):** both
- **Branch:** T90-fix-task-completion-checkbox
- **PR link(s):** 
- **Tests:** 

## Description

Fix the non-working completion control so it updates task status and stays synchronized with saved data. Decide the behavior for unchecking a completed task during planning.

## Acceptance criteria

<!-- Proposed detailed criteria based on the validated task list; refine in planning. -->

- [ ] Checking marks task Done persistently
- [ ] row remains correct after refresh
- [ ] errors do not falsely show saved completion
- [ ] define uncheck behavior before implementation
- [ ] add regression coverage.

## Context

- **Relevant code:** 
- **Related completed tasks:** 
- **Constraints / assumptions:** 

## Plan

### Approach

### Steps

1. 

### Files to create / modify

### Tests to write

### Risks / open questions

## Test log

### Red (tests written, expected to fail)

- **Tests:** 
- **Result:** 
- **Failure reason:** 

### Green (after implementation)

- **Result:** 
- **Full suite of the affected repo:** 

## Human Corrections

| # | Phase (plan / implementation) | What was wrong | What was changed or rejected | Why |
|---|-------------------------------|----------------|------------------------------|-----|
|   |                               |                              |                              |     |

## Design decisions, alternatives, limitations

- **Decisions:** 
- **Alternatives considered:** 
- **Limitations:** 

## Status

- [ ] Task read and context gathered
- [ ] Plan written
- [ ] **Gate 1:** plan approved by user
- [ ] Tests written and confirmed failing (red)
- [ ] Implementation done, tests passing (green)
- [ ] Implementation reviewed by user
- [ ] **Gate 2:** approved for commit and push
- [ ] Committed and pushed
- [ ] PR created
- [ ] PR reviewed
- [ ] **Gate 3:** merged by user
- [ ] Metadata complete (traceability)
- [ ] Moved to `changes/completed/`

