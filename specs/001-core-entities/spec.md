# Feature Specification: Core Business Entities

**Feature Branch**: `001-core-entities`  
**Created**: 2026-02-23  
**Status**: Draft  
**Input**: User description: "Define the core business entities for our platform. We need: 1. 'Account' with fields for billing, status (enum), and metadata. 2. 'Transaction' which must include a reference to an Account ID, currency, and amount. 3. 'Address' as a reusable component. Ensure all fields are strictly typed and required where applicable."

## Clarifications
### Session 2026-02-23
- Q: What are the allowed values for Account status enum? → A: Active, Suspended, Closed
- Q: What are the required fields for Address? → A: street, city, postal code, country
- Q: What is the structure of Account metadata? → A: Free-form JSON object, no required fields
- Q: What currency values are allowed for Transaction? → A: Any valid ISO 4217 code
- Q: How long is user data retained? → A: Indefinitely (no automatic deletion)

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Create and Manage Accounts (Priority: P1)

A user or system can create an Account with billing details, a status (enum), and metadata. Accounts must be strictly typed and all required fields must be present.

**Why this priority**: Accounts are the foundation for all business operations and billing.

**Independent Test**: Can be fully tested by creating an Account and verifying all required fields and enum status are enforced.

**Acceptance Scenarios**:

1. **Given** no Account exists, **When** a new Account is created with valid billing, status, and metadata, **Then** the Account is stored and all fields are validated.
2. **Given** an Account exists, **When** its status is updated, **Then** the new status is validated against allowed enum values.

---

### User Story 2 - Record Transactions (Priority: P2)

A Transaction can be recorded, referencing an Account ID, currency, and amount. All fields must be strictly typed and required.

**Why this priority**: Transactions are essential for tracking financial activity and must be linked to Accounts.

**Independent Test**: Can be fully tested by creating a Transaction and verifying Account reference, currency, and amount are present and valid.

**Acceptance Scenarios**:

1. **Given** an Account exists, **When** a Transaction is created referencing the Account ID, **Then** the Transaction is stored and validated.
2. **Given** a Transaction exists, **When** its amount or currency is updated, **Then** the update is validated for type and required fields.

---

### User Story 3 - Reuse Address Component (Priority: P3)

Addresses can be defined and reused across Accounts and Transactions as a shared component. All fields must be strictly typed and required where applicable.

**Why this priority**: Reusable Address ensures consistency and reduces duplication across entities.

**Independent Test**: Can be fully tested by referencing Address in Account and Transaction schemas and validating required fields.

**Acceptance Scenarios**:

1. **Given** an Address schema exists, **When** it is referenced in Account or Transaction, **Then** the reference is valid and all required fields are enforced.

---

## Functional Requirements

1. The Account entity MUST include fields for billing, status (enum: Active, Suspended, Closed), and metadata (free-form JSON object, no required fields). All fields must be strictly typed and required where applicable.
2. The Transaction entity MUST include a reference to an Account ID, currency (any valid ISO 4217 code), and amount. All fields must be strictly typed and required.
3. The Address entity MUST be defined as a reusable component and referenced via relative $refs in Account and Transaction schemas. Required fields: street, city, postal code, country.
4. All schemas MUST be in JSON Schema Draft 2020-12 format.
5. All $refs MUST be relative and reference shared types in the `common/` directory.
6. No API endpoints or service code should be generated.
7. System MUST retain user data indefinitely (no automatic deletion).

## Success Criteria

- Accounts can be created and validated with all required fields and enum status.
- Transactions can be recorded, referencing valid Account IDs, currency, and amount.
- Address component is reusable and referenced in Account and Transaction schemas.
- All schemas pass validation against JSON Schema Draft 2020-12.
- All $refs are relative and reference shared types in `common/`.
- No API/service code is present in the repository.

## Key Entities

- Account
- Transaction
- Address (reusable component)

## Assumptions

- Status enum for Account is: Active, Suspended, Closed.
- Address required fields: street, city, postal code, country.
- Metadata in Account is a free-form JSON object, no required fields.
- Currency field in Transaction allows any valid ISO 4217 code.
- User data is retained indefinitely (no automatic deletion).

## Edge Cases

- Attempting to create an Account or Transaction with missing required fields must fail validation.
- Referencing Address with an invalid $ref path must fail validation.

## Dependencies

- JSON Schema Draft 2020-12
- Shared types in `common/` directory
