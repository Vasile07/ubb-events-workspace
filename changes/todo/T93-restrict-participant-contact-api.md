# T93 - Restrict participant contact details by role

<!-- Do NOT rename, remove or reorder the section headings below. -->

## Metadata

- **Task ID:** T93
- **Type:** workflow
- **Owner:** 
- **Requirement(s):** REG-05, ORG-05
- **Use case(s):** UC-12
- **Workflow:** event-registration-privacy
- **Drive doc / ADR:** 
- **Repo(s):** backend
- **Branch:** T93-restrict-participant-contact-api
- **PR link(s):** 
- **Tests:** 

## Description

Limit participant contact fields in registration responses according to role. Ordinary members should not receive sensitive contact details. Confirm the exact manager/member field policy before implementation.

## Acceptance criteria

<!-- Proposed detailed criteria based on the validated task list; refine in planning. -->

- [ ] Return only approved fields per role
- [ ] prevent members from obtaining restricted fields through relevant API paths
- [ ] managers receive only approved fields
- [ ] test authorization and serialization.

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

