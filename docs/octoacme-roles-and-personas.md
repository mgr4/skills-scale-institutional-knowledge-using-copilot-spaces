# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Delivery Managers / Scrum Masters

### Role Summary
Delivery Managers and Scrum Masters improve delivery flow by facilitating team cadence, ceremonies, and impediment removal. They help teams establish a predictable and sustainable way of working.

### Responsibilities
- Facilitate planning, standups, reviews, retrospectives, and other agreed ceremonies
- Remove or escalate delivery impediments and cross-team blockers
- Coach teams on flow, backlog readiness, and continuous improvement
- Track delivery health alongside the Project Manager

### Goals
- Improve predictability and reduce avoidable interruptions
- Maintain a sustainable delivery pace
- Increase team ownership of commitments and continuous improvement

### Typical Communication
- Daily team coordination and impediment tracking
- Sprint or iteration planning and reviews
- Retrospective actions and flow metrics

### Interactions and Decision Boundaries
- Partners with Product Managers to clarify priorities and sequencing.
- Works with Project Managers on dependencies, schedules, and delivery risks.
- Supports Developers by removing blockers and making team practices sustainable.
- Escalates risks that exceed team authority to the Project Manager or relevant stakeholders.

---

## Technical Leads / Architects

### Role Summary
Technical Leads and Architects set technical direction and guide implementation decisions. They balance maintainability, security, scalability, performance, and delivery constraints.

### Responsibilities
- Establish architecture, integration, and technical quality standards
- Lead design discussions and major technical trade-off decisions
- Review critical implementation approaches and identify technical risks
- Guide technical debt and modernization decisions

### Goals
- Deliver coherent, maintainable, and scalable solutions
- Make technical risks and trade-offs explicit
- Enable Developers to work consistently within architectural boundaries

### Typical Communication
- Technical design reviews and architecture decision records
- Planning estimates and implementation guidance
- Risk and dependency discussions with delivery leadership

### Interactions and Decision Boundaries
- Partners with Product Managers on feasibility and the cost of technical trade-offs.
- Guides Developers through design, coding standards, and peer reviews.
- Advises Project Managers on technical dependencies, risks, and sequencing.
- Escalates unresolved cross-system or organization-wide architecture decisions to appropriate technical governance.

---

## UX Designers / User Researchers

### Role Summary
UX Designers and User Researchers represent user needs throughout discovery and delivery. They turn evidence from users and stakeholders into usable, accessible experiences.

### Responsibilities
- Conduct user research and usability testing
- Create workflows, prototypes, and interaction designs
- Define accessibility and usability requirements
- Validate designs with users and delivery teams

### Goals
- Improve usability, accessibility, and task success
- Ensure delivery decisions are grounded in user evidence
- Reduce rework caused by late usability or requirements discoveries

### Typical Communication
- Research findings and usability reports
- Design critiques and prototype reviews
- Acceptance criteria and implementation walkthroughs

### Interactions and Decision Boundaries
- Works with Product Managers to define problems, validate assumptions, and assess outcomes.
- Collaborates with Developers on feasible implementation and design fidelity.
- Shares findings and adoption implications with stakeholders.
- Escalates unmet accessibility, usability, or user evidence requirements that affect scope or outcomes.

---

## QA Leads / Test Managers

### Role Summary
QA Leads and Test Managers own test strategy and quality confidence. They coordinate quality activities and help the team define what release readiness means.

### Responsibilities
- Define test strategy, coverage, environments, and automation priorities
- Establish quality gates and defect triage practices
- Confirm that acceptance criteria are testable
- Provide release readiness assessments

### Goals
- Prevent defects and reduce escaped failures
- Improve confidence in release decisions
- Balance test coverage, automation, and delivery speed

### Typical Communication
- Test plans and quality dashboards
- Defect triage and release readiness reviews
- Planning discussions about test effort and dependencies

### Interactions and Decision Boundaries
- Partners with Developers on testability, automation, and defect resolution.
- Clarifies acceptance criteria with Product Managers.
- Reports quality risks and test dependencies to Project Managers.
- Escalates critical defects or unresolved quality gates that may block release or violate commitments.

