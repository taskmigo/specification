# 3. External Interface Requirements

This is the **operation-owned HTTP contract**: routes, input schemas, output projections, errors, query capabilities and side effects. Dynamic custom fields are determined by approved template metadata, never client-invented schema.

## 3.1 Ticket API

### TKT-API-001 — Create Ticket

**Normative requirement.** `POST /api/v0/tickets` SHALL accept `ticketTypeId`, required nonblank `title`, required nonblank `status`, optional `customFields` object, and optional `expectedTemplateVersionId: UUID`. When the expected version is supplied and no longer current, the request SHALL fail with HTTP 409 rather than reinterpret form data under a new schema. A successful creation SHALL return HTTP 201 with created `id`.

### TKT-API-002 — List Ticket

**Normative requirement.** `GET /api/v0/tickets` SHALL accept optional `ticketTypeId`, `filterBy`, repeated `sortBy`, `page`, and `pageSize`, and return an authorized offset page.

### TKT-API-003 — Read and update Ticket

**Normative requirement.** `GET /api/v0/tickets/{ticketId}` SHALL return a detail object containing `ticket` (the Ticket projection) and `template` (the pinned historical template projection). Schema disclosure follows the authorized Ticket read; the caller does not need separate template-management access. `PATCH /api/v0/tickets/{ticketId}` SHALL accept optional `title`, `status`, and `customFields`; both operations SHALL be constrained by an Object Authorization predicate for that Ticket's operation.

### TKT-API-004 — Ticket response projection

**Normative requirement.** Ticket responses SHALL expose `id`, `ticketTypeId`, `templateVersionId`, `title`, `status`, `createdBy`, `createdAt`, `updatedAt`, and `customFields`.

## 3.2 Ticket Type API

### TKT-API-005 — Type CRUD subset

