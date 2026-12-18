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

## Delivery Leads / Scrum Masters

### Role Summary
Delivery Leads (including Scrum Masters where that title is used) support the delivery team's day-to-day flow and continuous improvement. They facilitate the team's agreed ways of working; they do not replace the Project Manager's accountability for overall plans, stakeholder coordination, and project risks.

### Responsibilities
- Facilitate standups, iteration planning, reviews, and retrospectives as agreed by the team
- Make blockers, work-in-progress, and delivery trends visible
- Help the team resolve impediments or escalate those outside its control
- Encourage small, testable increments and improvement actions

### Goals
- Maintain a sustainable and predictable delivery flow
- Reduce time lost to unresolved blockers and unclear handoffs
- Help the team act on retrospective improvements

### Typical Communication
- Daily coordination with Developers and QA / Test Leads
- Regular planning and priority alignment with the Product Manager
- Delivery risk and dependency updates with the Project Manager

### Interactions with Existing Roles
- Partners with the Project Manager on delivery risks, dependencies, and schedule impacts while leaving project-level ownership with the Project Manager
- Works with Developers and QA / Test Leads to surface blockers and improve workflow
- Coordinates with the Product Manager to ensure the team understands priorities and acceptance criteria; scope and priority decisions remain with the Product Manager

---

## UX / Product Designers

### Role Summary
UX / Product Designers research and shape usable, accessible experiences that address customer needs and support product outcomes.

### Responsibilities
- Translate user research and customer needs into journeys, flows, and prototypes
- Define interaction and visual design requirements, including accessibility considerations
- Validate designs through feedback and usability testing
- Document design decisions and reusable patterns for implementation

### Goals
- Make product experiences useful, understandable, and accessible
- Identify usability risks early enough to influence scope and design
- Ensure delivered experiences align with user needs and product outcomes

### Typical Communication
- Discovery and design reviews with the Product Manager and stakeholders
- Ongoing design handoffs and implementation reviews with Developers
- Usability and acceptance discussions with QA / Test Leads

### Interactions with Existing Roles
- Works with the Product Manager to clarify user problems, explore solutions, and validate outcomes; product priorities remain with the Product Manager
- Collaborates with Developers on feasibility, interaction details, and implementation trade-offs
- Partners with QA / Test Leads to include usability and accessibility scenarios in acceptance and test coverage
- Shares user research and design rationale with the Project Manager when it affects scope, dependencies, or milestones

---

## QA / Test Leads

### Role Summary
QA / Test Leads coordinate the quality strategy for a project or release, helping the team identify risks and verify that the product meets agreed acceptance criteria.

### Responsibilities
- Define a proportionate test approach covering functional, integration, regression, and relevant non-functional risks
- Clarify testable acceptance criteria with the Product Manager and delivery team
- Coordinate manual and automated testing, track defects, and report quality risks
- Confirm required test evidence and communicate test readiness and gaps

### Goals
- Find important defects before release and reduce regressions
- Make quality status and residual risk visible to decision-makers
- Ensure critical customer workflows are validated

### Typical Communication
- Frequent test planning and defect triage with Developers
- Acceptance-criteria alignment with the Product Manager and UX / Product Designer
- Readiness and smoke-test coordination with the Release Manager

### Interactions with Existing Roles
- Collaborates with Developers to design testable changes and prioritize defect resolution; Developers remain responsible for the quality of their implementation
- Works with the Product Manager and UX / Product Designer to ensure acceptance criteria cover intended product behavior and user needs
- Reports project-level quality risks and schedule impacts to the Project Manager
- Provides test results and outstanding risks to the Release Manager for the release decision

---

## Release Managers

### Role Summary
Release Managers coordinate the readiness and execution of releases across teams. They make release requirements and handoffs explicit; release approval authority follows the organization's defined policy.

### Responsibilities
- Maintain release scope, readiness criteria, schedule, and approval checklist
- Coordinate release notes, deployment windows, and stakeholder communications
- Confirm rollback or mitigation plans and post-deployment verification steps
- Track readiness issues and coordinate escalation when release criteria are not met

### Goals
- Deliver releases in a controlled, well-communicated manner
- Reduce avoidable deployment risk and uncertainty
- Ensure post-release verification and follow-up are completed

