# KMS: technical requirements and launch gaps

Companion to the [product requirements](KMS-PRD.md). This is a design and acceptance plan, not a report of a working implementation. Provider constraints are linked to their sources; technology choices and numerical targets below are proposed pilot defaults.

## 1. Decisions in release order

| Priority / owner | Gap in the PRD | Decision and evidence needed to ship |
|---|---|---|
| Before the first tenant — platform lead | “Tenant-isolated” does not specify who enforces access on a live subscription, retry, search or export. | Enforce tenant and inbox membership on every path, including workers. Run the two-tenant isolation and revocation check below. |
| Before the first tenant — inbox lead | A provider may accept a reply just before the worker crashes. A database retry cannot prove whether the customer received it. | Make local acceptance atomic, keep ambiguous sends visible, and prove recovery without a duplicate customer message. |
| Before widget pilot — widget and email leads | An offline tab is not necessarily an offline visitor; an authenticated email webhook does not authenticate the author. | Aggregate presence across authorized tabs, track what was read, and bind verified inbound email to one thread. Pass a real two-way email test. |
| Start now; blocks external Instagram tenants — integrations lead | Successful OAuth on a developer account does not prove the right tenant asset, webhook subscription, or production permission. | Complete business verification and App Review; demonstrate inbound DM and reply on a non-app-role professional account. No public launch date based only on sandbox success. |
| Before WhatsApp pairing — tenant operator and integrations lead | A container image is not a production session store or an outage recovery plan. | Obtain policy/risk sign-off; validate local credential persistence, event spooling and device unlink on a designated number. No fallback to KMS-hosted Baileys. |
| Before customer-facing AI — knowledge owner | An edit can race an embedding job, cached answer, public page cache, or in-flight generation. | Make the published revision authoritative at serve and dispatch time; test withdrawal during generation and human takeover during a pending reply. |
| Before storing customer messages — tenant admin and operations lead | Region, retention, mail/AI subprocessors, incident owner and recoverability are unspecified. | Record the tenant’s approved data flows and retention schedule; prove a restore and erasure before accepting production data. |

## 2. Minimum deployable design

