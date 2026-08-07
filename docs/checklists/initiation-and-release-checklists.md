# OctoAcme Checklists: Initiation, PR/CI, and Release

This file provides checklist templates teams can copy into project READMEs or use in PR descriptions.

## Project Initiation Checklist
- [ ] Project One-pager completed (Problem, Objective/Goal, Success Metrics)
- [ ] Stakeholder list and communication plan documented
- [ ] High-level timeline and milestones recorded
- [ ] Resource needs and tentative team assignments defined
- [ ] Risk Register created with initial risks, owners, and mitigations
- [ ] Decision recorded: Approve to move into planning (yes/no)

## PR / CI Checklist (To include in PR templates or descriptions)
- [ ] PR links to the corresponding issue and acceptance criteria
- [ ] Changes are small and focused (aim for <= 400 lines)
- [ ] Automated unit and integration tests added/updated where applicable
- [ ] Linting and static analysis pass locally
- [ ] CI pipelines run and pass (unit tests, integration tests, security scans)
- [ ] Feature flags/instrumentation added for measurable releases (if applicable)
- [ ] QA checklist included for manual test steps (if needed)
- [ ] Reviewer(s) assigned and at least one approval before merge

## Release & Deployment Checklist
Pre-release
- [ ] All acceptance criteria completed and verified
- [ ] Passing CI and security scans
- [ ] Release notes drafted and reviewed
- [ ] Rollback / mitigation plan documented and shared
- [ ] Staging deployment completed and smoke tests passed
- [ ] Monitoring/dashboards and alerting validated

Deployment
- [ ] Deployment window scheduled (if required)
- [ ] Backup/snapshot procedures executed (if applicable)
- [ ] Deploy to production via the automated pipeline
- [ ] Post-deploy smoke tests executed and passed

Post-release
- [ ] Confirm metrics and health dashboards for the release
- [ ] Announce release to stakeholders and support
- [ ] Capture any follow-up work as issues and assign owners
