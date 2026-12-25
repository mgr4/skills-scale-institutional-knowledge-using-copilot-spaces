# OctoAcme Project Management Docs

OctoAcme manages cross-functional work through a lightweight, customer-focused lifecycle. Projects begin with initiation, where the team defines the problem, measurable goals, stakeholders, initial timeline, risks, and a go/no-go decision. Approved work moves into planning, where the backlog is prioritized and estimated, acceptance criteria and the Definition of Done are established, ownership is clear, and dependencies and milestones are mapped.

Delivery is iterative and visible. Developers implement and test small increments, QA validates acceptance criteria, and work moves through a GitHub Projects board from backlog to ready, in progress, review, QA, and done. Daily standups identify progress and blockers, while weekly delivery syncs review status and risks and sprint or milestone demos gather feedback. Pull requests remain small when practical, include linked issues and acceptance criteria, run automated tests and linting in CI, and require review before merging.

Communication and risk management keep stakeholders aligned throughout the lifecycle. The Project Manager coordinates schedules, risks, dependencies, and status reporting; the Product Manager owns outcomes, prioritization, and success measurement; developers own implementation and technical quality; and stakeholders provide inputs and approvals. A single source of truth, weekly status updates, and an owner-based risk register make decisions and blockers transparent. Escalation progresses from team triage to the PM and Product Lead and then to sponsors for business-impacting issues.

OctoAcme releases production changes only after acceptance criteria are met, CI and security checks pass, smoke tests and release notes are prepared, and rollback plans are documented. Deployments may use staging before production, followed by post-deployment verification and stakeholder communication. Retrospectives after sprints, releases, milestones, and incidents identify what worked and what should improve, with dated, owned actions tracked back in the backlog. Quality practices include unit and integration tests, critical-flow smoke tests, security scanning, manual QA when needed, metrics dashboards, and regular follow-through on continuous-improvement actions.

## Documentation index

- [Project Management Overview](octoacme-project-management-overview.md) - Introduction to OctoAcme's principles, roles, artifacts, lifecycle, and communication cadence.
- [Project Initiation](octoacme-project-initiation.md) - Validate a proposed project, align stakeholders, define success, and decide whether to enter planning.
- [Project Planning](octoacme-project-planning.md) - Turn an approved initiative into an estimated backlog, milestone plan, Definition of Done, and risk-managed delivery plan.
- [Execution and Tracking](octoacme-execution-and-tracking.md) - Manage team cadence, project-board workflows, pull requests, quality checks, metrics, and blocker escalation.
- [Risks and Communication](octoacme-risks-and-communication.md) - Maintain the risk register and establish stakeholder updates, communication templates, and escalation paths.
- [Release and Deployment](octoacme-release-and-deployment.md) - Standardize release requirements, deployment steps, verification, rollback, incident response, and release notes.
- [Retrospective and Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) - Capture lessons and convert them into prioritized, owned improvement actions.
- [Roles and Personas](octoacme-roles-and-personas.md) - Understand responsibilities, goals, and communication patterns for developers, Product Managers, and Project Managers.