**Normative requirement.** `POST /api/v0/ticket-types` SHALL atomically create a Type and its first active template from nonblank `key`, `name` and a required `fields` array (which MAY be empty). HTTP 201 SHALL return the Type projection with its current template. `GET /api/v0/ticket-types` SHALL list Types. `GET /api/v0/ticket-types/{ticketTypeId}` SHALL read one. `PATCH /api/v0/ticket-types/{ticketTypeId}` SHALL permit updates to `name`, `status`, `color`, and `icon` only. The appearance contract is defined by [TKT-API-012](#tkt-api-012--type-appearance).

### TKT-API-006 — Template snapshot routes

**Normative requirement.** For one Type, `POST /api/v0/ticket-types/{ticketTypeId}/templates` SHALL create and activate a new immutable version from a required `expectedTemplateVersionId` and complete `fields` array. HTTP 201 SHALL return that snapshot and Location. `GET` on the collection SHALL list history in ascending version order; `GET /api/v0/ticket-types/{ticketTypeId}/templates/{templateVersionId}` SHALL read one snapshot. Stale expected version SHALL return HTTP 409. No public draft, template PATCH, publish or retire operation exists.

### TKT-API-007 — Template fields

**Normative requirement.** A template field request SHALL require a registered `fieldId` and MAY supply a label override, `required` boolean and `constraints`. The registry SHALL supply the key and data type. Responses SHALL include resolved `fieldId`, `key`, `label`, `dataType`, `required` and `constraints`.

### TKT-API-008 — Type and template responses

**Normative requirement.** Ticket Type SHALL expose `id`, `key`, `name`, `status`, `createdAt`, `updatedAt`, `currentTemplate`, `color`, and `icon`. Template SHALL expose `id`, numeric `version`, `status` (ACTIVE or SUPERSEDED), `fields`, `activatedAt`, and nullable `supersededAt`.

## 3.3 Shared API Contract

All v0 operations SHALL use the [API response envelope](../007.%20Audit%20and%20API%20Contracts/README.md). Filter and sort syntax SHALL follow [Query Filtering](../004.%20Query%20Filtering/README.md).

## 3.4 Explicit HTTP Operation Inventory

All operations below use the [API v0 envelope](../007.%20Audit%20and%20API%20Contracts/03-external-interface-requirements.md#32-api-response-envelope). Their operation boundaries are evidenced by the [Ticket controller](https://github.com/taskmigo/taskmigo/blob/9c1cd242fe4c5210fdd8dd88311e328a3784d0e1/server/apps/web/src/main/java/io/taskmigo/web/api/v0/ticket/TicketController.java) and [Ticket Type controller](https://github.com/taskmigo/taskmigo/blob/9c1cd242fe4c5210fdd8dd88311e328a3784d0e1/server/apps/web/src/main/java/io/taskmigo/web/api/v0/ticket/TicketTypeController.java).

| Requirement | Method and path                                                         | Request input                                                     | Success data                                         |
| ----------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------- | ---------------------------------------------------- |
| TKT-API-001 | `POST /api/v0/tickets`                                                  | Create Ticket JSON                                                | HTTP 201, `{id: UUID}`, Location header              |
| TKT-API-002 | `GET /api/v0/tickets`                                                   | `page`, `pageSize`, `ticketTypeId`, `filterBy`, repeated `sortBy` | HTTP 200, Ticket array plus offset metadata          |
| TKT-API-003 | `GET /api/v0/tickets/{ticketId}`                                        | UUID path                                                         | HTTP 200, Ticket detail (ticket and pinned template) |
| TKT-API-003 | `PATCH /api/v0/tickets/{ticketId}`                                      | UUID path, partial Ticket JSON                                    | HTTP 200, updated Ticket projection                  |
| TKT-API-005 | `POST /api/v0/ticket-types`                                             | Create Type JSON                                                  | HTTP 201, Type projection and Location header        |
| TKT-API-005 | `GET /api/v0/ticket-types`                                              | None                                                              | HTTP 200, nonpaginated Type array                    |
| TKT-API-005 | `GET /api/v0/ticket-types/{ticketTypeId}`                               | UUID path                                                         | HTTP 200, Type projection                            |
| TKT-API-005 | `PATCH /api/v0/ticket-types/{ticketTypeId}`                             | UUID path, partial Type JSON                                      | HTTP 200, updated Type projection                    |
| TKT-API-006 | `POST /api/v0/ticket-types/{ticketTypeId}/templates`                    | UUID Type path, expectedTemplateVersionId and fields              | HTTP 201, Template projection and Location header    |
| TKT-API-006 | `GET /api/v0/ticket-types/{ticketTypeId}/templates`                     | UUID Type path                                                    | HTTP 200, nonpaginated Template array                |
| TKT-API-006 | `GET /api/v0/ticket-types/{ticketTypeId}/templates/{templateVersionId}` | Two UUID path identifiers                                         | HTTP 200, Template projection                        |

No Ticket DELETE, Type DELETE, template version DELETE or field DELETE SHALL be inferred. Registry operations are specified in [section 3.5](#35-shared-ticket-field-api). Request Authorization applies to all public routes. Ticket list/read/update additionally use their operation-specific Object Authorization and [shared registry query context](04-functional-and-behavioral-requirements.md#43-query-and-authorization).

### 3.4.1 Ticket request and response fields

| Field                       | Create request                        | PATCH request                               | Ticket response              |
| --------------------------- | ------------------------------------- | ------------------------------------------- | ---------------------------- |
| `id`                        | Server-assigned                       | Not mutable                                 | UUID                         |
| `ticketTypeId`              | Required UUID                         | Not mutable                                 | UUID                         |
| `templateVersionId`         | Server-pinned                         | Not mutable                                 | UUID                         |
| `expectedTemplateVersionId` | Optional UUID to reject stale forms   | Not applicable                              | Not exposed                  |
| `title`                     | Required nonblank string              | Optional string                             | String                       |
| `status`                    | Required nonblank string              | Optional string                             | String                       |
| `customFields`              | Optional object of key to typed value | Optional object, only supplied keys changed | Object of key to typed value |
| `createdBy`                 | Derived from authenticated User token | Not mutable                                 | UUID                         |
| `createdAt`, `updatedAt`    | Server-assigned                       | Server-managed                              | ISO-8601 instants            |

On create, null custom-field entries SHALL be ignored before validation; unknown field keys and missing required fields SHALL fail under the pinned template snapshot. On PATCH, a null value for an optional custom field SHALL clear it, while omitted keys SHALL retain their values. The exact validation semantics are [TKT-FR-008–010](04-functional-and-behavioral-requirements.md#42-ticket-creationupdate). The `customFields` schema is runtime-dependent: static OpenAPI cannot enumerate the effective template's keys.

### 3.4.2 Ticket Type and Template schemas

| Model                   | Fields and rules                                                                                                                                                                                                                     |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Create Type request     | Required nonblank `key` and `name`, and required `fields` array (empty allowed). Optional appearance per [TKT-API-012](#tkt-api-012--type-appearance). Type identity, initial ACTIVE status and initial template are server-managed. |
| PATCH Type request      | Optional `name: string`, `status` (`ACTIVE` or `RETIRED`), `color`, and `icon`. Omitted property retains its current value.                                                                                                          |
| Type response           | `id: UUID`, `key: string`, `name: string`, `status` (`ACTIVE` or `RETIRED`), `createdAt`, `updatedAt`, `currentTemplate` (full Template projection), and appearance per [TKT-API-012](#tkt-api-012--type-appearance).                |
| Create Template request | Required `expectedTemplateVersionId: UUID` and `fields` array representing the entire new field set (empty allowed). Each entry SHALL be nonnull and valid.                                                                          |
| Template field request  | Required registered `fieldId: UUID`, optional nullable label override, optional boolean `required` (default false) and optional nullable `constraints` object (default empty).                                                       |
| Template field response | `fieldId: UUID`, `key`, `label`, `dataType`, `required`, `constraints`.                                                                                                                                                              |
| Template response       | `id: UUID`, `version: integer`, `status` with values `ACTIVE` or `SUPERSEDED`, `fields: array`, `activatedAt` instant and nullable `supersededAt` instant.                                                                           |

Supported custom field `dataType` values SHALL be `STRING`, `NUMBER`, `BOOLEAN`, `DATE`, `DATETIME`, `UUID`, and `ENUM`. Template version transitions and historical preservation follow [TKT-FR-003–006](04-functional-and-behavioral-requirements.md#41-ticket-type-lifecycle).

### 3.4.3 Ticket list filter and sort allowlists

The query uses the shared [filter and sort grammar](../004.%20Query%20Filtering/03-external-interface-requirements.md); the `ticketTypeId` optional query parameter is a dedicated scope restriction, not an alias for `filterBy`.

| Static logical field              | Filter operators         | Sortable on Ticket list |
| --------------------------------- | ------------------------ | ----------------------- |
| `id`, `ticketTypeId`, `createdBy` | EQ, NE                   | No                      |
| `title`, `status`                 | EQ, NE, CONTAINS         | Yes                     |
| `createdAt`, `updatedAt`          | EQ, NE, GT, GTE, LT, LTE | Yes                     |

Dynamic `customFields` field availability and operator/sort support SHALL follow [TKT-FR-013–015](04-functional-and-behavioral-requirements.md#43-query-and-authorization) with the resolved query context. All scopes SHALL expose the same registered custom-field paths. Clients SHALL obtain their current capabilities from the shared registry API in [section 3.5](#35-shared-ticket-field-api). Generated OpenAPI `x-filter-by` and `x-sort-by` SHALL describe static capabilities; consumers SHALL NOT assume every dynamic field is statically enumerated.

### 3.4.4 Error and side-effect contract

Missing or invalid body fields SHALL follow the shared HTTP 422 validation contract; malformed JSON SHALL produce HTTP 400. Query syntax/allowlist failures SHALL use `INVALID_FILTER` or `INVALID_SORT`. Domain validation of EAV field values or keys can return HTTP 400 `INVALID_REQUEST`; stale expected version or conflicting field lifecycle returns HTTP 409 `DOMAIN_CONFLICT`; unknown Type/Template and unknown-or-unauthorized Ticket targets can return HTTP 404 `NOT_FOUND` under the [API error mapping](../007.%20Audit%20and%20API%20Contracts/04-functional-and-behavioral-requirements.md#42-api-v0-error-semantics). Do not collapse distinct errors into an invented universal error. Ticket creation/patch SHALL preserve immutable Type, creator and historical template association.

## 3.5 Shared Ticket Field API

### TKT-API-009 — Register a field

**Normative requirement.** `POST /api/v0/ticket-fields` SHALL register a unique immutable key and data type, assign a UUID and set status to ACTIVE. HTTP 201 SHALL return the full registered field projection and a Location header identifying the created field.

### TKT-API-010 — List and read registered fields

**Normative requirement.** `GET /api/v0/ticket-fields` SHALL return HTTP 200 with a nonpaginated array of all registered definitions, including archived definitions, ordered by key. An empty registry SHALL return an empty array. `GET /api/v0/ticket-fields/{fieldId}` SHALL return HTTP 200 with one registered field projection; an unknown UUID SHALL return HTTP 404.

### TKT-API-011 — Update and archive a registered field

**Normative requirement.** `PATCH /api/v0/ticket-fields/{fieldId}` SHALL accept only the label and status as mutable attributes and return HTTP 200 with the updated registered field projection. Omitted or null attributes SHALL retain their values. Archive behavior SHALL follow [TKT-FR-016](04-functional-and-behavioral-requirements.md#tkt-fr-016--field-lifecycle).

### 3.5.1 Request and response schemas

| Model                     | Fields and rules                                                                                                                                                                                                                                                                                        |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Create field request      | Required `key: string`, `label: string` and `dataType` from STRING, NUMBER, BOOLEAN, DATE, DATETIME, UUID or ENUM. Key and label rules follow [TKT-CON-004](07-constraints.md#tkt-con-004--common-field-reservation).                                                                                   |
| PATCH field request       | Optional nullable `label: string`, optional nullable `status` from ACTIVE or ARCHIVED. Key, UUID and type cannot be changed.                                                                                                                                                                            |
| Registered field response | Non-null `id: UUID`, `key: string`, `label: string`, `dataType`, `status`, `operators: string[]`, `sortable: boolean` and `nullable: boolean`. Capabilities follow [TKT-FR-014](04-functional-and-behavioral-requirements.md#tkt-fr-014--queryable-custom-types); nullable is true for registry fields. |

All four operations SHALL require authenticated Request Authorization. The registry collection does not accept Ticket filter, sort or pagination parameters. The response envelope SHALL use BasicMeta. Registry domain failures SHALL follow the shared domain error mapping: invalid key/label is HTTP 400 `DOMAIN_BAD_REQUEST`, duplicate key or forbidden lifecycle transition is HTTP 409 `DOMAIN_CONFLICT`, and unknown field is HTTP 404 `DOMAIN_NOT_FOUND`. Invalid or missing required body fields use the shared request validation response. Unknown field attachment and archived field attachment/publication SHALL use the corresponding registry error category.

## 3.6 Ticket Type Appearance

### TKT-API-012 — Type appearance

The existing Type create and partial-update operations SHALL accept optional string properties `color` and `icon`. The Type projection returned by create, list, read and update SHALL expose both properties as nonnull strings.

The color SHALL be an opaque OKLCH string in the form `oklch(L C H)`, using lowercase function name, single ASCII spaces, unitless decimals, and at most six fractional digits per component. Lightness SHALL be in [0, 1], chroma in [0, 0.4], and hue in [0, 360). Integer components use no leading zeros except zero. Percentages, signs, exponent notation, alpha, other CSS functions, and arbitrary CSS expressions are invalid. The server SHALL normalize insignificant fractional trailing zeros and return the canonical representation. An example is `oklch(0.637 0.237 25.331)`. This format is the shared convention for configurable appearance colors; clients MAY accept HEX and RGB input and convert it to this format before sending requests. Out-of-gamut colors MAY be represented within these bounds; rendering SHALL apply gamut mapping as needed and meet the contrast requirement.

The permitted icon values are `TICKET`, `BUG`, `CHECK_SQUARE`, `BOOK_OPEN`, `FILE_TEXT`, `FLAG`, `LIGHTBULB`, `WRENCH`, and `SHIELD`. Icon values are case-sensitive stable identifiers, not SVG, URLs, or library import paths.

When creating a Type, an omitted or null color SHALL default to `oklch(0.55 0 0)` and an omitted or null icon SHALL default to `TICKET`. When updating a Type, omitted or null appearance properties SHALL retain their current values. A client SHALL reset appearance explicitly by supplying the default color or icon. Invalid appearance values that reach request validation SHALL return HTTP 422 with `VALIDATION_ERROR`; malformed request bodies SHALL follow the existing malformed-request error contract. No part of an invalid update SHALL persist.

The existing Type operation authorization, response envelope, collection behavior and resource identity SHALL remain unchanged. Appearance metadata SHALL NOT add Ticket list filter or sort fields. See [TKT-FR-018](04-functional-and-behavioral-requirements.md#tkt-fr-018--configurable-type-appearance) for behavior.
