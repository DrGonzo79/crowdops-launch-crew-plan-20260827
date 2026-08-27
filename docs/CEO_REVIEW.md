# CEO review

**Mode:** Scope reduction. Prove a single-city managed-service wedge before platform expansion.

## Premise challenge

The customer does not want “street marketing software.” They want the client to never discover operational chaos. Crowd creation is partly creative/media buying and cannot be guaranteed by a field crew. The plan was changed to sell operational control, safety visibility, and evidence.

## Strongest challenges and decisions

1. **ICP:** “Brands and agencies” was two buyers. Decision: experiential agency producers are the buyer; brands are read-only stakeholders.
2. **Wedge:** A full platform delays evidence. Decision: paid readiness audit → concierge launch package → productize repeated steps.
3. **Economics:** Staffing can erase margin. Decision: minimum 40% target gross margin, deposits before labor commitments, explicit overtime/change orders.
4. **GTM:** Cold outbound without event timing is weak. Decision: partner with experiential agencies, staffing firms, venues, and security vendors around known launch calendars.
5. **Moat:** Dashboard features are copyable. Decision: compound verified crew performance, venue playbooks, and anonymized operating benchmarks.

## Architecture and shadow paths

Happy path: producer configures launch → crew checks in → captains submit counts → alerts route → report exports.

- Nil/empty: no zones or roster blocks event activation.
- Stale/offline: show last-updated age, queue signed updates locally, replay idempotently.
- Upstream failure: WebSocket failure falls back to polling; SMS failure becomes a named alert with manual call tree.
- Conflict: inventory/capacity changes require version check and acknowledgement trail.

## Named failure modes

- `CrewNoShow`: activate approved backup; producer sees staffing deficit and ETA.
- `CountStale`: zone turns amber/red; captain receives SMS; lead starts manual count.
- `CapacityThresholdBreached`: freeze entry workflow and escalate to designated safety authority.
- `NoticeDeliveryFailed`: retry bounded times, expose failed recipients, activate call tree.
- `OfflineReplayConflict`: retain both events, flag supervisor resolution; never silently overwrite.
- `ReportGenerationFailed`: preserve evidence, retry job, provide CSV/manual template.

## Security, observability, and trust

Tenant isolation, least privilege, audit events, encrypted transport/storage, short-lived crew access, and no unnecessary attendee PII. Dashboard metrics: count freshness, crew fill, notice delivery/ack latency, incident acknowledgement, API error rate, offline backlog, and report SLA. Alerts and a launch-specific runbook are required before pilots.

## Explicitly deferred

National marketplace, automated recruitment, biometric/ticket identity, autonomous safety decisions, demand generation guarantees, dynamic labor pricing, and multi-city optimization.

**Status:** DONE_WITH_CONCERNS — demand and insurance exposure remain unvalidated; the plan includes kill criteria.

