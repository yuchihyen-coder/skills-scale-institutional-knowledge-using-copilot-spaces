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

## Additional Roles

Teams should assign these roles when the work requires a dedicated owner. Smaller teams may combine responsibilities with the core personas, but the accountability for each activity should remain explicit.

### Release Manager

**Role Summary:** Owns release readiness, deployment coordination, and go/no-go checkpoints.

**Responsibilities:**
- Coordinate release candidates, deployment windows, rollback plans, and release notes
- Facilitate go/no-go decisions and confirm that required approvals are complete
- Communicate release status and timing to stakeholders

**Goals:**
- Produce predictable, low-risk releases
- Ensure deployments are reversible and measurable

**Typical Communication:**
- Pre-release readiness reviews
- Deployment status updates
- Post-release verification and incident handoffs

**Decision / Approval Boundaries:**
- May recommend or record a go/no-go decision within the agreed release policy
- Cannot waive unresolved Product, QA, Security, or operational acceptance requirements

**Key Interactions:**
- Works with Developers on release candidates and rollback readiness
- Works with the Project Manager on schedules and stakeholder communications
- Works with QA and Security on acceptance gates
- Works with the Operations Lead on deployment observability and incident readiness

### UX / Design Lead

**Role Summary:** Translates customer and usability needs into workflows and designs.

**Responsibilities:**
- Research users and clarify usability expectations
- Create interaction flows, prototypes, and design specifications
- Incorporate accessibility, usability, and feedback expectations into delivery work

**Goals:**
- Improve customer usability and product consistency
- Reduce design rework by resolving experience decisions early

**Typical Communication:**
- Design reviews and usability sessions
- Design specifications and acceptance examples
- Handoff and implementation reviews

**Decision / Approval Boundaries:**
- Approves experience and interaction decisions within the agreed product design direction
- Escalates changes that affect scope, success metrics, or product strategy to the Product Manager

**Key Interactions:**
- Collaborates with Product Managers on customer needs and requirements
- Works with Developers on feasible, maintainable implementation
- Works with QA on usability and acceptance expectations

### Scrum Master / Delivery Facilitator

**Role Summary:** Improves team flow, facilitates ceremonies, removes delivery obstacles, and protects the team's focus.

**Responsibilities:**
- Facilitate planning, standups, reviews, and retrospectives
- Identify and remove team-level impediments
- Support a healthy backlog flow and working agreements

**Goals:**
- Improve delivery predictability and team effectiveness
- Reduce avoidable waiting and coordination waste

**Typical Communication:**
- Daily team facilitation
- Retrospectives and continuous-improvement tracking
- Impediment and dependency discussions

**Decision / Approval Boundaries:**
- May facilitate team decisions and working agreements
- Does not independently change product priority or delivery commitments

**Key Interactions:**
- Works with the Project Manager on risks and delivery plans
- Works with Developers and Product Managers on backlog flow and priority trade-offs
- Helps surface cross-team dependencies for escalation

### Quality Assurance / Test Lead

**Role Summary:** Defines test strategy, coordinates manual and automated validation, and confirms acceptance readiness.

**Responsibilities:**
- Define test coverage and validation approach
- Coordinate functional, regression, integration, and end-to-end testing
- Report quality status and unresolved acceptance risks

**Goals:**
- Prevent defects from reaching customers
- Make quality risks visible before release decisions

**Typical Communication:**
- Test-plan reviews
- Quality dashboards and defect triage
- Acceptance-readiness reviews

**Decision / Approval Boundaries:**
- Recommends acceptance readiness based on test evidence
- Escalates unmitigated quality risks rather than approving them without required stakeholders

**Key Interactions:**
- Partners with Developers on testability and regression coverage
- Works with Product Managers on acceptance criteria
- Works with Security on security test coverage
- Works with Release Managers at acceptance gates

### Security Lead

**Role Summary:** Establishes security requirements, reviews risk, and owns security guidance for releases.

**Responsibilities:**
- Define security requirements and threat considerations
- Coordinate security reviews and testing
- Guide incident escalation and remediation priorities

**Goals:**
- Reduce security exposure in implementation and operations
- Make security risk explicit and actionable

