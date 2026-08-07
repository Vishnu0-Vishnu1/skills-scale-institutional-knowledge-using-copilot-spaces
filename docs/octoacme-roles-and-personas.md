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

## QA / Testing

### Role Summary
QA validates quality and acceptance criteria and helps shape test strategies.

### Responsibilities
- Define test plans and test cases for features
- Execute manual and automated test suites
- Confirm acceptance criteria are met before release
- Capture regressions and coordinate with Developers for fixes

### Typical Communication
- Test status in weekly syncs
- QA signoffs on PRs and releases

---

## Additional Personas (New additions)

These roles are recommended to increase clarity and accountability across delivery, technical ownership, UX, analytics, and platform operations.

### Delivery Lead
- Responsibilities:
  - Coordinate sprint-level delivery across one or more teams
  - Manage day-to-day dependencies and unblock work
  - Ensure backlog items meet readiness criteria before sprint start
  - Escalate persistent impediments to the Project Manager
- Interactions:
  - Works closely with PM (scheduling, risk), PdM (clarifies priorities), Developers (implementation coordination), and QA (aligns testing cadence)

### Technical Architect
- Responsibilities:
  - Define and review system architecture and cross-cutting technical approaches
  - Set and enforce technical standards and patterns
  - Identify and mitigate large technical risks, migrations, and refactors
- Interactions:
  - Advises Developers and Engineering Managers on design decisions
  - Coordinates with Platform/DevOps on operational constraints
  - Informs PM/PdM about technical trade-offs and timeline impacts

### UX Researcher
- Responsibilities:
  - Run discovery, usability testing, and user interviews
  - Synthesize user insights into actionable recommendations
  - Validate design hypotheses against defined success metrics
- Interactions:
  - Partners with PdM to refine success criteria and acceptance criteria
  - Works with Designers, Developers, and QA to ensure the implemented UX matches intent

### Product Analyst
- Responsibilities:
  - Instrument features, create dashboards, and track success metrics
  - Analyze release impact and recommend iterative improvements
  - Support A/B testing and interpretation of results
- Interactions:
  - Provides data-driven input to PdM and PM
  - Collaborates with Developers on telemetry and feature flags

### Engineering Manager
- Responsibilities:
  - People leadership, capacity planning, and fostering engineering quality
  - Coach and grow team members; assist in career development
  - Help resolve delivery issues and support cross-team coordination
- Interactions:
  - Works with PM on resourcing and capacity considerations
  - Supports Developers and interfaces with stakeholders about team commitments

### Platform / DevOps Engineer
- Responsibilities:
  - Maintain CI/CD pipelines, production stability, and runbooks
  - Support release automation, monitoring, and incident response
  - Ensure deployments follow operational best practices
- Interactions:
  - Works with Developers and Technical Architect for deployment readiness
  - Assists PM and PMs with rollback and mitigation planning during releases

---

## How to use these personas
- Assign a primary owner for each risk or action item in the Risk Register.
- Use these personas to clarify handoffs (e.g., “Delivery Lead to coordinate dependency X; Platform to validate deployment readiness”).
- Add new personas as project needs evolve and document them in this file.
