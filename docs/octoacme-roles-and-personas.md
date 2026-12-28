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

## Delivery / Engineering Leads

### Role Summary
Delivery / Engineering Leads set technical direction, guide implementation sequencing, and align engineering capacity with project commitments. They own architecture and delivery trade-offs while remaining accountable to the Product Manager's outcomes and the Project Manager's plan.

### Responsibilities
- Recommend architecture, technical approaches, and implementation phases
- Coordinate capacity, dependencies, and technical risk across delivery teams
- Support Developers with design review and problem resolution
- Partner with QA to define testable designs and quality gates
- Escalate material delivery risks and technical constraints

### Goals
- Deliver reliable, maintainable solutions at an appropriate pace
- Keep technical debt and delivery risk visible and managed
- Improve implementation consistency and team health

### Interactions with Existing Roles
- With **Product Managers**, clarify feasibility, scope trade-offs, and outcome constraints.
- With **Project Managers**, communicate capacity, dependencies, milestones, and escalations.
- With **Developers**, set technical standards and support implementation decisions.
- With **QA/Testing**, agree on testability, quality risks, and release criteria.
- With **Stakeholders**, provide technical summaries and options when decisions affect scope or timing.

---

## QA / Test Leads

### Role Summary
QA / Test Leads own the test strategy and quality evidence needed for confident delivery. They turn acceptance criteria into practical verification and help the team identify defects and quality risks early.

### Responsibilities
- Define test approaches, environments, coverage, and quality gates
- Participate in backlog refinement and acceptance-criteria review
- Coordinate functional, integration, end-to-end, and exploratory testing
- Triage defects and communicate release readiness
- Improve reusable test practices and quality metrics

### Goals
- Detect defects before they affect customers
- Make quality status and residual risk visible
- Ensure acceptance criteria are measurable and testable

### Interactions with Existing Roles
- With **Product Managers**, validate acceptance criteria and customer-facing behavior.
- With **Project Managers**, report quality risks, testing progress, and release dependencies.
- With **Developers**, provide test coverage feedback and collaborate on defect resolution.
- With **Delivery / Engineering Leads**, align test strategy with architecture and quality gates.
- With **Stakeholders**, explain readiness, known issues, and quality trade-offs when requested.

---

## Release / Deployment Leads

### Role Summary
Release / Deployment Leads coordinate the people and controls needed to deliver a safe, observable release. They own rollout sequencing, rollback readiness, and operational handoff for work released to production.

### Responsibilities
- Create and maintain the release plan and deployment checklist
- Coordinate deployment windows, approvals, and communications
- Verify rollback, recovery, and post-deployment checks
- Track release issues and escalate blockers
- Coordinate operational handoff with support and on-call teams

### Goals
- Reduce deployment risk and recovery time
- Deliver consistent, well-communicated releases
- Ensure every release has a clear owner and rollback path

### Interactions with Existing Roles
- With **Developers** and **Delivery / Engineering Leads**, confirm implementation and deployment readiness.
- With **QA / Test Leads**, confirm that smoke tests and acceptance evidence are complete.
- With **Project Managers**, align release timing, stakeholder communications, and risk updates.
- With **Stakeholders** and support teams, communicate changes, known issues, and support needs.

---

## UX / Design Leads

### Role Summary
UX / Design Leads represent customer needs in interaction design and ensure that products are usable, accessible, and consistent. They bridge product intent and implementation details.

### Responsibilities
- Research and frame customer problems and user journeys
- Create interaction patterns, prototypes, and design specifications
- Validate usability, accessibility, and visual consistency
- Identify design risks and trade-offs early
- Maintain design feedback and usability findings

### Goals
- Improve customer usability and adoption
- Reduce implementation ambiguity
- Build consistent experiences across product surfaces

### Interactions with Existing Roles
- With **Product Managers**, turn problems and outcomes into clear experience requirements.
- With **Developers** and **Delivery / Engineering Leads**, validate feasibility and clarify implementation details.
- With **QA / Test Leads**, define experience acceptance criteria and usability checks.
- With **Project Managers**, flag design dependencies and required review cycles.
- With **Stakeholders**, present options and incorporate customer or business feedback.

