# HiveBox Technologies — Engineering Delivery Workflow

> **Document status:** Proposed engineering workflow  
> **Simulation notice:** This workflow describes the intended company process. A process is considered implemented only when the repository configuration and execution evidence support that claim.

## 1. Work Lifecycle

1. **Intake:** Product Management or an engineering team creates a GitHub Issue describing the need.
2. **Refinement:** clarify scope, acceptance criteria, priority, dependencies, and risks.
3. **Planning:** move the item into the active Kanban workflow when capacity is available.
4. **Implementation:** create a focused branch from the agreed base branch and make a small, reviewable change.
5. **Validation:** run the checks appropriate to the current roadmap phase and record the results.
6. **Pull Request:** open a PR to `main`, link the issue, explain the change, and provide evidence.
7. **Review:** obtain an independent review when a real eligible reviewer is available. Simulated review feedback must be labeled and is not a GitHub approval.
8. **Merge:** merge only after the repository's actual protection rules and agreed acceptance conditions are satisfied.
9. **Closeout:** update the issue and project status, document relevant decisions, and identify follow-up work.

## 2. Kanban Workflow

The project uses a lightweight Kanban flow:

| Status | Meaning | Entry condition |
|---|---|---|
| Todo | Accepted work waiting to start | Scope and acceptance criteria are sufficiently clear |
| In Progress | Work is actively being implemented | An owner has started the task |
| Review | Change is awaiting validation or review | A PR or reviewable artifact exists |
| Blocked | Work cannot proceed | A dependency or decision is preventing progress |
| Done | Work satisfies its acceptance criteria | Evidence is available and required integration is complete |

The existing GitHub Project may use a smaller set of columns. The table above defines the intended workflow semantics; it does not assert that all five columns currently exist.

## 3. Branch and Pull Request Policy

- Keep `main` as the integration branch.
- Use descriptive task branches, for example `docs/company-operating-model` or `feat/temperature-endpoint`.
- Keep each branch focused on one logical change.
- Open a pull request to `main` rather than treating direct pushes as the normal delivery path.
- Link the relevant issue and include context, scope, test evidence, risks, and follow-up work in the PR.
- Never represent the author's own PR as independently approved.
- Follow the repository's actual branch protection settings; do not assume settings that have not been verified.

## 4. Definition of Ready

A work item is ready when:

- its purpose and expected outcome are understood;
- scope and non-goals are stated;
- acceptance criteria are observable;
- dependencies and major risks are identified;
- the responsible team is known.

## 5. Definition of Done

A work item is done when:

- the agreed scope is implemented;
- relevant checks have passed, or exceptions are explicitly documented;
- documentation is updated where needed;
- the change is integrated through the required workflow;
- evidence is linked from the issue or PR;
- remaining risks and follow-up tasks are recorded.

## 6. Quality and Security Gates by Maturity

Do not introduce future-stage tooling prematurely. Apply controls as the project reaches the relevant roadmap phase.

- **Current foundation:** disciplined Git workflow, clear documentation, and reproducible local build/run instructions.
- **API and testing stage:** unit tests, linters, and automated CI checks.
- **Container and orchestration stages:** image hardening, deployment validation, and runtime health checks.
- **Security and GitOps stages:** supply-chain checks, policy controls, declarative delivery, and operational observability.

## 7. Change and Release Communication

For a change with operational impact, the PR or release record should state:

- what changes for users or operators;
- configuration or migration requirements;
- validation performed;
- deployment and rollback considerations;
- monitoring or post-deployment checks;
- known limitations.

## 8. Repository Evidence

The repository is the source of truth for actual delivery evidence. A planned workflow in this document is not proof that a CI pipeline, test suite, deployment platform, or independent review already exists.
