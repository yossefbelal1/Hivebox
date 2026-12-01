# HiveBox Technologies — Company Charter

> **Document status:** Proposed operating charter for the HiveBox company simulation  
> **Simulation notice:** HiveBox Technologies is a fictional organization used to practice realistic software-company workflows. Roles and handoffs described here are simulated; they do not represent additional real employees, approvals, or contributions.

## 1. Company Overview

HiveBox Technologies is modeled as an enterprise software company building and operating **HiveBox**, a service for beekeepers that integrates with openSenseMap to retrieve and serve environmental sensor data.

The company simulation uses enterprise-style accountability and cross-team collaboration while keeping implementation proportionate to a learning project.

## 2. Product Direction

The product is developed incrementally:

- **Current repository baseline:** the documented MVP `v0.0.1`, which prints the application version and exits.
- **Next product capability:** a REST API that exposes application version and temperature information from configured openSenseMap senseBoxes.
- **Longer-term direction:** automated testing, CI, container orchestration, infrastructure as code, delivery automation, security controls, and observability, introduced in the relevant roadmap phases.

The README and phase checklist remain the source of truth for implemented product capabilities. A planned capability must not be described as delivered until implementation evidence exists.

## 3. Mission and Operating Principles

Our mission is to deliver a dependable, maintainable service for environmental sensor data.

We use these operating principles:

1. **Customer and product value:** prioritize work by user impact and product objectives.
2. **Shared ownership:** Development, QA, Security, DevOps/SRE, and Operations collaborate throughout delivery.
3. **Shift-left quality and security:** identify testability, reliability, and security concerns before release.
4. **Automation with evidence:** automate repeatable checks and retain observable evidence of outcomes.
5. **Small, reviewable changes:** use focused work items, branches, and pull requests.
6. **Operational readiness:** consider deployment, rollback, configuration, monitoring, and failure handling during design—not after release.
7. **Transparent status:** distinguish planned, in-progress, reported, verified, and completed work.

## 4. Scope and Decision Boundaries

- Product Management owns product priorities and acceptance intent.
- Engineering Management coordinates technical delivery and resolves cross-team dependencies.
- Each engineering discipline owns the quality of its deliverables.
- The DevOps/SRE function owns delivery automation, deployment enablement, infrastructure workflows, and reliability practices within the agreed scope.
- Security defines security expectations and participates in risk reviews.
- Operations contributes operational requirements, incident feedback, and runbook expectations.

Changes to product scope, architecture, or release readiness must be discussed with the relevant stakeholders and recorded in the related GitHub issue or pull request.

## 5. Simulation and Evidence Policy

This is a solo learning project using a realistic multi-team simulation.

- The learner performs the real repository and infrastructure work.
- The assistant may simulate stakeholder requests, review questions, QA findings, and operational scenarios.
- Simulated feedback must be labeled as simulated.
- No fictional person may be represented as an actual GitHub collaborator, reviewer, approver, or contributor.
- A pull request opened by the learner is evidence of a submitted change, not evidence of an independent approval.
- Work is marked **Verified** only when supported by repository state, command output, test results, or another inspectable artifact.

## 6. Success Measures

The operating model is successful when:

- work has a clear owner and acceptance criteria;
- cross-team dependencies are visible before implementation;
- changes are traceable from issue to pull request;
- quality and security checks are introduced at the appropriate roadmap stage;
- operational concerns are considered before a release;
- project status reflects evidence rather than assumptions.
