# 11. Appendices

These diagrams and JSON snippets illustrate the registry/Type/Template/Ticket relationships. An example is not evidence that a Type or field already exists.

## 11.1 Schema Version Lifecycle

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: Create snapshot
    ACTIVE --> SUPERSEDED: Activate newer version
```

Activation is atomic and requires the current snapshot UUID for a subsequent version. Historical Tickets remain pinned to their own version.

## 11.2 Ticket Storage

```mermaid
flowchart TB
    type[Ticket Type] --> definition[EAV schema definition]
    definition --> version[EAV schema version]
    registry[Shared Ticket field registry] --> field[Stable field identity]
    version --> attachment[Template field reference and metadata]
    attachment --> field
    version --> instance[EAV schema instance]
    ticket[Ticket] --> instance
    ticket --> type
```

## 11.3 Type and Field Example

```json
{
  "key": "bug",
  "name": "Bug"
}
```

Register a field with `POST /api/v0/ticket-fields`:

```json
{
  "key": "severity",
  "label": "Severity",
  "dataType": "ENUM"
}
```

Use its returned UUID when creating a Type or activating a new immutable template. A subsequent activation includes the expected current version:

```json
{
  "expectedTemplateVersionId": "1bfc1bb3-4d20-41a5-9dd9-a0351d9753a1",
  "fields": [
    {
      "fieldId": "c4bf50d4-28bf-41db-98db-633e4fdcae0d",
      "required": true,
      "constraints": { "options": ["LOW", "MEDIUM", "HIGH"] }
    }
  ]
}
```

Examples describe request shapes and do not imply pre-created Types.
