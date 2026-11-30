# OctoAcme Project Management Docs

This folder collects OctoAcme's project management guidance. OctoAcme uses a customer-first, iterative lifecycle with clear ownership, measurable outcomes, and regular feedback.

## Project management process overview

Projects begin with **initiation**: validate the business need and measurable outcomes, identify stakeholders and a champion, outline milestones, risks, dependencies, and resource needs, then decide whether to proceed to planning. During **planning**, the team turns approved work into prioritized, estimable increments with owners, acceptance criteria, a Definition of Done, a release plan, and a documented approach to risks and dependencies.

During **execution**, the team tracks work on a project board, collaborates through small pull requests, and uses standups, delivery syncs, demos, and stakeholder updates to surface progress, decisions, risks, and blockers. The PM coordinates schedules, risks, dependencies, and communications; the Product Manager owns outcomes and priorities; developers build and test; QA validates acceptance and quality; and stakeholders provide input and approvals. Blockers escalate from the team to the PM and Product Lead, then to the sponsor when business impact warrants.

Quality is built into delivery through acceptance criteria and Definition of Done, automated CI tests and linting, unit and integration tests, security scanning, code review, and manual QA or end-to-end smoke tests where appropriate. **Release** requires acceptance criteria to be met, passing CI and security checks, release notes, smoke-test preparation, and a rollback or mitigation plan; teams deploy, verify, and communicate the release. After a sprint, release, milestone, or incident, **retrospectives** capture learnings and assign a small number of owned, time-bound improvement actions.

## Process documents

- [Execution & Tracking](octoacme-execution-and-tracking.md) — day-to-day workflows, team rhythm, quality checks, metrics, and blocker escalation.
- [Project Initiation Guide](octoacme-project-initiation.md) — validating and authorizing proposed work, with a one-pager and decision gate.
- [Project Management Overview](octoacme-project-management-overview.md) — lifecycle, principles, roles, artifacts, and communication cadence.
- [Project Planning](octoacme-project-planning.md) — kickoff, backlog, estimates, Definition of Done, milestones, risks, and dependencies.
- [Release & Deployment Guide](octoacme-release-and-deployment.md) — release readiness, deployment checks, rollback, incident response, and release notes.
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — retrospective structure and follow-up improvement actions.
- [Risk Management & Communication](octoacme-risks-and-communication.md) — risk register, stakeholder updates, incident communications, and escalation paths.
- [Roles and Personas](octoacme-roles-and-personas.md) — responsibilities, goals, and communication patterns for developers, Product Managers, and Project Managers.
