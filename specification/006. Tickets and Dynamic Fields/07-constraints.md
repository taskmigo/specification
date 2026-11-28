# 7. Constraints

Template immutability, common-field reservations, resource-owned authorization and lack of a workflow engine are hard constraints.

## 7.1 Scope and Ownership

### TKT-CON-001 — Internal EAV contract

**Normative requirement.** `:modules:internal:eav` SHALL remain an internal reusable implementation capability. Public Ticket APIs SHALL expose Ticket Type and Template models rather than generic EAV persistence entities.

### TKT-CON-002 — Type invariants

**Normative requirement.** Type key and owning EAV definition SHALL be immutable after Type creation. A RETIRED Type SHALL NOT accept new Tickets.

### TKT-CON-003 — Template invariants

**Normative requirement.** All public template snapshots SHALL be immutable. The system SHALL activate a new version and supersede the old version atomically; no client-managed draft or independent template retirement exists. A registered field UUID SHALL NOT be reassigned to a different key/type.

### TKT-CON-004 — Common field reservation

**Normative requirement.** A registered field key SHALL be case-sensitive, at most 200 characters and match `[A-Za-z][A-Za-z0-9_]*`. The registry SHALL reject common or reserved Ticket keys: `id`, `ticketTypeId`, `templateVersionId`, `schemaInstanceId`, `title`, `status`, `createdBy`, `createdAt`, `updatedAt`, `version`, `customFields`, and Query Language keywords `const`, `if`, `else`, `return`, `in`, `true`, `false`, `null`, `all`, `any`, `none`, `len`, and `contains`. The default label SHALL be nonblank and at most 200 characters.

## 7.2 Security and Query

### TKT-CON-005 — Resource-scoped authorization

**Normative requirement.** The Ticket module SHALL execute authorized persistence queries using provider-owned Authorization predicates, not by loading all rows and filtering them in memory.

### TKT-CON-006 — No implied workflow

**Normative requirement.** A Ticket's arbitrary nonblank `status` SHALL NOT be described as enforcing a workflow, configured transition graph, or permission-based status-transition rule. Those features require independent specification and code.

## 7.3 Historical Data

### TKT-CON-007 — No automatic migration

**Normative requirement.** Template changes SHALL NOT automatically revalidate/migrate existing Ticket instances against a newly activated schema.

### TKT-CON-008 — v0 contract boundary

The shared registry replaces the template-local field creation contract. The v0 implementation SHALL NOT introduce a legacy API adapter or automatic historical-identity conversion to preserve the superseded contract. Any existing environment requiring data preservation across this breaking change needs a separately approved upgrade plan. This does not relax historical pinning within the new architecture.
