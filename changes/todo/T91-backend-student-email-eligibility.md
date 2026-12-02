# T91 - Enforce student email eligibility on backend

<!-- Do NOT rename, remove or reorder the section headings below. -->

## Metadata

- **Task ID:** T91
- **Type:** workflow
- **Owner:** 
- **Requirement(s):** ORG-01
- **Use case(s):** UC-01
- **Workflow:** account-registration
- **Drive doc / ADR:** 
- **Repo(s):** backend
- **Branch:** T91-backend-student-email-eligibility
- **PR link(s):** 
- **Tests:** 

## Description

Restrict account creation to @stud.ubbcluj.ro addresses with backend validation so direct API requests cannot bypass the policy. Confirm normalization and existing-account implications during planning.

## Acceptance criteria

<!-- Proposed detailed criteria based on the validated task list; refine in planning. -->

- [ ] Reject non-approved domains
- [ ] accept eligible addresses under agreed case/normalization rules
- [ ] return clear validation reason
- [ ] test both domain cases through registration API.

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