Keep the **core** a modular application with a worker, not one microservice per inbox feature. Separate **channel plugins** are justified because their credentials, failure modes and hosting boundaries differ. Pilot defaults: managed PostgreSQL for authoritative state and durable jobs, PostgreSQL full-text search for public articles, [pgvector](https://github.com/pgvector/pgvector) for the AI pilot, and Redis for disposable FAQ answers. No dedicated event broker or standalone vector database until measured load warrants one.

```mermaid
flowchart LR
  Site[Visitor browser] <--> Widget[Widget plugin]
  IG[Instagram] <--> Meta[Instagram plugin]
  VisitorMail[Visitor mailbox] <--> Mail[Email continuity plugin]
  WA[WhatsApp] <--> Tenant[Tenant-hosted Baileys]
  Tenant -->|Outbound TLS: events and command pull| Core[KMS core API]
  Widget <--> Core
  Meta <--> Core
  Mail <--> Core
  Agent[Agent inbox] <--> Core
  Help[Public help center] --> Core
  Core <--> DB[(Postgres: history, revisions, jobs)]
  Worker[Delivery and indexing worker] <--> DB
  Worker -->|Committed invalidations| RT[Centrifugo]
  RT --> Agent
  RT --> Site
  Worker <--> Cache[(Redis: reviewed FAQ pairs)]
  Worker -->|Opt-in only| Model[Model provider]
```

### Storage and plugin contract

| Record / operation | Required invariant |
|---|---|
| Membership, inbox access, installation | Scope roles to tenant and inbox. One installed provider account has one active tenant binding; reject a second binding rather than rerouting existing threads. Store provider secrets separately from conversation rows. |
| Conversation, message, assignment | Unique `(installation_id, external_thread_id)`; one nullable assignee, independent open/resolved status. Allocate a monotonic per-thread sequence on acceptance; preserve provider timestamp separately. Private notes are never eligible for an outbound job. |
| Inbound event | Versioned envelope: installation credential, event kind, stable event key, external thread/message IDs, occurrence time, payload. Store the deduplication key, message change and follow-on jobs in one transaction before acknowledging. Distinguish an original message from a receipt/edit/delete for that same message. |
| Outbound command and attempts | Commit reply and outbox command together. Lease commands; record idempotency key, attempts, next eligible time, provider ID and outcome. Back off transient throttles per installation; stop on permission loss, expiry or permanent error. A lost response after dispatch is **unknown**, not an automatic resend unless the provider guarantees idempotency or reconciliation proves no send. |
| Plugin API | `acceptEvents`, `leaseCommands`, `reportOutcome`, `heartbeat` are the minimum operations. Version the schema; advertise supported content and receipt types. Bound batch size, isolate queues per installation, and reject incompatible versions with an admin-visible upgrade action. Agents see channel and delivery state, not raw provider errors or tokens. |
| Browser session and email route | Separate visitor session, read-through sequence, verified email preference and revocable reply route. Never use an email address, site ID, thread ID or device fingerprint alone as a bearer credential. |
| Article revision and FAQ pair | Store immutable content revisions, a tenant/locale publication version, section IDs and index status. Keep editorial approval, public answer and citation revisions durably in PostgreSQL; Redis can be rebuilt from approved records. |

**Concurrency check:** Two agents claim the same unassigned thread against the same version. Exactly one succeeds; the other sees the current owner. Use the same version check for human takeover: a delayed AI job may not send after a human takes control. A reopened conversation keeps its eligible owner and does not send a second away acknowledgement for the same away period.

## 3. Channel requirements and failure checks

### Instagram DM: cheapest API path is not the shortest launch path

1. **Set up one login flow.** For the PRD’s Unified Login choice, use a professional account and business portfolio, a registered redirect URI and `config_id`. Bind authorization state to the tenant admin who started onboarding. Exchange the returned code server-side. This flow uses a portfolio system-user token and `graph.facebook.com`; `/me` is **not** the Instagram account. Enumerate assigned Instagram accounts, show the chosen account to the admin and store the binding explicitly. Expiration is configuration-dependent; do not copy a fixed 60-day refresh rule from a different login flow. [Meta authentication and token lifecycle](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/authentication).
2. **Subscribe, then declare readiness.** Request `instagram_basic` and `instagram_manage_messages`, not publishing or ads access. Validate Meta’s HTTPS callback challenge and POST signature against the raw body. Configure the `messages` field and enable notifications for the selected account; add `messaging_seen` only if the UI actually uses it. Route each entry by its receiving professional account, not the sender’s handle. Distinguish authorized, subscribed and proven working in admin setup. [Webhook setup](https://developers.facebook.com/documentation/instagram-platform/webhooks/setup) · [fields by login type](https://developers.facebook.com/documentation/instagram-platform/webhooks/fields).
3. **Keep dispatch policy close to the provider.** Compute the PRD’s conservative 24-hour cutoff from the latest qualifying customer message, not replay, reaction, echo or worker time. Recheck before sending a queued reply. On revoked access or moved asset: stop dispatch, mark reconnect required, and verify the same account before resuming. Pin a supported Graph API version and assign an owner to test the next version before retirement. [Meta platform overview](https://developers.facebook.com/documentation/instagram-platform/overview).
4. **Evidence for go-live:** In Live mode with required Advanced Access, an external tenant connects, a customer sends a text, the correct inbox receives it once, and a human reply reaches that customer. Replay the inbound event, delay a queued reply beyond the cutoff, and revoke the token. Expect one inbound message, zero expired sends, and an actionable reconnect state. Budget hosting, storage, monitoring and review effort separately from messaging fees; ads and third-party inbox subscriptions are not required for this organic DM pilot.

### Tenant-hosted WhatsApp

- Persist **both credentials and Signal keys** using a transactional local store on an encrypted tenant volume; restrict access to the connector identity. Baileys explicitly says its sample `useMultiFileAuthState` helper is **not for production**. Give one running instance exclusive ownership of a linked session. Display pairing material locally, never in cloud logs. [Baileys session management](https://baileys.wiki/authentication/session-management).
- Separate **device linked**, **provider connected**, and **KMS reachable** in health status. When the tenant host receives a live event but KMS is unavailable, spool eligible events locally until durable KMS acknowledgement, then delete spooled payloads. Bound disk use, alert before exhaustion and show a possible gap if the limit is reached. Do not promise backfill for messages never observed while the host was down.
- **Gate:** Restart during key rotation, disconnect the KMS link, reconnect and unlink from the phone. Verify the tenant can resume or deliberately re-pair, replay produces one inbox item, and an unlinked device cannot send. Before upgrading a connector, confirm data-format compatibility; roll back binaries only if the local store is compatible. Record who handles relinking outside business hours. The [Baileys disclaimer](https://github.com/WhiskeySockets/Baileys) is a policy gate, not a technical problem self-hosting solves.

### Website widget, assignment and away state

- Use an isolated widget frame and asynchronous launcher. Check exact origin and sending frame on host/widget messages; publish necessary CSP directives for script, frame and connection endpoints. Use a tenant-site-scoped session; do not depend on unrestricted third-party cookies or ask visitors to weaken browser privacy settings. Test with storage blocked and with mobile keyboard navigation. [MDN on embedded storage](https://developer.mozilla.org/en-US/docs/Web/API/Storage_Access_API).
- Connect to Centrifugo with a short-lived KMS-issued JWT carrying one server-side subscription. Give each tenant membership or widget session its own authorization generation; on revocation stop publishing to the old channel, disconnect its clients and deny refresh. Never allow arbitrary client subscribe/publish or expose private notes to visitor channels. No history on superseded channels. Publish invalidations from the committed outbox, not from the HTTP handler; keep messages, assignments and read receipts authoritative in Postgres.
- Subscribe first, buffer invalidations, fetch the authorized snapshot/timeline, then process buffered changes and deduplicate by event cursor or resource version. After reconnect (including a gateway restart), repeat that procedure and catch up by KMS sequence, not a broker offset. Keep the current authorized view visible during resync. On logout or tenant switch discard private state immediately. A live connection is not a visible read; keep per-tab heartbeats and read cursors in HTTP. See [Centrifugo server-side subscriptions](https://centrifugal.dev/docs/server/server_subs) and [recovery limits](https://centrifugal.dev/docs/server/history_and_recovery).
- Track presence using expiring heartbeats per authorized tab, and advance the visitor’s read cursor only when the reply is displayed in a visible conversation. Track **team availability** separately via tenant-timezone staffed hours and eligible agent presence. Record the away acknowledgement with a unique `(conversation, away_period)` key after the visitor message is accepted. A browser without analytics consent must pass all of these flows.

### Email continuity: a return channel, not another inbox

- Choose a mail provider with outbound transactional mail, inbound receiving and authenticated delivery events in an approved region. Pilot with a KMS-owned authenticated sending domain, tenant display name and isolated reply subdomain; configure SPF, DKIM, DMARC and inbound MX. Process hard bounces and complaints into suppression; show agents when email cannot be used.
- After the PRD’s two-minute grace period, recheck all tabs, read cursor, verified address, per-thread opt-in and suppression. Claim an unread sequence range once so two workers do not mail it twice. Retain a provider message ID and separate delivery state. If no address is verified, the widget reply remains available; no email containing conversation text leaves KMS.
- Route inbound email using an opaque, revocable reply token from the **envelope recipient**, not `Subject`, `To` or quoted history. Validate the provider callback and its trusted sender-authentication results, and match the verified visitor address before appending. Quarantine ambiguous mail; ignore auto-replies and delivery notices as customer messages. Store only the new supported text, not attachments or quoted private content. [SES receiving concepts](https://docs.aws.amazon.com/ses/latest/dg/receiving-email-concepts.html) and [authentication verdict fields](https://docs.aws.amazon.com/ses/latest/dg/receiving-email-notifications-contents.html) illustrate this distinction; SES is not a required vendor.
- **Gate:** Close one of two tabs while the other reads the reply: no email. Close both and leave the reply unread: one email. Reply from the verified mailbox: original thread and owner. A wrong sender, expired route, duplicated webhook or out-of-office response must not create a customer reply. A bounce must not undo the widget message.

## 4. Knowledge, RAG and tracking

**AI administration.** Platform identity with MFA and explicit system-admin authorization is required for every `/platform/ai/*` operation. Tenant admins cannot self-grant this role. Keep article publishing and human takeover separate from provider, model, secret alias, prompt policy, spend cap, exact FAQ approval and rollout. Reference immutable profiles in the platform’s secret/config registry; never return raw keys. Audit actor, target, version, reason and outcome for each policy change, not prompt or transcript content. AI administration alone does not grant private conversation access.

**Effective policy:** global enabled **and** current processing approval **and** workspace rollout permitting the surface. Enforce cost limits before paid calls; customer-facing widget answers also require a passing evaluation for the active policy. Fail closed if policy cannot be checked. Enforce before external embedding/generation, cache serving, and final send. Recheck queued jobs and invalidate stale approvals when processing or answer profiles change. Turning off AI stops new processing/output without disabling article publishing, lexical search or human replies. Calls already received by a provider cannot be recalled; discard their results.

**Publication and search.** Sanitize authored rich text before preview/public display. Use a stable article ID and section anchors; resolve old slugs to the current public URL. The SolidJS client renders published JSON from the API; serve a static shell, not server-rendered or prerendered article HTML. Use `Cache-Control: no-store` on mutable public content, cache fingerprinted UI assets separately, and never cache drafts. Load only published revisions for search, suggestions and sitemaps. Preview requires editor access. A stale indexing job must never activate an older revision. Withdrawal applies to the next KMS lookup, not external copies or messages already sent.

**Retrieval and generation.** Index sections by tenant, locale, article and revision. Start with lexical search plus exact vector ranking within the pilot tenant’s published sections; record embedding model/version so vectors from incompatible models are not mixed. Measure retrieval separately from answer generation: did a supporting section appear among the first five, did the answer cite it correctly, and did the system abstain when no section supported it? Do not “fix” a sparse locale by querying another tenant. Require human handoff for personal account state. Redact unnecessary identifiers before approved model calls; cap per-tenant tokens and concurrent calls, with article search available on quota exhaustion.

**Freshness and caching.** Advance publication version on publish/unpublish. Only a system-admin-reviewed exact FAQ pair is eligible for Redis; bind it to tenant, locale, policy and publication versions. Before serving any answer, validate the rollout, cited revisions and current handoff status. If any check fails, withhold the answer, even on a cache hit. **Gate:** withdraw a source or disable the workspace during generation, then repeat with Redis hot and cold. Neither path may serve the old advice.

**Tracking and erasure.** Separate optional analytics from operational session/read receipts. Allowlist page categories rather than storing arbitrary URLs; prohibit raw page text, form values and cross-site fingerprints. Inventory retention for messages, email routes, transcripts, prompts, embeddings, spool, audit logs and backups. Deletion cancels outstanding delivery/index jobs and removes derived data; replay deletion records after a backup restore before reopening access. Document provider-side retention separately. For an Indonesian pilot, assign review of roles, transfers, incident notification and data-subject requests under [UU 27/2022 on Personal Data Protection](https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022); do not infer compliance from deployment region alone.

## 5. Platform gates and evidence to collect

| Area | Pilot requirement | Evidence before launch |
|---|---|---|
| Authentication and isolation | Managed staff authentication; MFA for admins; separate tenant membership, inbox access, editor and connector permissions. Non-owner runtime database roles with tenant row-level policies and tenant-qualified foreign keys. Enforce authorization again for streams, workers, export and retrieval. [PostgreSQL: table owners normally bypass row security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html). | Two tenants with matching external IDs cannot see, assign, export, retrieve, cache or send each other’s data. Removing membership closes an existing stream and denies the next request. Audit admin, installation, assignment, export and deletion actions without logging message bodies or secrets. |
| Reliability and recovery | Point-in-time database recovery; encrypted, access-controlled backups; separate tenant-owned connector recovery. Proposed core targets: **RPO ≤15 minutes** (maximum recoverable data loss), **RTO ≤4 hours** (time to resume service). Keep outbound delivery paused during restore until possibly dispatched commands are reconciled. [PostgreSQL recovery requirements](https://www.postgresql.org/docs/current/continuous-archiving.html). | Timed isolated restore with a tenant deletion and an ambiguous send. Verify erasure, queue reconciliation and tenant isolation before dispatch resumes. Rebuild search and Redis without relying on their backups. |
| Responsiveness and capacity | Initial sizing assumption, not a forecast: 10 tenants, 100 connected widget sessions and 10 new messages/second in aggregate. Proposed target: p95 ≤2 s from KMS durable ingress to connected agent visibility; measure provider transit separately. Rate-limit by tenant, install and visitor; cap payload and queue size. | Run a representative pilot load with a noisy tenant and one unavailable connector; healthy tenants still meet the target, with no missing committed messages. Revise the envelope from the first tenant’s actual peak. |
| Operations and cost | Dashboard by tenant/install: last successful exchange, auth state, oldest eligible queued item, unknown-send count, email bounce rate, indexing lag, stale-answer blocks, model tokens and spend. Use correlation IDs rather than bodies in traces. Give each alert a named operator and action. | Pause one plugin and alert on oldest eligible reply >5 min, without paging for a deliberate policy block. Exercise reconnect, re-pair, queue inspection, per-tenant AI disable and bounced-email recovery. Record costs per 1,000 conversations before setting pricing. |

## 6. Product gaps not worth building blindly

- **Receipts and screenshots:** Text-only may prevent resolution of the pilot’s most common payment case. Sample the first tenant’s recent cases and count how many needed an image. If essential, move secure attachments ahead of AI: MIME/size allowlists, malware checks, tenant-authorized downloads and deletion. Otherwise keep the PRD’s explicit unsupported-item notice.
- **Routing:** Manual claims and reassignment cover the pilot. Measure time in Unassigned and oldest waiting case before adding round-robin, skills, or SLA rules. More routing logic will not compensate for missing after-hours staff.
- **Existing content and languages:** Determine who owns each policy, launch locale and revision. If a pilot tenant already has articles, agree an import and URL-redirect plan rather than typing everything again. Test search with actual local terms before promising multilingual support.

**Build order:** prove widget → assigned agent → verified email reply first; start Meta review and WhatsApp operating approval in parallel. Enable each external channel only after its own round trip and revocation checks. Enable customer-facing AI last. No new founder input is required to start these designs; the outstanding tenant, language, residency, attachment and staffing decisions remain in PRD §10.