**Typical Communication:**
- Threat and risk reviews
- Security findings and remediation tracking
- Release and incident escalations

**Decision / Approval Boundaries:**
- Approves or rejects security acceptance within the organization's security policy
- Escalates critical or unresolved risks to Security on-call and Sponsor-level stakeholders as required

**Key Interactions:**
- Coordinates with Developers on secure implementation
- Works with QA on security testing
- Works with the Project Manager on escalations and delivery risk
- Works with Release Managers on security release gates

### Site Reliability / Operations Lead

**Role Summary:** Owns operational readiness, observability, reliability targets, and incident coordination.

**Responsibilities:**
- Define operational readiness and reliability requirements
- Coordinate monitoring, alerting, capacity planning, and runbooks
- Lead or support incident response and operational handoffs

**Goals:**
- Maintain reliable and observable services
- Reduce incident detection, recovery, and impact time

**Typical Communication:**
- Operational readiness reviews
- Reliability and incident reports
- Runbook and escalation planning

**Decision / Approval Boundaries:**
- Approves operational readiness when defined criteria are met
- Can recommend blocking a release for unmitigated operational risk

**Key Interactions:**
- Works with Developers on instrumentation and runbooks
- Works with Release Managers on deployment readiness
- Works with the Project Manager on operational risks and escalations
- Works with Customer Success / Support to prepare incident and support processes

### Customer Success / Support Lead

**Role Summary:** Represents customer impact and operational support needs.

**Responsibilities:**
- Share customer feedback, adoption patterns, and support trends
- Prepare support materials and teams for releases
- Report incidents or blockers that affect customers

**Goals:**
- Improve customer readiness and adoption
- Reduce unresolved customer impact

**Typical Communication:**
- Customer-feedback reviews
- Release readiness and support handoffs
- Incident and escalation updates

**Decision / Approval Boundaries:**
- Provides required customer-impact input and support readiness evidence
- Escalates customer or support commitments that conflict with product or delivery decisions

**Key Interactions:**
- Shares feedback and adoption insights with Product Managers
- Works with Release Managers to prepare support for releases
- Reports incidents or blockers to the delivery team and Operations Lead

### Data / Compliance Lead

**Role Summary:** Advises on data governance, privacy, regulatory obligations, reporting, and evidence where applicable.

**Responsibilities:**
- Interpret applicable data, privacy, and regulatory requirements
- Coordinate evidence and audit needs
- Identify compliance risks and required controls

**Goals:**
- Reduce compliance and data-governance risk
- Ensure required evidence is available before decisions or releases

**Typical Communication:**
- Compliance and privacy reviews
- Data-control and evidence tracking
- Escalations to Legal / Compliance stakeholders

**Decision / Approval Boundaries:**
- Provides compliance guidance and required-approval status
- Escalates legal or regulatory interpretation to authorized Legal / Compliance stakeholders

**Key Interactions:**
- Coordinates with Product Managers on data and regulatory requirements
- Works with Security and QA on controls and testing evidence
- Works with Operations on data handling and operational controls

## Responsibility Matrix

| Activity | Accountable lead | Key partners |
|---|---|---|
| Product direction and acceptance criteria | Product Manager | UX, QA, Developers |
| Schedule, risks, and stakeholder communication | Project Manager | Delivery Facilitator, Product Manager |
| Implementation and technical testability | Developer | QA, UX, Security |
| Release readiness and go/no-go coordination | Release Manager | QA, Security, Operations |
| User experience and design acceptance | UX / Design Lead | Product Manager, Developers, QA |
| Team flow and impediment removal | Scrum Master / Delivery Facilitator | Project Manager, Developers, Product Manager |
| Quality strategy and acceptance evidence | QA / Test Lead | Developers, Product Manager, Security |
| Security requirements and risk guidance | Security Lead | Developers, QA, Project Manager |
| Operational readiness and incident response | Operations Lead | Developers, Release Manager, Project Manager |
| Customer impact and support readiness | Customer Success / Support Lead | Product Manager, Release Manager, Operations |
| Data, privacy, and compliance evidence | Data / Compliance Lead | Product Manager, Security, QA, Operations |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

