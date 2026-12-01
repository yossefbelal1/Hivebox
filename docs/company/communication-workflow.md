# HiveBox Technologies — Stakeholder Communication Workflow

> **Document status:** Proposed workflow for the company simulation  
> **Simulation notice:** Stakeholder conversations may be role-played. Simulated messages are not real approvals or comments from GitHub users.

## 1. Communication Channels

| Channel | Purpose | Record to retain |
|---|---|---|
| GitHub Issues | Requirements, defects, tasks, decisions, and dependencies | Issue description, labels, acceptance criteria, comments |
| GitHub Projects | Work visibility and flow management | Status, priority, owner, iteration if used |
| Pull Requests | Proposed implementation and technical discussion | Summary, linked issue, checks, review notes |
| Repository documentation | Stable processes and architecture decisions | Version-controlled Markdown |
| Incident / operations record | Runtime failures and follow-up actions | Impact, timeline, mitigation, corrective actions |

Chat or verbal discussion may be used in the simulation, but decisions that affect scope, architecture, delivery, or acceptance must be summarized in a durable GitHub record.

## 2. Standard Work Item Communication

A work item should contain:

- Title written as an actionable outcome.
- Background and user/business context.
- Scope and non-goals.
- Acceptance criteria written so they can be checked.
- Priority and affected team labels where useful.
- Dependencies and risks.
- Links to related work.

The assignee should acknowledge the request, clarify ambiguity, and update status when work starts or becomes blocked.

## 3. Cross-Team Communication Scenarios

### Development → DevOps/SRE

Development provides build instructions, runtime requirements, configuration variables, ports, and dependency details. DevOps/SRE responds with platform constraints, automation requirements, and any changes needed to make the application buildable and operable.

### QA → Development

QA reports a defect with reproduction steps, expected behavior, actual behavior, and supporting logs or test output. Development investigates and links the corrective change to the defect.

### Security → Engineering

Security communicates the affected component, risk, severity rationale, and recommended remediation. The owning engineering team records the decision and tracks remediation or an explicitly accepted exception.

### Operations → DevOps/SRE

Operations reports impact, affected environment, timeline, and relevant logs or metrics. DevOps/SRE coordinates diagnosis, mitigation, and follow-up work.

## 4. Escalation

Escalate when:

- a requirement is ambiguous and blocks implementation;
- teams disagree on ownership or acceptance;
- a security or reliability risk could affect users or data;
- an environment dependency blocks delivery;
- a change cannot meet the agreed acceptance criteria.

The escalation record should state the issue, impact, options considered, decision owner, and next action.

## 5. Simulation Rules

When a scenario is role-played:

- label the speaker by role, not as a real GitHub account;
- label feedback as simulated;
- do not create fake approvals, reviews, or contributor identities;
- record only actual learner actions as repository contributions;
- keep unresolved questions visible instead of silently assuming agreement.
