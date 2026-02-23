# Implementation Plan: Core Business Entities

**Branch**: `001-core-entities` | **Date**: 2026-02-23 | **Spec**: [spec.md](spec.md)
**Input**: Feature specification from `/specs/001-core-entities/spec.md`

**Note**: This plan is for the SDD Shared Schemas repository, which is schema-only.

## Summary

Defines core business entities (Account, Transaction) and shared types (UUID, Timestamp, Address) as JSON Schema Draft 2020-12 files. All $refs are relative and point to common/.

## Technical Context

**Language/Version**: JSON Schema Draft 2020-12
**Primary Dependencies**: N/A (schema-only)
**Storage**: Filesystem (schemas/ directory)
**Testing**: JSON Schema validators (e.g., ajv, jsonschema CLI)
**Target Platform**: Any consumer supporting Draft 2020-12
**Project Type**: Schema repository
**Performance Goals**: N/A (static schemas)
**Constraints**: All $refs must be relative and point to common/
**Scale/Scope**: Unlimited consumers, extensible types

## Constitution Check

*GATE: All schemas must be Draft 2020-12, $refs must be relative to common/, no code allowed.*

## Project Structure

### Documentation (this feature)

```text
specs/001-core-entities/
├── plan.md
├── spec.md
├── tasks.md
```

### Source Code (repository root)

```text
schemas/v1/
├── core/
│   ├── account.schema.json
│   └── transaction.schema.json
├── common/
│   ├── uuid.schema.json
│   ├── timestamp.schema.json
│   └── address.schema.json
└── README.md
```
