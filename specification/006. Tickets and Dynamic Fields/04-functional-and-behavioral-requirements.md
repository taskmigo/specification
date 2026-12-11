# 4. Functional and Behavioral Requirements

This chapter specifies the **observable Ticket, Ticket Type and Template behavior**. HTTP method/path and exact field contracts are in [section 3](03-external-interface-requirements.md), typed persistence data is in [section 5](05-data-and-information-requirements.md), and objective acceptance cases are in [section 9](09-verification-validation-and-acceptance.md).

## 4.1 Ticket Type Lifecycle

### TKT-FR-001 — Stable Type identity

**Creation:** A Ticket Type SHALL be created with a unique immutable `key`, initial status `ACTIVE` and an initial ACTIVE immutable template snapshot in the same transaction. Invalid fields SHALL leave neither Type nor initial template committed.

**Permitted subsequent changes:** The Type's `name`, `status` (`ACTIVE` or `RETIRED`), `color`, and `icon` MAY change through the defined update operation. Its UUID, key and schema-definition identity SHALL remain stable.

### TKT-FR-002 — Creation eligibility

**Preconditions:** Creating a Ticket SHALL require both an `ACTIVE` Type and that Type's current `ACTIVE` template.

**Failure boundary:** A `RETIRED` Type, missing active template or stale expected template version SHALL prevent Ticket creation. An implementation SHALL NOT fall back to a superseded template.

### TKT-FR-003 — Atomic template creation

**Required behavior:** Creating a new template version SHALL accept the complete field set and the expected current version UUID. The system SHALL allocate the next positive version, validate every field and activate the new snapshot in the same transaction. Concurrent operations using the same expected version SHALL allow at most one successful activation; stale requests SHALL receive HTTP 409.

### TKT-FR-004 — Template field identity

**Required behavior:** Every entry SHALL reference an existing ACTIVE registered field. Duplicate field references SHALL be rejected. The key and data type SHALL come from the registered identity. An omitted or null label override SHALL use the registry label at activation time. An invalid request SHALL leave the current and historical snapshots unchanged.

### TKT-FR-005 — Snapshot lifecycle

**Activation:** The initial and each subsequent version SHALL become ACTIVE at creation. The prior ACTIVE version SHALL transition to SUPERSEDED atomically when a new version is activated. Exactly one template SHALL be ACTIVE for each Ticket Type, including a retired Type. Neither snapshot's field set is mutable.

**Retirement boundary:** Type retirement blocks new Ticket creation; template versions have no separate retirement or public draft operations.

### TKT-FR-006 — Historical template integrity

**Required behavior:** The system SHALL retain active and superseded template snapshots for Tickets pinned to them. Activating a newer version or retiring its Type SHALL NOT silently revalidate, migrate or rewrite existing Ticket field values.

## 4.2 Ticket Creation/Update

### TKT-FR-007 — Common fields and provenance

**Required behavior:** Ticket creation SHALL persist server-assigned UUID, Type ID, custom-field schema instance ID, title/status, creator UUID, timestamps and an initial optimistic-lock version.

**Immutability:** A PATCH SHALL not modify the creator, Type identity or historical schema association. `title` and `status` SHALL remain nonblank at creation.

### TKT-FR-008 — Version pinning

**Required behavior:** Each new Ticket SHALL store custom fields in an instance pinned to the Type's current `ACTIVE` template version. A supplied expected template UUID SHALL match the active version or creation SHALL fail atomically. Later Ticket read/update operations SHALL resolve the exact version of that stored instance rather than the Type's latest schema.

### TKT-FR-009 — Custom-field validation

**Required behavior:** Input custom fields SHALL conform to the pinned template's field keys, types, `required` flags and supported constraint definitions. Unknown field keys, incompatible data types and absent required values SHALL fail.

**Null semantics:** A PATCH value of `null` for an optional custom field SHALL remove that value. Clearing a required field SHALL be rejected; an omitted key SHALL retain its current value.

### TKT-FR-010 — Patch behavior

**Required behavior:** A Ticket PATCH SHALL change only supplied `title`, `status` and supplied `customFields` keys. Unspecified custom fields SHALL remain unchanged. A no-op PATCH with no changed common/custom values SHALL return the current Ticket projection without applying a mutation.

**Failure boundary:** A partial patch is not a complete replacement of the entire Ticket or its custom-field map.

