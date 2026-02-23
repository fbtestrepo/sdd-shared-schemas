# [PROJECT_NAME] Constitution
# SDD Shared Schemas Constitution

## Core Principles

### I. Schema-First
All content in this repository MUST be JSON Schema files. No code, scripts, or service logic is permitted.
Rationale: Ensures the repository remains a pure schema resource, maximizing interoperability.

### II. Draft 2020-12 Compliance
All schemas MUST conform to JSON Schema Draft 2020-12. No earlier or later drafts are allowed.
Rationale: Guarantees compatibility and uniform validation across all consumers.

### III. No API/Service Code
No API endpoints, service code, or executable logic may be generated or stored in this repository.
Rationale: Prevents scope creep and enforces schema-only discipline.

### IV. Relative $refs to Shared Types
All $refs MUST be relative and reference shared types in the `common/` directory.
Rationale: Promotes reuse, clarity, and maintainability of schema definitions.

### V. Testability
All schemas MUST be independently testable and validated. Automated schema validation is required for every change.
Rationale: Ensures reliability and correctness of shared schemas.

## Repository Constraints
* Only JSON Schema files are permitted; no code, scripts, or executables.
* All schemas must be placed in appropriate directories; shared types go in `common/`.
* All $refs must be relative and point to `common/` types when sharing definitions.
* All schemas must be validated against Draft 2020-12 before merging.
* No API endpoints, service code, or runtime logic allowed.

## Development Workflow & Review Process
* All schema additions and changes require review for Draft 2020-12 compliance and testability.
* Automated validation MUST run for every pull request.
* Reviewers verify that all $refs are relative and shared types are in `common/`.
* Amendments to the constitution require explicit documentation, approval, and a migration plan if breaking changes are introduced.

## Governance
* This constitution supersedes all other repository practices.
* Amendments require documentation, approval, and a migration plan for breaking changes.
* All PRs and reviews MUST verify compliance with every principle and constraint.
* Versioning follows semantic rules: MAJOR for breaking changes, MINOR for new principles/sections, PATCH for clarifications.
* Compliance reviews are mandatory for every change.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): Original adoption date unknown. | **Last Amended**: 2026-02-23

<!--
Sync Impact Report
Version change: N/A → 1.0.0
Principles added: Schema-First, Draft 2020-12 Compliance, No API/Service Code, Relative $refs to Shared Types, Testability
Sections added: Repository Constraints, Development Workflow & Review Process
Sections removed: None
Templates requiring updates: ✅ plan-template.md, ✅ spec-template.md, ✅ tasks-template.md
Follow-up TODOs: Ratification date needs to be set.
-->
