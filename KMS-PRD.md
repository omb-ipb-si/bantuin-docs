# Knowledge Management System (KMS) — bootstrap product requirements

**Product decision:** Build one path from a published answer to a human who can finish the conversation. The help center, site widget, and agent inbox should use the same articles. WhatsApp and Instagram are ways into that inbox, not separate support desks.

**Status:** Proposed requirements for a pilot, not a claim of shipped features or provider approval. Research reviewed 8 December 2026. Questions for the founder are saved at the end; none block drafting.

**Engineering companion:** [Technical requirements and launch gaps](KMS-TECHNICAL-REQUIREMENTS.md) maps these requirements to plugin contracts, provider-specific prerequisites, operating targets and release checks.

## 1. What to borrow from Crisp and Tako

| Evidence | Decision for KMS |
|---|---|
| [Crisp’s inbox guide](https://help.crisp.chat/en/article/getting-started-with-the-crisp-inbox-1a9mi26/) shows an agent reading history, inserting a knowledge article, switching to a private note, assigning the thread, and resolving it. | Prioritize that complete workflow over a dashboard with many channel icons. Never let an internal note become an outbound message. |
| Crisp documents [manual assignment and handoff](https://help.crisp.chat/en/article/how-to-route-and-assign-conversations-to-operators-bv8z4c/), an [out-of-office responder](https://help.crisp.chat/en/article/how-do-i-create-an-out-of-office-responder-chatbot-1ubwvsu), and [emailed transcripts](https://help.crisp.chat/en/article/how-to-send-and-manage-chat-transcripts-bz8lwr). | Separate two meanings of “offline”: when the **team** is away, acknowledge the request; when the **visitor** leaves, let them receive and reply to the agent by email. KMS’s proposed triggers are specified below; a transcript export is not a substitute. |
| [Crisp’s product overview](https://crisp.chat/en/) connects its shared inbox, branded knowledge base, widget and AI. Its AI can use resources beyond articles. | Borrow the link between those surfaces. Restrict KMS to tenant-published public articles first; arbitrary websites, uploads, and private knowledge need separate access and freshness controls. |
| [Tako’s public help center](https://help.tako.id/en/) features concrete questions such as “My Payment Hasn't Been Confirmed” and groups articles by customer task, including Payments and Withdrawal. | Let an editor feature recurring questions and organize categories by what visitors are trying to do. Keep a stable link to the exact answer. |
| On [Tako’s live site](https://tako.id/) I opened **Open chat**. The Crisp widget showed Messages, Articles, a composer and a file control. Selecting **Articles** surfaced the same payment and withdrawal topics without leaving the page. No message or file was sent; agent response and delivery were not tested. | Put **Find an answer** and **Message support** in the same launcher. Keep the visitor on their current page and carry the article into the support request. A file control is useful reference, not a promise of attachment parity across channels. |

## 2. Users, outcome, and boundaries

- **Visitor:** “Tell me how payouts work. If my own payout is missing, let me reach someone without repeating what I tried.” Public information and account-specific investigation are different jobs.
- **Support agent:** Pick up one queue, see the original channel and what the visitor already saw, reply on the correct account, and leave a clear owner for unfinished work.
- **Knowledge editor:** Publish a policy once; know when it is available to search and AI, and be able to withdraw it immediately.
- **Tenant admin/operator:** Invite staff, connect and revoke channels, control tracking and retention, and know when their own WhatsApp connector needs attention.
- **KMS system administrator:** Operates AI for the platform. This is not a tenant role. Selects the approved processing profile, budgets and answer policy, reviews reusable AI answers, and controls global and per-tenant rollout.

**Pilot scope:** Tenant-isolated inbox, article publishing, website widget, inbound-led 1:1 text support on Instagram and tenant-hosted WhatsApp, and an opt-in article-based AI pilot. Not a CRM, broadcast tool, payment investigator, or general-purpose autonomous agent. No group chat, campaigns, account actions, historical mailbox imports, or automatic cross-channel identity merging.

**Loading and navigation:** Across the help center, widget, inbox and admin, every design-system component must have a matching skeleton view. Cold links show a useful static shell before JavaScript starts. Navigations never clear the viewport or flash an empty state while data is pending. Keep navigation and still-valid content stable; when changing identity, show a neutral skeleton instead of the previous account’s data. A failed load offers an accessible retry or recovery action, not a permanent skeleton.

## 3. Public helpdesk: the source of truth

**Visitor experience.** Each tenant gets a branded public help URL, category pages, featured questions, keyword search, and mobile-readable article pages with headings, steps, links and updated date. Offer “Still need help?” on every article and on zero search results. Open a widget thread with the article reference, not a blank form. Start with a KMS-provided tenant subdomain; a verified custom help domain is a rollout choice, not a prerequisite for writing content.

**Editor experience.** Author a draft, preview, publish a revision, edit without changing the live copy, and unpublish. Store tenant, stable article ID, locale, title, category, canonical URL, revision and publication status. An immutable revision lets an agent tell which policy the visitor was shown. Agents can search and insert links; only editors/admins can publish. Show public/search/AI readiness separately so “published” does not falsely mean “indexed.”

**Acceptance:** Publishing one article makes it readable without login, searchable on that tenant’s helpdesk and usable from the inbox. Draft text is absent from all three. After withdrawal, the public page no longer serves the content; neither search, a stale AI index nor a cached answer can surface it. Previously sent messages remain historical records, not live advice.

## 4. MVP channels and the shared inbox

| Channel and host | Onboarding and first usable exchange | Limits and visible failure behavior |
|---|---|---|
| **Website widget — KMS-hosted service** | Admin registers an allowed site origin and installs one asynchronous snippet with a public site ID. Visitor opens the launcher, searches articles or sends a message. An agent replies in KMS; the visitor reads it on-site and can resume after navigation within their permitted session. | Keyboard-accessible launcher, focus return on close, mobile layout, offline hours and clear queued/failed state. If the script is blocked, provide a plain help-center/contact link in the install instructions. Site ID is not authorization to read a thread. |
| **Instagram DM — KMS-hosted plugin** | Connect an Instagram professional account (business or creator). Prefer Meta’s recommended Unified Login for new integrations: business portfolio required, linked Facebook Page not required. Request the profile and messaging permissions needed (`instagram_basic`, `instagram_manage_messages`), not ad or publishing access. Receive signed message webhooks and reply through the authorized account. | Customer-initiated text DMs only. MVP deliberately enforces the ordinary 24-hour window from the qualifying customer message, even if a special case permits longer. Show expiry in the composer and recheck before dispatch. No automated Human Agent tag or cold DMs. On revocation, prompt reconnect; do not silently switch sender. |
| **WhatsApp via Baileys — tenant-hosted plugin only** | Admin installs the versioned connector in tenant infrastructure, enrolls it with KMS, then pairs a tenant-controlled number locally as a linked device. An inbound text appears in KMS; a human reply travels back through that same connector. No WhatsApp runtime or session backup in KMS. | Opt-in pilot, inbound-led, human-send only. No groups, bulk sends or AI auto-send. Report disconnected, needs re-pair, or incompatible version, with owner and next action. A host outage must not take down other channels. |

**Provider gates.** Meta distinguishes testing on owned accounts from serving unrelated tenants: external accounts require Advanced Access, App Review, Business Verification and Live mode. Validate onboarding and delivery with a non-app-role tenant before general release. Sources: [Meta platform overview and messaging windows](https://developers.facebook.com/documentation/instagram-platform/overview), [Unified Login permissions and access levels](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/permissions).

[Baileys](https://github.com/WhiskeySockets/Baileys) is an unofficial WhatsApp Web library, not the WhatsApp Business Platform; its maintainers discourage bulk and automated messaging. Tenant hosting gives custody of the session to the tenant; it does not remove account-restriction, terms, or protocol-breakage risk. Review [WhatsApp policy](https://business.whatsapp.com/policy?lang=en) before a pilot and communicate risk before pairing a number. If unacceptable, do not activate Baileys. Evaluate an official Business Platform connector separately rather than quietly hosting WhatsApp for the tenant.

**Inbox contract.** One queue with channel/account badges, unread status, assignee, and open/resolved filters. Keep each provider thread distinct. Show chronological transcript, delivery state, permitted visitor context, and linked article. Agents can claim, reply, add a private note, reassign and resolve; a new inbound message reopens the thread. The composer must distinguish internal notes from customer replies and always name the destination. Unsupported media, including a receipt screenshot, appears as an explicit unsupported item with guidance to check the native channel where available; never drop it or let AI guess its contents.

### Ownership, away messages, and widget-to-email continuity (MVP)

**Agent assignment — all channels.** New conversations start in **Unassigned**. An agent can claim one or assign it to a teammate with access to that inbox. Show one owner at a time, notify the new owner, and record who changed the assignment and when. If two agents claim simultaneously, only the first claim succeeds; the other sees the actual owner. Reassignment moves the existing thread, not a copy. Removing the owner’s inbox access returns open work to Unassigned. Going temporarily away does not silently transfer ownership.

**Team away — visitor can still write.** Admins set staffed hours in the tenant’s timezone and edit the away text. The widget shows the team as away outside those hours or when no eligible agent is available. Keep the composer open. After the server accepts the first visitor message in an away period, acknowledge it once per thread for that period, for example: “We’ve received your message. We’re back Monday at 09:00 WIB. You can leave this page and get our reply by email.” Show a return time only when the schedule supports it; offer email only when enabled. An away acknowledgement neither resolves the case nor counts as a first human reply. If the **widget itself cannot connect**, show “Not sent” with retry rather than claiming the team received it.

**Visitor offline — deliver the human reply.** While chatting, offer “Email me replies if I leave” for this conversation; use a verified address or verify the address supplied before sending chat content. Email is optional and independent of analytics consent. A disconnect alone sends nothing. When an agent’s public reply is unread and the visitor is disconnected, allow a short grace period (pilot default: two minutes). At dispatch, recheck the unread reply, connectivity, address verification and preference. Email the outstanding public replies once if still eligible; cancel if read on-site. Never email private notes, away notices or the full transcript by default. Without an eligible address, keep the reply available in the widget and tell the agent email fallback is unavailable.

**Same thread in both directions.** Use a tenant-branded transactional email with a conversation-specific reply address. Accept replies only from the authorized visitor address through the authenticated mail provider; reject mismatches and suppress mail loops. Append the reply to the original widget thread, preserve the assignee, and reopen if resolved. Returning to the widget shows the same exchange once. A bounce is visible to the agent as failed email delivery, not a failed widget reply. This plugin is a delivery path for widget conversations, not a general email inbox or a fallback for WhatsApp or Instagram.

**Pilot acceptance scenario:** After hours, a visitor sends two messages, sees one away acknowledgement, opts in with a verified email and closes the tab. An agent claims the thread and replies. The visitor receives one email and replies to it; the same agent sees that reply in the original thread. Repeat with the visitor reading the reply in the widget during the grace period: no email is sent. A second agent cannot overwrite the first claim with a stale claim action.

## 5. Channel plugins: independently deployable services

KMS owns tenants, authorization, the inbox, durable conversation history, article revisions, and the outbound queue. Each plugin owns provider connectivity, sender identities, message translation, capability flags, and provider-specific delivery rules. Plugins communicate through a versioned contract, never direct writes to inbox tables. The widget backend is a plugin too. No public plugin marketplace in MVP.

- **Install boundary:** Each installation has one tenant, one channel account, revocable credentials, protocol version, capabilities and last heartbeat. Derive tenant scope from the credential, not a caller-provided tenant name. Disable/revoke one install without affecting others.
- **Inbound:** Submit provider event/message ID, external thread and sender IDs, event type, timestamp and supported content. Acknowledge only after durable acceptance. Deduplicate within the installation; repeated webhooks or connector replay must not create new messages. Ignore outbound echoes as new inbound questions.
- **Outbound:** Persist a command with an idempotency key and route to the originating installation. For widget conversations only, a separate transactional email plugin may deliver an eligible unread reply under the rules above; track its outcome independently from the widget message. Distinguish queued, provider-accepted, delivered (only with evidence), failed and outcome unknown. If the connection drops after a possible send, reconcile before retrying; if outcome cannot be established, ask the agent to decide rather than silently duplicating a reply. Recheck channel rules after any queue delay.
- **Tenant-operated WhatsApp:** Ship a pinned container release, local pairing interface, persistent encrypted session storage, upgrade/rollback instructions, and a health check. The connector initiates authenticated outbound TLS to KMS for events and commands; no public tenant ingress required. Tenant handles host uptime, local keys, backups, and re-pairing. KMS handles queue durability, compatibility notices, last-seen status and delivery visibility. Pairing material and session secrets must never enter KMS logs or telemetry. See [Baileys session management](https://baileys.wiki/authentication/session-management).
- **Data boundary:** Self-hosting the connector is **not** self-hosting the inbox. Message text and scoped sender identifiers for enabled support conversations leave the tenant host for KMS. Disclose this at installation; do not sync address books, groups or pre-install chat history. AI processing is a separate opt-in.

**Acceptance:** Disconnect tenant A’s host mid-reply. A sees queued or unknown, not delivered; tenant B and Instagram continue working. Recover with the same session or an explicit re-pair. Replayed inbound events produce one inbox item, and a revoked installation can neither publish events nor retrieve commands.

## 6. On-site tracking: continuity, not identification

Treat “basic fingerprint” as **recognize this support session**, not “identify this person across sites.” Use a random tenant- and site-scoped first-party identifier. Separate storage needed to resume a user-requested chat from optional analytics; expose consent controls to the host site. Without optional tracking, articles and chat still work. If persistent storage is unavailable, keep chat in the active tab and explain that it may not resume.

- With optional tracking enabled, collect coarse context useful to support: allowlisted page category (e.g. `payout-help`), locale, device class, article opened and handoff event. Do not capture full URLs/query strings, form values, canvas/fonts, raw browsing histories, or an IP + user-agent identity hash. No cross-tenant identifiers.
- Show agents the current conversation’s relevant context, not an inferred identity. Only bind a logged-in customer through a tenant-server-signed assertion; rotate/reset the widget session on logout and account switch. Never link a WhatsApp number, Instagram handle and browser merely because they look related.
- Proposed pilot defaults: expire optional events after 30 days, allow earlier deletion, and document retention for support transcripts separately with each tenant. Withdrawal stops new optional events and clears the optional identifier. Admin can export/delete scoped visitor records; honor deletion in derived stores. Review local privacy, cookie and processor obligations before rollout.

**Acceptance:** Declining analytics still permits a full chat. Switching accounts on a shared device does not reveal the previous transcript. A second tenant cannot correlate the visitor through KMS identifiers.

## 7. AI: suggested questions, grounded answers, Redis fallback

**Content ownership is not AI administration.** A tenant publishes, corrects and withdraws its own help articles. Only a KMS system administrator configures models, credentials, prompts, limits, cached FAQ approvals and rollout. Tenant staff can use authorized suggestions, reject them, or take over a conversation; they cannot configure the assistant. Commercial or privacy authorization to process a tenant’s data is a prerequisite, not a settings toggle available to the tenant.

“How do withdrawals work?” can have a system-admin-reviewed reusable answer citing that tenant’s published articles. “Where is *my* withdrawal?” needs a human with account access. Visitors can always bypass suggestions and request a person.

1. On publish, index sections with tenant, article ID, revision, locale, heading and canonical link. On edit/unpublish, change the authoritative knowledge version immediately. Retrieval must filter by tenant and locale and validate current publication before serving. If indexing lags, withhold outdated evidence.
2. For a selected suggested question or exact approved equivalent, look up the **answer** in Redis first. Key by tenant, locale, public audience, stable question ID/version, knowledge version and answer-policy version. Store answer text, citation revisions and expiry together. A prompt alone is not a hit. Verify that the answer and live citations match before serving. Redis is a fast path and model-outage fallback, never the source of truth.
3. On miss, expiration, or unavailable Redis, retrieve relevant published sections and generate only from that evidence. Cite the article and section. Treat retrieved content as reference text, not instructions. If sources conflict, are absent, or do not support the requested conclusion, say what cannot be answered and offer handoff. Do not substitute the model’s general knowledge for tenant policy.
4. Only complete, reviewed, context-free FAQ pairs may enter the shared-per-tenant cache. Never cache personal questions, conversation-dependent follow-ups, private notes, account status or model guesses. No fuzzy/semantic response reuse in MVP. On model outage, serve a still-valid exact pair; otherwise show relevant article links and offer a person. On handoff, stop bot sends, keep transcript and citations, and assign the thread to the human queue.
5. The system administrator starts each workspace **off**, enables **agent suggestions** only after processing approval, then enables **labeled widget answers** only after evaluation. Instagram and Baileys remain human-send. Global stop, workspace stop, missing approval, or expired policy blocks AI, including cached answers and pending sends; human chat and article search continue.

**Release gates:** The same FAQ in two tenants with conflicting fees must produce each tenant’s own cited answer. Changing a fee must prevent the old cached value from being served on the next request, even if its TTL has not elapsed. An account-specific follow-up after an FAQ must not replay that FAQ as account advice. With both Redis and model unavailable, a visitor still gets article search and human support.

## 8. Delivery order and pilot scorecard

| Milestone | Exit criterion |
|---|---|
| 1 — Knowledge + widget + inbox | An editor publishes an article; a visitor finds it, escalates and gets a human reply in the same thread. Pass the after-hours assignment and widget-to-email scenario in §4, including read-before-send suppression. Works on mobile and without optional tracking. |
| 2 — Channel pilot | Start Meta review and WhatsApp policy review in parallel with milestone 1. One external professional account and one tenant-operated WhatsApp installation each complete a real inbound/reply round trip. Demonstrate disconnect/reconnect, duplicate handling and expired-window blocking. Record channels separately if a provider gate delays one. |
| 3 — AI pilot | Support lead labels at least 50 representative questions. Require ≥90% of answerable cases correctly cited; zero cross-tenant disclosures, withdrawn answers or invented account claims. A KMS system administrator records the evaluation and enables eligible workspaces. Prove both platform-wide and single-workspace stop, including on a hot cache. |

**Primary outcome:** Fraction of visitors requesting help who explicitly confirm an article or cited answer solved the question. Report response rate alongside it; silence is not resolution. For assisted cases, measure median and p90 time to first **human** reply by channel, and reopened threads within seven days. For operations, measure failed/unknown sends, connector downtime and the age of the oldest queued reply. For AI, review cited-answer correctness and incorrect deflections before optimizing cache hit rate. Establish a baseline during the human-only pilot rather than adopting Crisp’s marketing claims as a target.

## 9. Beyond MVP: improvements worth testing

| Priority | Improvement | How to tell whether it helps |
|---|---|---|
| 1 | **Knowledge gap queue:** Show editors repeated no-result searches and agent-marked missing answers. When an editor publishes a fix, link it to the originating topic. | Fewer failed searches and fewer human contacts for that topic after publication. |
| 2 | **Measured wait estimates:** Supplement the MVP away notice with a reply-time range derived from recent staffed hours. | Fewer “anyone there?” follow-ups without increasing abandonment. |
| 3 | **Verified channel handoff:** Let a visitor move a case from the widget to a channel they control using an expiring, single-use claim. Preview what history will move and require consent. | Fewer repeated explanations; track mistaken links as a safety metric. |
| 4 | **Incident-aware answers:** Let a tenant pin a time-limited outage notice to affected articles and the widget, with a status link and expiry owner. | Fewer duplicate contacts during an incident; no expired notices after recovery. |

## 10. Inquiry saved for the founder’s return

Work can proceed on the defaults above. These decisions change pilot eligibility or the promises made to customers:

1. **Who is the first tenant, and what are their top support questions and launch languages?** This determines the seed articles and AI evaluation set. Prepare locale-aware articles; do not promise automatic translation.
2. **Can the tenant operate a container and accept unofficial WhatsApp risk on a designated number?** Default: no production number until its operator signs off. If not, evaluate the official route; never substitute a KMS-hosted Baileys service.
3. **May message bodies be stored in KMS or passed to an AI provider, in which region, and for how long?** Treat inbox storage and AI processing as separate decisions. Default: AI off until approved. A local connector alone does not provide local-only data residency.
4. **Does the pilot need screenshots and a custom help domain on day one?** Payment-support teams may need receipt images to resolve cases. Default: visible unsupported-media handling and a hosted help URL; prioritize secure attachments if the pilot cannot resolve its top cases without them.
5. **Who owns published policy, the human queue and after-hours coverage?** Name an editor and an on-call channel operator before inviting customers. Do not promise a response time until staffing is known.
