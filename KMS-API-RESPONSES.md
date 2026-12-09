# KMS backend response contract

**Design only.** The [OpenAPI 3.1 specification](openapi.yaml) is the wire contract. The reference is [Ngonlenin’s Scalar documentation](https://api.ngonlenin.id/docs) and its [published JSON specification](https://api.ngonlenin.id/docs/json): for example, `GET /merchants/` documents `message`, `data`, and `meta.requestId`, while `GET /merchants/{merchantId}/webhooks/events` adds `meta.cursor` with `limit`, `hasNext`, and `nextCursor`. KMS adopts that JSON layout. KMS additionally types error codes and field validation details; these are KMS decisions, not claims about the reference service.

## Read the status first

Every KMS-owned JSON response uses `Content-Type: application/json` and has exactly three top-level fields:

| Field | Contract |
|---|---|
| `message` | Human-readable explanation. Wording can change. Never branch on it or parse it for IDs. |
| `data` | On success: the operation’s typed result. On failure: an object with a stable `code` and, for `VALIDATION_FAILED`, a nonempty `invalidFields` array. No parallel `success`, `error`, or numeric `status` field. |
| `meta` | Always includes `requestId`, the same value as the `X-Request-Id` header. A support agent can use it to find redacted logs. Cursor collections also include `cursor`; some endpoints include snapshot or publication version metadata. |

**201 Created — create an inbox**

```json
{"message":"Inbox created.","data":{"inboxId":"inb_support","name":"Customer support"},"meta":{"requestId":"req_create_01"}}
```

**200 OK — list inboxes, final page**

```json
{"message":"Inboxes retrieved.","data":[{"inboxId":"inb_support","name":"Customer support"}],"meta":{"requestId":"req_list_01","cursor":{"limit":25,"hasNext":false,"nextCursor":null}}}
```

An empty collection is `200` with `data: []`, not `404` or `204`. Supply `nextCursor` unchanged as the next request’s `cursor` only when `hasNext` is true; keep the same tenant, filters and sort. `limit` is the effective page size, not a count or total. Thread timelines are **sequence-based**, not cursor lists: their typed `data` retains `items`, `nextAfterSequence`, `hasMore`, and the snapshot `eventCursor`. A page nested inside another resource stays in that resource. Neither type of KMS cursor is a Centrifugo offset.

**409 Conflict — concurrent agent claim**

```json
{"message":"Another agent already claimed this conversation.","data":{"code":"CONVERSATION_VERSION_CONFLICT"},"meta":{"requestId":"req_claim_01"}}
```

Refetch the authorized conversation; do not silently reassign it. The claim operation also documents its current-version and optional assignee response headers.

**422 Unprocessable Content — invalid inbox name**

```json
{"message":"One or more fields are invalid.","data":{"code":"VALIDATION_FAILED","invalidFields":[{"name":"name","reason":"Must not be empty."}]},"meta":{"requestId":"req_invalid_01"}}
```

## Status and client behavior

| Status | Meaning / client action |
|---|---|
| `200`, `201` | Read `data`; `201` means a resource was created. |
| `202` | A command or job was durably accepted. **Not evidence that a provider delivered a message.** Follow the operation’s receipt or job state. |
| `204` | Success with zero body bytes. Do not call the JSON decoder. The correlation header is still available. |
| `400`, `422` | Malformed request vs. valid syntax with invalid fields or domain input. Correct the input before retrying. |
| `401`, `403`, `404` | Reauthenticate if needed; otherwise respect denied access or absence. A scoped `404` must not confirm another tenant’s resource exists. |
| `409`, `410` | Refresh conflicting state or discard an expired resource/token. Do not blindly repeat a write. |
| `429`, `500`, `503` | Back off; honor `Retry-After` in seconds when present. Retry writes only under their documented idempotency contract. `unknown` provider delivery requires reconciliation, not an automatic resend. |

Codes are stable machine identifiers, not translations. Handle unknown codes using the HTTP status and retain `meta.requestId` for support. Reject responses that lack the expected representation instead of treating them as empty data. Clients must not log bearer tokens or raw customer messages.

## Boundaries that must not be wrapped

- OAuth redirects keep their redirect status and `Location`. Meta webhook verification returns its required plain-text challenge. Provider-defined acknowledgements and `204` responses are not JSON envelopes. Incoming signed callback bodies stay byte-for-byte intact for validation.
- **Centrifugo token issuance is ordinary KMS JSON**: `POST /v1/tenants/{tenantId}/realtime/token` or `POST /v1/widget/realtime/token` returns a `data` object with `url`, `token`, `channel`, and `expiresAt`, marked `no-store`. The browser supplies its existing staff or visitor credential to KMS; it does not choose a channel or receive publish privileges.
- **Centrifugo publications are not HTTP responses.** They carry the appropriate inbox/visitor invalidation event, not `message/data/meta`. HTTP writes and read acknowledgements still go to Fuego. After a reconnect, subscribe and refetch the authorized snapshot. Keep the mounted SolidJS view while refreshing; clear private content immediately on identity or tenant changes.
