# 9. Verification, Validation, and Acceptance Evidence

Accept only objectively verifiable Ticket/Type/Template behavior: correct wire shape, partial update semantics, historical stability and secure query results.

## 9.1 Acceptance Cases

### TKT-VER-001 — Type lifecycle

**Verification objective.** Verify creation with unique key, stable key on update, ACTIVE/RETIRED transitions, and rejection of new Ticket creation for retired Types or stale expected template version. Concurrent duplicate Type creation SHALL return one conflict and commit only one Type and its schema. Concurrent Ticket creation and template activation SHALL either pin the expected historical version or reject the stale creation without committing a Ticket.

### TKT-VER-002 — Template lifecycle

**Verification objective.** Verify atomic initial creation, full-field snapshot activation, one active version, supersession, rollback on invalid fields and exactly one successful concurrent activation using the same expected version.

### TKT-VER-003 — Custom-field types

**Verification objective.** Verify STRING/NUMBER/BOOLEAN/DATE/DATETIME/UUID/ENUM validation, required/optional behavior, constraint boundaries, duplicate and unknown keys, and null patch removal behavior.

### TKT-VER-004 — Historical schema preservation

**Verification objective.** Verify an existing Ticket remains readable and patchable with its pinned version after subsequent template activation and schema changes do not rewrite old Ticket data.

### TKT-VER-005 — Authorized list and item

**Verification objective.** Verify Request and Object Authorization on list/read/update, missing/unauthorized item response, and database-side filtering/sorting before offset pagination.

### TKT-VER-006 — Stable registry query namespace

**Verification objective.** Register a numeric field, attach it to multiple Types and versions, store differing values and omit the field from another Type. Verify the same typed query paths across global, scoped, read and update operations, including archived definitions. Verify missing-value filtering, ascending/descending sorting and authorized count/pagination before retrieval.

### TKT-VER-007 — Registry identity and lifecycle

**Verification objective.** Verify unique keys under concurrent registration, immutable type and key, reserved-key rejection, unknown field rejection, mutable default label without historical changes, and terminal archive. Verify archived fields cannot be included in new snapshots while existing active/superseded versions and stored values remain unchanged.

### TKT-VER-008 — No-op Ticket updates

**Verification objective.** Submit unchanged common fields, equivalent normalized custom values (including numeric scale differences), and null for an already absent optional field. Verify that the Ticket timestamps, optimistic version and stored EAV rows do not change. Invalid field values SHALL still fail validation; actual changes SHALL persist.

### TKT-VER-009 — Type listing and OpenAPI parity

**Verification objective.** Verify the Type list includes each current template with its fields and does not load each Type's schema individually. Compare generated OpenAPI success response schemas and expected error statuses against all applicable operations, including 409 conflicts for stale versions and duplicate field/Type keys.

### TKT-VER-010 — Type appearance

Verify the following against [TKT-API-012](03-external-interface-requirements.md#tkt-api-012--type-appearance) and [TKT-FR-018](04-functional-and-behavioral-requirements.md#tkt-fr-018--configurable-type-appearance):

- Create a Type with explicit appearance; confirm the same values in create, list and read responses and after a new persistence transaction.
- Create a Type without appearance; confirm neutral color and default icon. Patch one appearance property, then reset it explicitly; confirm the other property remains unchanged.
- Submit an invalid color or icon with a valid name change; confirm HTTP 422 with `VALIDATION_ERROR` and no partial update. Confirm canonical normalization of fractional trailing zeros and rejection of out-of-range components, HEX wire values, alpha, and CSS injection. Attempt an unauthorized update; confirm the existing authorization failure and unchanged data.
- Rename or retire a Type and activate a new template; confirm appearance is preserved and existing Ticket template identity and data are unchanged.
- Verify the same configured name, color and icon across the Ticket List, Ticket Detail, creation/type selection and management views. Verify light and dark contrast, keyboard access to selectors, a neutral fallback for unavailable metadata and responsive layout.

## 9.2 Test Evidence

- [Ticket API integration tests](https://github.com/taskmigo/taskmigo/blob/9c1cd242fe4c5210fdd8dd88311e328a3784d0e1/server/apps/web/src/test/java/io/taskmigo/web/api/v0/ticket/TicketApiIntegrationTest.java).
- [Ticket query persistence integration tests](https://github.com/taskmigo/taskmigo/blob/9c1cd242fe4c5210fdd8dd88311e328a3784d0e1/server/modules/ticket/src/test/java/io/taskmigo/ticket/persistence/TicketQueryPersistenceIntegrationTest.java).
- [EAV module implementation](https://github.com/taskmigo/taskmigo/blob/9c1cd242fe4c5210fdd8dd88311e328a3784d0e1/server/modules/internal/eav).
- [Ticket Type application service](https://github.com/taskmigo/taskmigo/blob/9c1cd242fe4c5210fdd8dd88311e328a3784d0e1/server/modules/ticket/src/main/java/io/taskmigo/ticket/type/application/TicketTypeServiceImpl.java).

These are code evidence links, not an assertion that all CI checks passed for the documentation update.

## 9.3 Public Contract Acceptance Matrix

| Scenario                   | Setup and action                                                                   | Expected outcome                                                                          |
| -------------------------- | ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Ticket creation            | Create with valid Type, active template, required `title`/`status`                 | HTTP 201, `data.id` and Location; Ticket pins Type and template                           |
| Partial Ticket update      | Patch only one optional `customFields` key; patch another optional key with null   | Other keys remain unchanged; null clears only the supplied optional field                 |
| Query metadata distinction | Try Ticket `filterBy=object.id == "<UUID>"` then `sortBy=id`                       | EQ filter is valid; `sortBy=id` returns `INVALID_SORT`                                    |
| Scope and security         | List with `ticketTypeId`, a filter and a restricted Object Authorization predicate | Page data and `totalItems` reflect the intersection of all three scopes before pagination |
| Type list transport        | Call `GET /ticket-types`                                                           | Nonpaginated Type array with BasicMeta, not an offset page                                |
| Template replace           | POST a replacement snapshot with expected version and fields omitting an old field | HTTP 201, new ACTIVE snapshot; old snapshot SUPERSEDED; prior Ticket data unchanged       |
| Lifecycle errors           | POST a replacement using a stale expected version                                  | HTTP 409; active and historical snapshots are unchanged                                   |
| Historical fields          | Read a Ticket after its Type activates a new template                              | Response includes the authorized Ticket and its original schema and values                |

The registry acceptance cases SHALL also cover HTTP 201 with Location and projection, HTTP 200 list/read/update, HTTP 404 for an unknown UUID, HTTP 400 for invalid domain input and HTTP 409 for duplicate keys and archived-field conflicts. Each case SHALL assert its documented field types and error envelope in addition to the business outcome. The operation set in [section 3](03-external-interface-requirements.md#34-explicit-http-operation-inventory) defines which HTTP routes require contract coverage; it SHALL NOT be expanded by inventing Ticket delete or Type delete routes.