### TKT-FR-011 — Type-safe field identity

**Required behavior:** The Ticket field registry SHALL assign one UUID per unique case-sensitive key. UUID, key and data type SHALL remain immutable from registration, even before attachment to a template. The same registered identity MAY appear in multiple Types and template versions. Concurrent duplicate registration SHALL yield one successful registration at most.

## 4.3 Query and Authorization

### TKT-FR-012 — Database-side authorization

**List:** The Ticket repository SHALL combine optional `ticketTypeId` scope, approved `filterBy` predicate, Object Authorization predicate and ordered sorting in the database **before pagination**. The authorized total count SHALL reflect only the resulting visible set.

**Read/update:** The resource owner SHALL find a target through its operation-specific authorized predicate; an unauthorized target SHALL not be returned or mutated.

### TKT-FR-013 — Runtime query field snapshots

**Required behavior:** Ticket list, read and update SHALL resolve custom-field paths from one server-owned snapshot of the complete registry, including archived fields. Type scope restricts Ticket rows, not field availability. A registered field SHALL be queryable regardless of which template versions reference it.

**Missing values:** A Ticket without a field in its pinned template, or without a stored optional value, SHALL yield a missing value for that field. A comparison against a non-null literal SHALL NOT match a missing value, including inequality. Sorting SHALL place missing values last in either direction. Explicit null comparisons SHALL follow the shared Query Filtering and Object Authorization contracts.

**Safety rule:** Client query and Object Authorization SHALL bind to the same request-owned registry snapshot. Unknown or unsupported fields SHALL fail validation rather than broaden access.

### TKT-FR-014 — Queryable custom types

| Custom field type            | Allowed query operators  | Sortable |
| ---------------------------- | ------------------------ | -------- |
| `STRING`                     | EQ, NE, CONTAINS         | Yes      |
| `NUMBER`, `DATE`, `DATETIME` | EQ, NE, GT, GTE, LT, LTE | Yes      |
| `BOOLEAN`, `UUID`, `ENUM`    | EQ, NE                   | No       |

These capabilities SHALL be derived from the registered data type and remain available after template removal or field archive. All registered fields SHALL be nullable in the query schema because not every Ticket carries a value.

### TKT-FR-015 — No unapproved fields

**Required behavior:** Only common fields registered in the operation Query Schema and registered custom fields SHALL be usable for filtering, sorting or Object Authorization. Unknown or unsupported fields SHALL cause validation/binding failure rather than unrestricted database execution.

**Related contracts:** [Query Filtering](../004.%20Query%20Filtering/README.md) defines syntax and errors; [Authorization](../002.%20Authorization/README.md) defines Request/Object policy decisions.

## 4.4 Shared field lifecycle

### TKT-FR-016 — Field lifecycle

A registered field SHALL begin ACTIVE. Its default label MAY change without modifying previously stored template metadata. An ACTIVE field MAY be archived; archive SHALL be terminal and SHALL NOT free its key for reuse. Archive SHALL NOT change existing active or superseded snapshots, their Tickets, stored values, or query/policy paths. Activation of a new version containing an archived field SHALL fail. An existing active template SHALL continue to validate new Tickets using its pinned field metadata until replaced.

### TKT-FR-017 — Atomic field lifecycle

Registration SHALL enforce key uniqueness in persistence. Concurrent archive and template activation SHALL preserve the identity and lifecycle invariants: a new activation SHALL NOT commit using a field archived before that operation completes. A conflicting operation SHALL fail atomically without modifying an existing template or Ticket.

## 4.5 Ticket Type Appearance

### TKT-FR-018 — Configurable Type appearance

An authorized Ticket Type manager SHALL be able to select and change the Type's color and icon independently of its name, key, status, and template. All Tickets referencing that Type SHALL display the current Type appearance without rewriting Ticket data or template versions. Renaming or retiring the Type SHALL preserve appearance unless a valid appearance change is explicitly requested.

Ticket List, Ticket Detail, Ticket Creation/type selection, and Ticket Type management SHALL present the Type name with its configured color and icon. Appearance SHALL remain independent of the workspace theme accent and SHALL retain readable text in light and dark modes at WCAG 2.2 AA contrast. Color alone SHALL NOT convey Type identity or workflow state. Where Type metadata is unavailable or not recognized by the client, the client SHALL display a neutral appearance with the available label and SHALL NOT infer a color or icon from the Type name or UUID.
