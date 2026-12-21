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

## Release Managers

### Role Summary
Release Managers coordinate release readiness and deployment activities. They make the process from approved code to a controlled production launch explicit, including sequencing, rollback planning, environment handoffs, and stakeholder communications.

### Responsibilities
- Create release plans and deployment checklists
- Coordinate release windows, approvals, and stakeholder communications
- Verify that rollback and incident-response plans are ready
- Track release dependencies and outstanding go/no-go risks
- Document the go/no-go decision and the designated approver or exception owner
- Record release outcomes and follow-up actions

### Goals
- Deliver controlled, low-risk releases
- Reduce deployment surprises and rollback frequency
- Keep launch communications accurate and timely

### Typical Communication
- Release readiness reviews and go/no-go meetings
- Deployment plans, status updates, and runbooks
- Launch announcements and post-release summaries

### Interactions with Existing Roles
- Works with **Project Managers** to align release scope, milestones, risks, and dependencies.
- Works with **Developers** to confirm deployment readiness, technical sequencing, and rollback steps.
- Works with **Product Managers** to understand customer impact, launch scope, and communication needs.
- Facilitates the go/no-go decision, but the designated release approver or exception owner retains final decision authority under the project's policy.

---

## QA Leads

### Role Summary
QA Leads define the quality strategy and establish practical quality gates across automated and manual testing. They help the team detect defects early and make release quality risks visible.

### Responsibilities
- Define test strategy, coverage, and quality gates
- Coordinate automated, integration, exploratory, and acceptance testing
- Track defects, test results, and unresolved quality risks
- Review acceptance criteria and testability with the team
- Recommend release decisions when quality conditions are unmet
- Escalate unmet quality gates until the designated approver or exception owner makes and records a decision

### Goals
- Prevent defects from reaching customers
- Maintain sufficient, measurable test coverage
- Resolve quality risks before they become delivery surprises

### Typical Communication
- Test plans and quality dashboards
- Defect triage and release readiness reviews
- Test-result summaries and quality risk escalations

### Interactions with Existing Roles
- Works with **Developers** on testability, defect prevention, root-cause analysis, and fixes.
- Works with **Product Managers** to clarify acceptance criteria and realistic user scenarios.
- Works with **Project Managers** to plan testing work, track defects, and raise schedule or release risks.
- Recommends whether quality gates have been met; the designated approver decides whether to release or accept an exception.

---

## UX and Design Leads

### Role Summary
UX and Design Leads translate user and business needs into accessible, usable product experiences. They lead discovery, interaction design, validation, and design consistency across the product.

### Responsibilities
- Facilitate user research and synthesize findings
- Create workflows, prototypes, and interaction specifications
- Define usability and accessibility expectations
- Conduct design reviews and usability validation
- Maintain alignment across patterns and design standards

### Goals
- Improve usability, accessibility, and user satisfaction
- Reduce rework caused by unclear or unvalidated design decisions
- Deliver a consistent experience across features

### Typical Communication
- Discovery workshops and usability reviews
- Prototypes, design specifications, and acceptance examples
- Accessibility and design critique sessions

### Interactions with Existing Roles
- Works with **Product Managers** to frame problems, prioritize user needs, and validate outcomes.
- Works with **Developers** to clarify feasibility, implementation details, and design constraints.
- Works with **Project Managers** to identify design dependencies, reviews, and decision milestones.

---

## Business and Data Analysts

### Role Summary
Business and Data Analysts clarify detailed requirements and connect delivery decisions to measurable business and operational outcomes. They turn stakeholder needs and data into clear, actionable information for the delivery team.

### Responsibilities
- Analyze stakeholder and operational needs
- Document detailed requirements, assumptions, and edge cases
- Define or refine success metrics and reporting needs
- Validate data availability and interpretation
- Support prioritization and outcome measurement

### Goals
- Increase requirement clarity and completeness
- Improve the accuracy of decisions and outcome reporting
- Ensure delivered work supports measurable business needs

### Typical Communication
- Requirement and process workshops
- Metrics definitions and analysis summaries
- Traceability notes and stakeholder decision logs

### Interactions with Existing Roles
- Works with **Product Managers** to clarify business outcomes, success metrics, and prioritization.
- Works with **Project Managers** to document scope assumptions, dependencies, and decision impacts.
- Works with **Developers** to define data needs, integrations, edge cases, and technical assumptions.

---

## Security and Compliance Leads

### Role Summary
Security and Compliance Leads define and validate applicable security, privacy, and regulatory requirements. They provide independent guidance on risk treatment and required evidence for release approval.

### Responsibilities
- Identify security, privacy, and compliance obligations
- Review designs and implementations for relevant risks
- Coordinate required assessments, controls, and evidence
- Advise on incident and vulnerability response requirements
- Track unresolved findings and release exceptions
- Ensure residual security or compliance risk is assigned to a designated risk owner for documented acceptance

### Goals
- Reduce security and compliance risk
- Ensure required controls and evidence are in place
- Enable informed decisions about residual risk

### Typical Communication
- Threat and compliance reviews
- Security findings and remediation plans
- Risk acceptance or exception records

### Interactions with Existing Roles
- Works with **Developers** to embed secure implementation practices and resolve findings.
- Works with **Project Managers** to include assessments, evidence, dependencies, and escalation paths in plans.
- Works with **Product Managers** to balance regulatory and security requirements with customer and business needs.
- Participates with **Release Managers** when required controls or approvals block or qualify a launch.
- Advises on residual risk and required controls; the designated security, compliance, or business risk owner decides whether to accept an exception.

---

## Role Participation
Roles can be filled by dedicated people or combined across team members, depending on project size and risk. The personas above are added when the project needs explicit ownership, rather than as a requirement for every project.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

