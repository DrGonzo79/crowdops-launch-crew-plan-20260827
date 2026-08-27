# CrowdOps — launch-day operations for experiential agencies

CrowdOps is a white-label field-operations service and lightweight control plane for agencies running high-attendance consumer product launches. Agencies keep the brand relationship; CrowdOps makes the physical launch safe, measurable, and repeatable.

Source: [Ideabrowser public opportunity](https://www.ideabrowser.com/hub/ideas/a-launch-day-street-crew-for-consumer-brands-1552236e) (public page may require sign-in). This repo contains an independent build plan, not the paid newsletter text.

## The painful status quo

Fans arrive hours before event staff. Product limits change without reaching the back of the line. Agencies coordinate guards, ambassadors, check-in, and client updates across texts and spreadsheets. When crowd assumptions are wrong, stores delay or close, police may intervene, and the agency owns a reputational mess without a reliable incident record.

## Narrow paid wedge

Sell one outcome in one city: a launch-day command package for agency producers managing 200–1,500 attendees.

- 7-day planning sprint: site/queue map, rules, staffing roster, escalation tree.
- 12-hour field operation: lead, check-in crew, live headcounts, threshold alerts, backups.
- 24-hour evidence pack: attendance timeline, incidents, footage manifest, client-ready report.

Start as a managed service. Software exists to make the crew unusually reliable, not as a standalone SaaS pitch.

## ICP and JTBD

**Buyer:** experiential agency producer/director at a 10–100 person agency, responsible for a $50k–$250k launch in NYC. They win by delivering spectacle without safety surprises and lose future brand work after a chaotic opening.

**JTBD:** “When a brand expects a visible crowd, give me a trained local crew and one live operating picture so I can prove turnout, control risk, and keep the client informed.”

## MVP workflow

1. Producer submits venue, window, expected turnout, inventory rules, and stakeholders.
2. Ops lead creates zones, queue capacity, thresholds, staffing posts, backups, and run-of-show.
3. Crew checks in by QR; zone captains submit counts and incidents from mobile web.
4. Dashboard shows total/zone counts, wait estimate, staffing gaps, inventory messages, and escalation state.
5. Producer exports a branded launch report after event close.

### Demo account

- Client: Northstar Footwear / “Volt One” drop
- Venue: SoHo flagship; 650 expected; 500 units; limit 1/person
- Live: 428 guests, 37-minute wait, 14/15 crew checked in, Zone C at 82% capacity
- Alert: product-limit message acknowledged by 3/4 zone captains
- KPIs: zero recordable incidents, count freshness 2m 14s, 91% SMS reach, 4.7/5 agency score

## Offer ladder and economics

| Offer | Price | Delivery cost target | Gross margin target |
|---|---:|---:|---:|
| Readiness audit | $1,500 | $450 | 70% |
| City launch package | $12,000 | $7,200 | 40% |
| Multi-site launch | $32,000+ | $20,000 | 38% |
| Agency retainer (4 launches/qtr) | $38,000/qtr | $22,800 | 40% |

At 4 single-city launches/month, revenue is $48k and target gross profit is $19.2k before central overhead. Deposits cover committed labor: 50% at booking, 40% three business days before, 10% on report delivery.

## Data model

`Agency`, `Brand`, `Launch`, `Venue`, `Zone`, `RunbookStep`, `CrewMember`, `Shift`, `CheckIn`, `Headcount`, `InventoryNotice`, `Incident`, `Acknowledgement`, `MediaAsset`, `Report`, `AuditEvent`.

Every operational update is append-only with actor, timestamp, source, and launch ID. Personally identifying attendee data is avoided in v1; check-in uses anonymous counts unless the agency supplies consented ticket IDs.

## Technical architecture

- Next.js/TypeScript responsive web app; offline-capable crew view.
- Postgres with row-level agency isolation; object storage for approved media.
- Realtime updates via managed WebSocket/SSE channel; SMS fallback for critical notices.
- Background jobs for stale-count alerts, acknowledgements, and report generation.
- Role model: agency producer, ops lead, zone captain, crew, read-only client.
- Observability: structured audit log, event freshness, delivery latency, SMS failures, incident SLA, report-generation failures.

## AI/model strategy

AI drafts a runbook from structured event inputs, summarizes incident notes, and assembles a report narrative. It never sets capacity limits, clears safety incidents, or sends operational changes without human approval. Use a small hosted model with structured JSON output, retrieval over approved templates, prompt/version logging, redaction, and deterministic validation. Measure edit distance, approval rate, unsupported-claim rate, latency, and cost per report. Rules—not a model—drive safety thresholds.

## Validation plan

- Interview 12 NYC experiential producers; obtain 3 anonymized run-of-show documents and 3 postmortems.
- Shadow 2 launches from setup through teardown without demoing software.
- Pre-sell 3 readiness audits; success means 2 convert to paid field operations.
- Concierge pilot with forms/SMS/dashboard mock before custom crew app.
- Kill condition: fewer than 2 of 12 buyers will pay $1,500 for readiness or no agency shares a real upcoming brief.

## Moat

The code is not the moat. The defensible loop is vetted city crews + venue-specific operating memory + incident/attendance benchmarks + agency trust. Each launch improves staffing reliability, threshold calibration, and reusable site playbooks. Never claim crowd generation as guaranteed; sell execution quality and evidence.

## Build prompts

### Phase 1 — control room prototype

> Build a responsive Next.js TypeScript prototype named CrowdOps. Use seeded data for Northstar Footwear’s SoHo “Volt One” launch: 650 expected, 500 units, 14/15 crew present, 428 guests, 37-minute wait, four zones, Zone C at 82% capacity. Implement role-switched views for agency producer, ops lead, and zone captain. The dashboard needs live KPI cards, a zone-capacity diagram, crew roster, run-of-show, inventory notice acknowledgements, and incident timeline. Use local seeded state, accessible components, loading/empty/error states, and tests for threshold colors and role permissions.

### Phase 2 — operational backend

> Add Postgres persistence and an API for Launch, Zone, Shift, CheckIn, Headcount, InventoryNotice, Acknowledgement, Incident, and AuditEvent. Make updates append-only and tenant-scoped. Add optimistic UI with idempotency keys, stale-state conflict handling, offline queue/replay, realtime subscriptions, and SMS fallback abstraction. Seed the Northstar launch. Add integration tests for duplicate submissions, late/offline updates, authorization failures, and upstream messaging failure.

### Phase 3 — reporting and reliability

> Add a human-approved AI report workflow that converts structured launch metrics and incident notes into a branded draft without inventing claims. Validate structured output, redact PII, log prompt/model versions, and show citations back to source events. Add a PDF export, observability dashboard, alerts for stale counts and failed notices, and a runbook covering WebSocket outage, SMS outage, worker no-show, capacity breach, and report failure. Include end-to-end tests for the full plan→operate→report workflow.

## Further documents

- [Office Hours diagnostic](docs/OFFICE_HOURS.md)
- [CEO review](docs/CEO_REVIEW.md)
- [PRD](docs/PRD.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Roadmap](docs/ROADMAP.md)
- [GTM](docs/GTM.md)
- [Risks](docs/RISKS.md)