---

## Security Leads

### Role Summary
Security Leads provide security requirements and risk guidance across the project lifecycle. They help teams build appropriate controls and escalate unresolved threats or compliance concerns.

### Responsibilities
- Define applicable security requirements and threat models
- Review architecture and implementation for material security risks
- Coordinate security testing, remediation, and verification
- Support incident response planning and escalation
- Track security actions and exceptions

### Goals
- Reduce security exposure and compliance risk
- Integrate security decisions into normal delivery work
- Ensure identified risks have owners and mitigation plans

### Interactions with Existing Roles
- With **Delivery / Engineering Leads** and **Developers**, review designs and implementation decisions.
- With **QA / Test Leads**, define and verify security test coverage.
- With **Project Managers**, track mitigations, exceptions, and escalation needs.
- With **Product Managers** and **Stakeholders**, explain risk trade-offs that affect scope or timing.

---

## DevOps / Site Reliability Engineers (SRE)

### Role Summary
DevOps / Site Reliability Engineers improve delivery and production reliability through automation, observability, capacity planning, and operational controls. They help teams make services supportable before and after release.

### Responsibilities
- Improve CI/CD pipelines, environments, and deployment automation
- Define service readiness, monitoring, alerting, and capacity requirements
- Support incident response, recovery, and operational reviews
- Identify reliability dependencies and operational risks
- Coordinate runbooks and on-call or support readiness

### Goals
- Increase delivery reliability and deployment frequency
- Reduce mean time to detect and recover from incidents
- Improve operational visibility and service sustainability

### Interactions with Existing Roles
- With **Developers**, improve build, telemetry, and operational readiness.
- With **Delivery / Engineering Leads**, assess architecture and scaling risks.
- With **QA / Test Leads**, support environments, smoke testing, and resilience checks.
- With **Project Managers**, communicate operational dependencies and rollout risk.
- With **Release / Deployment Leads**, coordinate safe deployment and recovery procedures.

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads establish how project outcomes will be measured and ensure teams collect reliable evidence. They translate product goals into instrumentation, baselines, dashboards, and decisions.

### Responsibilities
- Define measurement plans and success-metric baselines
- Specify event, log, and dashboard requirements
- Validate data quality and interpret results
- Support experiments and post-release evaluation
- Communicate findings and data limitations

### Goals
- Make project outcomes measurable
- Improve the quality and use of data in decisions
- Provide consistent evidence for benefits and trade-offs

### Interactions with Existing Roles
- With **Product Managers**, refine success metrics and evaluate outcomes.
- With **Developers**, define instrumentation and data contracts.
- With **Delivery / Engineering Leads**, assess collection and reporting feasibility.
- With **QA / Test Leads**, verify event behavior and data quality.
- With **Project Managers** and **Stakeholders**, report progress against agreed measures.

---

## Change / Communications Leads

### Role Summary
Change / Communications Leads prepare stakeholders, users, and support teams for project changes. They coordinate adoption planning, enablement, and feedback so delivery does not end at deployment.

### Responsibilities
- Plan stakeholder and customer communications
- Develop training, documentation, and support enablement
- Identify impacted groups and change risks
- Coordinate rollout timing and feedback channels
- Track adoption issues and feed insights back to delivery teams

### Goals
- Improve stakeholder readiness and adoption
- Reduce avoidable confusion and support demand
- Ensure known issues and changes are communicated accurately

### Interactions with Existing Roles
- With **Product Managers**, align messages with customer and business outcomes.
- With **Project Managers**, coordinate timing, stakeholder plans, and change risks.
- With **UX / Design Leads**, ensure user-facing guidance reflects the intended experience.
- With **QA / Test Leads** and support teams, communicate known issues and readiness information.
- With **Stakeholders**, collect input and report adoption feedback.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