### Typical Communication
- Readiness reviews with the Project Manager, Developers, QA / Test Lead, and SRE / Operations
- Deployment coordination with service owners and on-call teams
- Release updates to Product Managers, Customer Support / Customer Success, and stakeholders

### Interactions with Existing Roles
- Coordinates dates, scope impacts, and stakeholder updates with the Project Manager
- Confirms technical readiness with Developers and test evidence with the QA / Test Lead
- Partners with SRE / Operations on deployment, monitoring, rollback, and incident handoff
- Works with the Product Manager and Customer Support / Customer Success on release communication and customer impact

---

## DevOps / Site Reliability Engineers (SRE / Operations)

### Role Summary
DevOps and SRE / Operations roles help teams deliver and operate services safely and reliably. The specific title and division of duties vary by organization; service owners and on-call responsibilities should be explicit for each project.

### Responsibilities
- Build and maintain delivery automation, deployment tooling, and operational environments
- Define and monitor reliability objectives, service health, and actionable alerts
- Advise on capacity, resilience, observability, and operational readiness
- Participate in incident response, recovery, and follow-up improvements

### Goals
- Keep services reliable, observable, and recoverable
- Reduce deployment toil and mean time to restore service
- Ensure operational risks are addressed before and after release

### Typical Communication
- Design and readiness reviews with Developers and the Release Manager
- Reliability and incident updates with the Project Manager and Product Manager
- On-call handoffs and operational coordination with support teams

### Interactions with Existing Roles
- Partners with Developers on deployment automation, observability, resilience, and production readiness
- Coordinates with the Release Manager on deployment windows, monitoring, rollback, and release handoff
- Shares operational risks, incidents, and mitigation needs with the Project Manager; the Project Manager tracks project-level dependencies and escalation
- Works with the Product Manager to understand service impact and prioritize reliability work against product outcomes

---

## Security / Compliance Representatives

### Role Summary
Security / Compliance Representatives advise teams on applicable security, privacy, and regulatory obligations and help ensure risks and required controls are addressed.

### Responsibilities
- Identify relevant security and compliance requirements early in planning
- Advise on threat modeling, privacy review, security testing, and evidence needs
- Assess findings and recommend mitigations or escalation based on organizational policy
- Support incident response and required reporting through established channels

### Goals
- Reduce security, privacy, and compliance risk
- Make required reviews and controls clear and timely
- Ensure unresolved risks are documented and reach the appropriate decision-makers

### Typical Communication
- Requirements and design reviews with the Product Manager and Developers
- Risk and mitigation updates with the Project Manager
- Readiness and incident coordination with SRE / Operations and the Release Manager

### Interactions with Existing Roles
- Works with Developers and SRE / Operations to incorporate secure implementation and operational controls
- Advises the Product Manager on security or compliance implications of product choices; risk acceptance follows organizational policy and the authorized decision-maker
- Coordinates required reviews, owners, and escalation paths with the Project Manager
- Shares release-blocking findings and required evidence with the Release Manager and QA / Test Lead

---

## Customer Support / Customer Success

### Role Summary
Customer Support / Customer Success represents customer-facing needs during delivery and helps customers and support teams prepare for and respond to product changes.

### Responsibilities
- Share recurring customer questions, pain points, and feedback with the delivery team
- Identify support, documentation, training, and service-readiness needs for planned changes
- Prepare customer-facing guidance and internal support materials for releases
- Surface customer impact during incidents and route issues through established escalation paths

### Goals
- Help customers adopt changes and resolve issues effectively
- Ensure support teams are prepared for launches and known limitations
- Close the feedback loop between customer experience and product decisions

### Typical Communication
- Feedback and discovery discussions with the Product Manager and UX / Product Designer
- Release-readiness coordination with the Project Manager and Release Manager
- Incident and operational updates with SRE / Operations and relevant stakeholders

### Interactions with Existing Roles
- Provides customer evidence to the Product Manager, who owns product prioritization and roadmap decisions
- Coordinates support readiness and release communications with the Release Manager and Project Manager
- Shares reported issues and impact with Developers and QA / Test Leads to support triage and verification
- Works with SRE / Operations during incidents to relay customer impact and approved service updates

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- A single person may perform more than one role in a small team; make ownership and decision authority explicit when roles are combined.
