# 5. Data and Information Requirements

This data contract distinguishes immutable Ticket identity and Type ownership, common fields, shared field identity, versioned EAV metadata and typed custom values.

## 5.1 Ticket Common Fields

### TKT-DATA-001 — Ticket row

**Normative requirement.** A Ticket SHALL persist `id`, `ticket_type_id`, `schema_instance_id`, `title`, `status`, `created_by`, `created_at`, `updated_at`, and `version`. `title`/`status` SHALL be nonblank. `created_by` SHALL reference a persisted User identity.

### TKT-DATA-002 — Ticket Type row

**Normative requirement.** Ticket Type SHALL persist stable `id`, unique `type_key`, `name`, ACTIVE/RETIRED `status`, owning `schema_definition_id`, and timestamps. The Type SHALL also persist nonnull `color` and `icon` using the values defined by [TKT-API-012](03-external-interface-requirements.md#tkt-api-012--type-appearance). Existing Types without appearance SHALL receive the create defaults. Appearance belongs to the Type, not a Ticket or template version.

## 5.2 Versioned EAV Schema

### TKT-DATA-003 — Schema lifecycle

**Normative requirement.** Each Ticket Type SHALL own monotonically increasing positive template versions, one ACTIVE snapshot and zero or more SUPERSEDED snapshots, each with immutable schema-version identity. Internal EAV lifecycle states are not a public Ticket API contract.

### TKT-DATA-004 — Typed values

**Normative requirement.** Custom values SHALL be stored in typed EAV value fields rather than unvalidated arbitrary JSON, constrained by the registered field UUID and type plus the pinned template's key, required flag and constraints.

### TKT-DATA-005 — Field types and constraints

**Normative requirement.** - **STRING:** `minLength`, `maxLength`.

- **NUMBER:** `minimum`, `maximum`.
- **BOOLEAN:** No additional constraints.
- **DATE/DATETIME:** `minimum`, `maximum`.
- **UUID:** No additional constraints.
- **ENUM:** `options` defining allowed values.

Input SHALL be checked against the field's type and supported constraints before persistence.

## 5.3 Schema Identity and Query Data

### TKT-DATA-006 — Historical identity

**Normative requirement.** An EAV instance SHALL retain its `schema_definition_id` and `schema_version_id`. Query schema identity SHALL include the registry snapshot and its typed field identities to prevent binding predicates against an incompatible registry snapshot.

### TKT-DATA-007 — Registered field identity

The Ticket registry SHALL persist each field's UUID, unique immutable key, immutable data type, default label and ACTIVE/ARCHIVED status. Template versions SHALL retain their registered field UUID and immutable key/type, as well as version-specific label, required flag and constraints. Registry lifecycle changes SHALL NOT rewrite historical metadata or typed EAV values. The initial v0 schema MAY change incompatibly; an automatic conversion or destructive migration of legacy template-local identities is not part of this contract.
