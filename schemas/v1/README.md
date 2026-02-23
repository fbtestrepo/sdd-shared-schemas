# SDD Shared Schemas: v1

This directory contains versioned JSON Schemas for core business entities and shared types.

## Structure

- `core/` — Core business entities (e.g., Account, Transaction)
- `common/` — Reusable types (e.g., UUID, Timestamp, Address)

## Referencing Schemas from Other Repositories

To reference these schemas in your own JSON Schema files, use a relative `$ref` path from your schema location, or a raw URL if consuming directly from a repository host (e.g., GitHub).

### Example: Reference from another schema

```
{
  "$ref": "../common/address.schema.json"
}
```

### Example: Reference via raw GitHub URL

```
{
  "$ref": "https://raw.githubusercontent.com/<org>/<repo>/main/schemas/v1/common/address.schema.json"
}
```

- All schemas are in JSON Schema Draft 2020-12 format.
- All `$ref` values are relative within this directory structure.
- Shared types (UUID, Timestamp, Address) are in `common/` and should be referenced for consistency.

## Adding or Updating Schemas

- Add new entity schemas to `core/`.
- Add new reusable types to `common/`.
- Update `$ref` paths to use relative references to `common/` where possible.
- Validate all schemas against Draft 2020-12 before submitting changes.
