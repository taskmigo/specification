# 6. Quality and Performance Requirements

Query safety requires authorization-first, database-side filtering and deterministic bounded behavior. No unapproved numeric latency target is invented.

## 6.1 Query Correctness

### TKT-QUAL-001 — Database-side filtering and sorting

**Normative requirement.** Ticket queries SHALL apply authorization, filter, and sorting in the database before offset pagination. The implementation SHALL NOT fetch all Tickets to apply client filters in memory.

### TKT-QUAL-002 — Unambiguous metadata

**Normative requirement.** Runtime field lookup SHALL use the shared registry's unique immutable field key, UUID and type rather than inspect template history for compatible keys. Registry snapshot creation SHALL NOT require loading Ticket rows or per-Ticket template history.

### TKT-QUAL-003 — Schema-consistent binding

**Normative requirement.** Object Authorization and client query predicates SHALL be bound only with their matching request-owned registry snapshot and operation schema identity, not a different request's field catalog.

### TKT-QUAL-006 — Bounded Type list loading

**Normative requirement.** Listing Ticket Types SHALL retrieve their current template metadata and fields using batched database access, not a separate schema lookup for each Type. Verify that increasing the number of Types within the same result does not increase the number of schema-loading SQL queries.

## 6.2 Data Preservation

### TKT-QUAL-004 — Immutable historical templates

**Normative requirement.** Activating a new template SHALL NOT mutate values stored under older versions. A Ticket SHALL continue reading/updating against the schema version to which it was created.

### TKT-QUAL-005 — Validation before persistence

**Normative requirement.** Data type validation SHALL reject unsupported coercion, unknown keys and invalid required/constraint values before committing Ticket mutations.

## 6.3 Performance Evidence

Typed EAV values and indexed common Ticket fields support database predicates, but this SRS makes no unverified throughput/latency guarantee.
