# 2. Overall Description

## 2.1 Ticket Types and template lifecycle

Users can create a Ticket Type with its initial field set in one request. Each Type has a stable key and exactly one active immutable template snapshot. A configuration change creates and activates a new version and supersedes the former version atomically. Historical versions remain readable. The public API has no server-side draft or separate publish/retire operation.

## 2.2 Create and update flow

Creating a Ticket requires an ACTIVE Type, the current ACTIVE template, a nonblank title and status, and values consistent with the template's required fields and constraints. The server derives Ticket identity, creator and time metadata and persists custom fields against the selected version.

A PATCH updates only supplied common fields or supplied `customFields` entries. An omitted key retains its prior value; an explicit null for an optional field removes its stored value; required fields cannot be cleared. A PATCH does not change the Ticket's creator, Type or pinned historical template version.

## 2.3 Schema evolution

Templates are **immutable from activation**. Users register custom fields independently of templates; each template field references a registered UUID. Registry key and data type are immutable. Multiple Ticket Types and versions can reference the same definition while retaining independent labels, required flags and constraints. New versions do not migrate existing Ticket values or reinterpret them under the latest schema; every Ticket remains validated against its historical version.

## 2.4 Query and security integration

Ticket list queries may combine optional Type scope, the client FilterBy expression, ordered repeated SortBy clauses and the mandatory Object Authorization predicate. Sorting and filtering occur in the **database before offset pagination**. List, read and update use one registry-owned query namespace, independent of the Ticket Type or template version. A field absent from a Ticket's pinned template or without a stored value is missing, not an incompatible query path.

## 2.5 Public capability boundary

The v0 API exposes Ticket creation/list/read/update, Ticket Type/template management and shared field registration/list/read/update. Registry, Type and template list responses are not paginated; Ticket collection is offset-paginated. No Ticket DELETE, Type DELETE, assignment, sprint/project association, comment thread, attachment route or configured status-transition engine is part of this SRS.

## 2.6 Stakeholders and consequences

API consumers need the exact schema, allowed fields, version identity and error responses to construct compatible requests. Security reviewers must confirm no unauthorized Ticket is returned or counted. QA must cover template history, missing/invalid custom fields, partial updates and query/authorization composition without generating redundant test combinations.
