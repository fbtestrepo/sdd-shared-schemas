# Tasks: Core Business Entities

**Input**: Design documents from `/specs/001-core-entities/`
**Prerequisites**: plan.md (required), spec.md (required for user stories)

---

## Phase 1: Setup (Shared Infrastructure)

- [X] T001 Create /schemas/v1/core and /schemas/v1/common directories
- [X] T002 [P] Create /schemas/v1/common/uuid.schema.json (Draft 2020-12)
- [X] T003 [P] Create /schemas/v1/common/timestamp.schema.json (Draft 2020-12)
- [X] T004 [P] Create /schemas/v1/common/address.schema.json (Draft 2020-12)
- [X] T005 [P] Create /schemas/v1/README.md with $ref usage instructions

---

## Phase 2: Foundational (Blocking Prerequisites)

- [X] T006 [P] Validate all common schemas for Draft 2020-12 compliance using ajv or jsonschema CLI
- [X] T007 [P] Document $ref conventions in README

---

## Phase 3: User Story 1 (P1) - Create and Manage Accounts

**Goal**: Account schema with billing, status (enum), and metadata, all strictly typed and required
**Independent Test Criteria**: Can create and validate Account with all required fields and enum status

- [X] T008 [US1] Create /schemas/v1/core/account.schema.json referencing common types
- [X] T009 [US1] Validate Account schema for required fields and enum using ajv or jsonschema CLI
- [X] T010 [US1] Add example Account JSON and validate against schema
- [X] T010b [US1] Review all $refs in Account schema for constitution compliance

---

## Phase 4: User Story 2 (P2) - Record Transactions

**Goal**: Transaction schema referencing Account ID, currency, and amount, all strictly typed and required
**Independent Test Criteria**: Can create and validate Transaction with required fields and valid Account reference

- [X] T011 [US2] Create /schemas/v1/core/transaction.schema.json referencing common types
- [X] T012 [US2] Validate Transaction schema for required fields and currency using ajv or jsonschema CLI
- [X] T013 [US2] Add example Transaction JSON and validate against schema
- [X] T013b [US2] Review all $refs in Transaction schema for constitution compliance

---

## Phase 5: User Story 3 (P3) - Reuse Address Component

**Goal**: Address schema is reusable and referenced in Account and Transaction
**Independent Test Criteria**: Address is referenced via $ref and required fields are enforced

- [X] T014 [US3] Ensure /schemas/v1/common/address.schema.json is referenced in Account and Transaction schemas
- [X] T015 [US3] Validate $ref usage for Address in both schemas

---

## Final Phase: Polish & Cross-Cutting Concerns

- [X] T016 [P] Review all schemas for $ref consistency and Draft 2020-12 compliance
- [X] T017 [P] Update README with any new $ref examples or schema usage notes
- [X] T018 [P] Final schema validation and documentation polish

---

## Dependencies

- Phase 1 must be completed before any other phase
- Phase 2 can be done in parallel with Phase 1 (except for validation tasks)
- User Story phases (3, 4, 5) are independent and can be implemented/tested in parallel after foundational phases
- Polish phase can be done after all user stories are complete

## Parallel Execution Examples

- T002, T003, T004, T005 can be done in parallel
- T008, T011, T014 can be done in parallel (different files)
- T009, T012, T015 can be done in parallel (validation tasks)

## Implementation Strategy

- MVP: Complete User Story 1 (Account schema and validation)
- Incremental: Add Transaction and Address reuse in subsequent phases
- Deliver each user story as an independently testable increment
