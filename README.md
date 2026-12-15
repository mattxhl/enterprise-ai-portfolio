# Enterprise AI Knowledge & Action Hub

A portfolio demonstration of an enterprise AI agent that combines grounded knowledge retrieval, PostgreSQL data, authorization, and evidence-aware answers.

## Live links

- [Start here: portfolio home](https://mattxhl.github.io/enterprise-ai-portfolio/)
- [V2 Agent Operations Visibility](https://mattxhl.github.io/enterprise-ai-portfolio/04-agent-operations.html)
- [V2 Answer Feedback & Regression Evaluation](https://mattxhl.github.io/enterprise-ai-portfolio/05-answer-quality.html)
- [Architecture & engineering decisions](https://mattxhl.github.io/enterprise-ai-portfolio/03-architecture.html)
- [Open the live Cloud Run demo](https://enterprise-ai-frontend-655698171583.us-west1.run.app)
- [View the public reader demonstration](https://mattxhl.github.io/enterprise-ai-portfolio/01-public-reader-demo.html)
- [View the role access demonstration](https://mattxhl.github.io/enterprise-ai-portfolio/02-role-access-demo.html)
- [Browse this portfolio repository](https://github.com/mattxhl/enterprise-ai-portfolio)

## Access the live demo

Start with the screenshot walkthroughs; they require no account. To use the live application, request assigned demo credentials from Matthew Xu. The reader account covers policy questions; HR reader permits employee queries; HR writer permits proposals and explicit approval/rejection. Writer self-approval is an intentional demo policy. The demonstrated writer path ends in rejection without a salary change.

## What the demo demonstrates

The public reader experience shows:

1. **Grounded answer with evidence** — the Calgary parking question returns the approved amount and cites its source.
2. **Authorization boundary** — the highest-paid employee question is denied because the public reader lacks the `employee_data_reader` role.
3. **Insufficient-evidence abstention** — the unsupported pet-llama policy question is declined when evidence is below the answer threshold.

See the [full screenshot walkthrough](https://mattxhl.github.io/enterprise-ai-portfolio/01-public-reader-demo.html).

## Role access walkthrough

The [local role demonstration](https://mattxhl.github.io/enterprise-ai-portfolio/02-role-access-demo.html) compares reader, HR reader, and HR writer accounts. It shows:

- The same employee query denied for the reader and answered for the HR reader.
- A pending salary-change proposal followed by rejection, without executing the change.
- A multi-step salary comparison with expandable execution-inspector evidence.
- Upload denials for all three normal accounts.
- Successful ingestion with a temporary `knowledge_manager` grant, duplicate detection, and cited retrieval. The temporary grant was removed after testing.

These screenshots were captured locally. Hosted sign-in is now enabled for assigned demo accounts; reader access, HR-reader queries, and writer proposal/rejection were also verified in the hosted app. Successful knowledge upload used a temporary local management-role grant.

## Technical highlights

- Streamlit frontend backed by FastAPI
- PostgreSQL and pgvector
- Retrieval-augmented generation with source citations
- Role-based authorization before protected tool access
- Evidence thresholds and safe abstention
- Google Cloud Run deployment
- Neon PostgreSQL with SSL
- Secret Manager and automated Cloud Build release validation
- Sanitized request telemetry and a separately authorized aggregate Operations dashboard
- Independent execution, answer-disposition and authorization-denial measurements
- Owned-answer feedback, protected review and evidence-gated findings
- Controlled failing-before/passing-after regression retained in Cloud Build

## Deployment evidence

Reviewed merges to main automatically start the Cloud Build release pipeline:

1. Builds and tests the backend and frontend images.
2. Publishes the tested images and acquires the shared release lock.
3. Runs migrations against the existing Neon database; no production database image is built.
4. Deploys both Cloud Run services and verifies readiness and 100% latest-revision traffic.
5. Removes its owned lock; browser checks remain separate.

Hosted demo login is enabled. Request demo credentials from Matthew Xu; passwords are not published in this repository. The private development repository contains the implementation, tests, and deployment configuration.

Automatic deployment was verified on November 15, 2026: PR 70 merged as `e21f822` and automatically started successful build `6e9c193d`. Final hosted login, policy-answer, inspector measurements and timeline checks passed. No local deployment command is required for future main merges.

## V1 scope

V1 feature scope is complete and frozen. Maintenance and documentation corrections may continue through reviewed PRs. Automated browser checks, automatic rollback, separate approver duties and narrower build permissions are deferred improvements. This is a portfolio demonstration, not a claim of enterprise production qualification.

## V2 Milestone 1: Agent Operations Visibility

The [Operations evidence page](https://mattxhl.github.io/enterprise-ai-portfolio/04-agent-operations.html)
documents the hosted demonstration of a sanitized PostgreSQL telemetry store and
protected aggregate dashboard. It extends the existing per-answer Inspector
without changing the frozen V1 boundary.

A recorded four-request snapshot from December 13, 2026 (America/Chicago) showed
two answered dispositions, one abstention and one denial. All four executions
completed successfully at the application level; this is not an accuracy score.
The private operator could view Operations, while the tab was hidden for all
three normal demo accounts. New browser requests subsequently increased the count.

The dashboard shows sample counts, independent outcome populations and measured
tool/provider/stage observations. Missing values remain unavailable; latency
percentiles are suppressed below five measured samples. Telemetry excludes raw
questions/answers, documents, employee values, credentials and raw traces.

Cloud Build checks and the maintenance release passed. A hosted SSL/read-only
cleanup dry-run reported zero expired and zero deleted rows. Physical deletion
was tested only in disposable PostgreSQL; a verified daily cleanup routine and
independent log/backup retention remain open. A sanitized request list remains a separate proposal.

## V2 Milestone 2: Answer Feedback and Regression Evaluation

The [answer-quality evidence page](https://mattxhl.github.io/enterprise-ai-portfolio/05-answer-quality.html) covers optional account-level feedback, a separately protected metadata review queue, review findings and a controlled synthetic regression. The hosted own-answer feedback and findings lifecycle were smoke-checked; the released evidence entry appeared in the reviewer selector.

A concrete evaluator defect was reproduced: the agent safely abstained after source provenance validation failed, but the evaluator did not recognize that strategy. The same focused test failed before correction and passed afterward using the shared abstention strategy definition. Cloud Build retains this regression alongside the existing golden suite. The evidence describes an evaluator defect, not an incorrect hosted answer or a general accuracy rate. No unrelated smoke-test vote was labeled a confirmed failure.

## Screenshot

![Public reader demo](docs/screenshots/01-public-reader-demo.png)