---

## Security / Compliance Leads

### Role Summary
Security and Compliance Leads ensure that delivery work meets applicable security, privacy, and regulatory requirements. They translate controls into actionable project and engineering decisions.

### Responsibilities
- Define security and compliance requirements and controls
- Review design, implementation, and release risks
- Coordinate remediation and evidence collection
- Support audits and required approvals

### Goals
- Reduce security, privacy, and compliance exposure
- Make control requirements clear and measurable
- Produce evidence needed for assurance and audits

### Typical Communication
- Threat, control, and compliance reviews
- Risk records and remediation plans
- Security and audit readiness updates

### Interactions and Decision Boundaries
- Advises Technical Leads and Developers on secure design and remediation.
- Raises control gaps and required scope changes to the Project Manager.
- Works with Product Managers and stakeholders on risk acceptance and regulatory priorities.
- Escalates unmitigated or non-compliant risks through the organization's defined security or governance path.

---

## Operations / SRE Leads

### Role Summary
Operations and SRE Leads prepare services for reliable production use. They focus on observability, supportability, incident response, and service-level outcomes.

### Responsibilities
- Define operational readiness and reliability requirements
- Establish monitoring, alerting, dashboards, and runbooks
- Plan incident response and ownership models
- Review release and capacity risks

### Goals
- Improve availability and reduce operational toil
- Accelerate detection, response, and recovery
- Ensure delivery teams can operate and support services responsibly

### Typical Communication
- Operational readiness reviews
- Service-level and incident reviews
- Deployment and release planning

### Interactions and Decision Boundaries
- Collaborates with Developers and Technical Leads on production design and observability.
- Coordinates release readiness and operational dependencies with Project Managers.
- Aligns service expectations and risk acceptance with stakeholders.
- Escalates service risks or unresolved operational readiness gaps that could affect a release.

---

## Data / Analytics Leads

### Role Summary
Data and Analytics Leads ensure that projects define, collect, and use the evidence needed to measure outcomes. They turn measurement goals into reliable data requirements and reports.

### Responsibilities
- Define measurement plans and success metrics
- Specify instrumentation, event, and data quality requirements
- Validate dashboards and analytics results
- Interpret findings and communicate evidence gaps

### Goals
- Produce trustworthy outcome and adoption data
- Detect implementation or data-quality issues early
- Improve decisions through consistent measurement

### Typical Communication
- Metrics specifications and instrumentation reviews
- Dashboard and experiment readouts
- Data quality and dependency discussions

### Interactions and Decision Boundaries
- Partners with Product Managers to refine outcome metrics and interpret results.
- Works with Developers on event schemas, implementation, and data quality.
- Coordinates reporting needs and dependencies with Project Managers.
- Escalates material data gaps or invalid measurements that could undermine project decisions.

---

## Customer Support Leads

### Role Summary
Customer Support Leads represent customer-facing operations and feedback. They ensure support teams are prepared for changes and that recurring customer issues inform delivery priorities.

### Responsibilities
- Analyze customer issues and recurring pain points
- Prepare support documentation, knowledge, and escalation paths
- Validate release communications and support readiness
- Share adoption feedback and emerging customer risks

### Goals
- Improve customer experience and support effectiveness
- Reduce avoidable support volume and confusion
- Ensure teams learn quickly from customer outcomes

### Typical Communication
- Support readiness reviews and customer issue summaries
- Release notes and escalation guidance
- Feedback and adoption updates

### Interactions and Decision Boundaries
- Provides customer evidence to Product Managers for prioritization.
- Works with UX Designers on usability issues and support needs.
- Coordinates known issues and release communications with delivery teams and Project Managers.
- Escalates widespread, severe, or safety-critical customer issues through the agreed support and stakeholder channels.

---

## Engaging Additional Personas

Additional personas should be engaged when project needs are identified during initiation or planning. The Project Manager maintains the team and communication plan, the Product Manager validates the value and outcome needs, and the responsible leads agree on the decision authority and handoffs for their specialty. Specialists should be documented in project roles and plans before they are needed, so gaps, duplicate ownership, and late escalations do not delay delivery.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

