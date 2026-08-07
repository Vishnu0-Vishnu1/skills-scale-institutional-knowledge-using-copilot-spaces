# OctoAcme Project Management Docs

## Overview
OctoAcme follows a lightweight, iterative project management approach that emphasizes customer value, clear ownership, and continuous learning. Projects begin with a concise initiation step to validate the problem, stakeholders, and success metrics, then move into planning where work is decomposed into shippable backlog items with clear acceptance criteria and a Definition of Done. During execution, teams deliver in short increments, using a project board and PR-driven workflow to keep work visible and reviewable.

Team rhythms include daily standups, weekly delivery syncs, and sprint demos/reviews to validate progress and surface risks. Pull requests are expected to be small, include issue links and acceptance criteria, and pass automated tests and scans in CI before review. Releases follow a checklist-driven process (staging smoke tests, rollbacks/mitigations documented, post-deploy verification) and incidents use a defined rollback and triage playbook.

Roles are explicit: Project Managers coordinate delivery, schedules, risks, and communications; Product Managers define outcomes and prioritize the backlog; Developers implement, test, and document; QA owns acceptance testing and verification. Risk and dependency management is kept simple and visible via a Risk Register with owners and mitigation plans. Continuous improvement is enforced through timeboxed retrospectives that produce actionable items tracked in the backlog.

## Documents (quick links)
- octoacme-project-management-overview.md — High-level introduction to OctoAcme processes
- octoacme-project-initiation.md — Steps to validate and authorize new projects
- octoacme-project-planning.md — Creating actionable plans and backlogs
- octoacme-execution-and-tracking.md — Managing day-to-day delivery and progress
- octoacme-risks-and-communication.md — Identifying, managing, and communicating risks
- octoacme-release-and-deployment.md — Standardizing releases to production
- octoacme-retrospective-and-continuous-improvement.md — Capturing learnings and driving improvements
- octoacme-roles-and-personas.md — Role definitions and responsibilities

## Navigation & Usage
- Start with the Project Management Overview to understand the lifecycle and principles.
- Use the Project Initiation and Planning guides when starting a new initiative; keep the Project One-pager and Risk Register updated in this folder.
- During execution, follow the Execution & Tracking page and use the project board columns (Backlog → Ready → In Progress → In Review → QA → Done).
- For releases, follow the Release & Deployment checklist and document rollback plans. After each sprint or release, run a Retrospective and convert action items into issues.
- To make updates to these docs, use the issue template "Add Content to Project Management Process Docs" in .github/ISSUE_TEMPLATE/.

## How to contribute
- Propose edits via an issue using the provided process-doc update template.
- Keep changes focused and link PRs to the relevant issue. Add reviewers from the core team and confirm acceptance criteria before merging.
