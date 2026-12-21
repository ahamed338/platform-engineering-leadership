# Progress Log

Update this file after each learning session. Keep a dated entry and record what you can explain without help.

## Current status
- Programme: Week 1, Day 1
- Current topic: AWS enterprise account architecture
- Completed sessions: 0 / 56
- Next action: reason through an account structure for 40 applications, 10 teams and Development, UAT and Production environments.

## Session template
### YYYY-MM-DD — Week X, Day Y
- Topic:
- Concepts I can explain:
- Scenario and my design:
- Trade-offs I considered:
- Mistakes / gaps:
- What I need to revisit:
- Confidence (1–5):
- Next session:

## Resume truth audit
| Resume claim | Category (implemented / architected-led / team-delivered / limited / aspirational) | Evidence I can discuss | Gap / next action |
|---|---|---|---|

## Week 1 — Day 1: AWS Enterprise Account Architecture
**Date:** 2026-12-21  
**Status:** Completed — foundational understanding demonstrated

### Scenario
Enterprise with 40 applications, 10 engineering teams and Dev/UAT/Production environments.

### Learner's demonstrated reasoning
- Identified environment separation as a way to reduce blast radius.
- Proposed separate Dev and Production accounts per application (80 workload accounts), demonstrating application-level isolation. UAT account strategy remains a design consideration.
- Selected CloudWatch for operational monitoring and CloudTrail for AWS API auditing.
- Selected Service Control Policies (SCPs) for organisation-level permission guardrails.
- Selected IAM Identity Center for centrally controlled workforce access.

### Architecture concepts reinforced
- AWS Organizations and workload account structure.
- Centralised logging and cross-account observability.
- SCPs set permission guardrails; they do not grant permissions.
- IAM Identity Center permission sets and account assignments manage workforce access.
- Trade-off between isolation and account operational overhead.

### Follow-up learning
Deepen account vending/automation, OU design, central networking, security account architecture, and cost allocation/tagging. Validate the UAT account model against isolation and operational requirements.

**Next:** Week 1 — Day 2.
