# T86 - Optional task due date

<!-- Do NOT rename, remove or reorder the section headings below. -->

## Metadata

- **Task ID:** T86
- **Type:** workflow
- **Owner:** 
- **Requirement(s):** ORGZ-02
- **Use case(s):** UC-07
- **Workflow:** event-task-management
- **Drive doc / ADR:** 
- **Repo(s):** both
- **Branch:** T86-optional-task-due-date
- **PR link(s):** 
- **Tests:** 

## Description

Allow managers to enter an optional due date when adding or editing a task, and persist it using the task API. Leaving it blank remains valid.

## Acceptance criteria

<!-- Proposed detailed criteria based on the validated task list; refine in planning. -->

- [ ] Add/edit flows accept optional due date
- [ ] API validates and persists it or accepts omission
- [ ] responses return date or empty value per API conventions
- [ ] invalid input has clear validation
- [ ] cover set/omit/invalid cases.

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

