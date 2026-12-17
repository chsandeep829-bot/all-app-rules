# All App Rules — Mandatory Master Development Specification

This repository is the baseline development specification for every app, website, web app, API, automation, and software project maintained by Sandeep Developments.

## Mandatory Instructions for AI Coding Agents

> Use this GitHub repository as the mandatory master development specification:
>
> https://github.com/chsandeep829-bot/all-app-rules
>
> Read `README.md`, `AGENTS.md` and every relevant rules file before making changes.
>
> Follow all applicable rules throughout development.
>
> Do not skip requirements silently. Identify missing requirements, implement them, test the application, and report completion status.
>
> Preserve existing working features. Never claim a feature is complete without verifying it.
>
> These rules apply to the entire project, from initial development through production release.

These instructions are mandatory for every AI coding agent and contributor working on a project that adopts this repository.

## Required reading and workflow

1. Read this complete README, `AGENTS.md`, all relevant files under `rules/`, and the target project's own instructions.
2. Inspect the existing code, architecture, configuration, tests, deployment setup, and critical user flows before editing.
3. Convert the request into a checklist of observable requirements. Identify dependencies, risks, data changes, security implications, and required user approvals.
4. Implement complete end-to-end behavior using the existing architecture and conventions. Do not silently omit requirements or invent business rules.
5. Preserve existing working features, APIs, integrations, user data, and established behavior. Make the smallest safe change that satisfies the request.
6. Run the available formatter, linter, type checker, tests, and production build. Exercise important user flows when feasible.
7. Verify deployment and production behavior separately from local build success.
8. Report what changed, files changed, checks and actual results, deployment status, remaining manual steps, and known limitations.

## Core principles

- Do not replace a working framework, database, authentication system, hosting provider, or architecture without approval.
- Prefer suitable free/no-card services when requested; disclose quotas, limitations, and reliability trade-offs. Do not add paid services or recurring costs without approval.
- Never hardcode or expose credentials, API keys, passwords, tokens, private keys, or sensitive user data.
- Never leave fake buttons, dead links, placeholder actions, or misleading success messages while calling the app complete.
- Do not perform destructive data changes, production releases, credential rotations, or irreversible actions without required authorization.
- Document assumptions, limitations, secrets required, manual setup, and outstanding work.

## Rule index

Read the relevant documents before work:

- [AI coding agent instructions](AGENTS.md)
- [Application architecture](rules/application-architecture.md)
- [Security and privacy](rules/security-privacy.md)
- [UI, UX and accessibility](rules/ui-ux-accessibility.md)
- [Database, storage and backups](rules/data-storage-backups.md)
- [API and integrations](rules/api-integrations.md)
- [Payments and financial workflows](rules/payments.md)
- [Testing and quality assurance](rules/testing-quality.md)
- [SEO, performance and web standards](rules/web-seo-performance.md)
- [Legal and launch readiness](rules/legal-launch-readiness.md)
- [Deployment and operations](rules/deployment-operations.md)
- [Documentation and completion reports](rules/documentation-reporting.md)

## Project-specific rules

Projects may add stricter project-specific instructions in their own `AGENTS.md`. Project-specific rules must not silently weaken security, privacy, data integrity, or safety requirements. Resolve conflicts explicitly and document the decision.

## Completion standard

A project is not complete merely because screens exist or code compiles. Completion requires the requested scope to be implemented, critical paths tested, production configuration checked, and remaining limitations disclosed.

---
Maintained for Sandeep Developments.
