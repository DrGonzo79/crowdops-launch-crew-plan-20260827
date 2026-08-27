# Architecture

```mermaid
flowchart LR
  P[Agency producer] --> W[Responsive web app]
  C[Field crew] --> O[Offline-capable crew web]
  W --> A[API + authorization]
  O --> A
  A --> D[(Postgres)]
  A --> R[Realtime channel]
  A --> Q[Job queue]
  Q --> S[SMS provider]
  Q --> M[AI draft + report renderer]
  M --> B[(Object storage)]
  A --> T[Metrics, logs, traces]
```

## Contracts

All mutations use `launch_id`, actor, client-generated idempotency key, expected version, device timestamp, and server timestamp. Safety-critical changes create immutable notice and acknowledgement events.

## AI boundary

The model receives only approved structured facts and template passages. JSON schema validation rejects unsupported fields. Every sentence in the report maps to source event IDs. Human approval is mandatory.

## Scale path

Partition realtime channels and jobs by launch. Postgres indexes: `(launch_id, created_at)`, `(launch_id, zone_id, created_at)`, unique idempotency key per tenant. Archive media separately. At 100×, separate notification and reporting workers; operational writes remain relational.

## Recovery

Polling fallback, local offline queue, bounded retries with dead-letter visibility, daily backups, point-in-time restore, CSV evidence export, and per-launch manual call tree.

