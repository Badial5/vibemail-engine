# VibeMail Engine — Contract

> The single source of truth for what the VibeMail Engine does and when it is done.
> If code and this contract disagree, the code is wrong or the contract is amended first.

VibeMail Engine is a data-liberation backend: it connects a user's Gmail account via OAuth 2.0, copies their mail into Supabase, keeps it in sync through Gmail Pub/Sub push notifications, and exposes a REST API for reading, sending, and marking mail as read.

**Stack:** Node.js 24 · TypeScript (strict) · Vercel Functions (one file per route under `api/`) · `googleapis` · `@supabase/supabase-js` v2 · Jest + ts-jest.

---

## Contents

1. [Acceptance criteria](#1-acceptance-criteria)
2. [Two-session sequencing rule](#2-two-session-sequencing-rule)
3. [Data model: Message](#3-data-model-message)
4. [Shared API conventions](#4-shared-api-conventions)
5. [Endpoint contracts](#5-endpoint-contracts)
   - [5.1 OAuth callback](#51-oauth-callback--get-apiv1authgooglecallback)
   - [5.2 Message list](#52-message-list--get-apiv1messages)
   - [5.3 Message send](#53-message-send--post-apiv1messages)
   - [5.4 Mark as read](#54-mark-as-read--patch-apiv1messagesid)

---

## 1. Acceptance criteria

The project is **complete** when every criterion below is true at the same time.

### Endpoints

| # | Criterion | Verified by |
|---|---|---|
| AC-1 | `GET /api/v1/auth/google/callback` exchanges the Google code for tokens, stores them encrypted, upserts the user, and redirects to `FRONTEND_URL/auth/callback?token=<jwt>` | Jest + one manual OAuth run |
| AC-2 | On failure the callback redirects to `FRONTEND_URL/auth/callback?error=<CODE>` using only the codes in §5.1 | Jest |
| AC-3 | `GET /api/v1/messages` returns the user's messages from Supabase, newest first, with a working keyset `nextCursor` (no duplicates or gaps across pages when new mail arrives mid-pagination) | Jest |
| AC-4 | `POST /api/v1/messages` sends via Gmail `messages.send`, supports replies in-thread, and returns the sent message as stored in Supabase | Jest |
| AC-5 | `PATCH /api/v1/messages/:id` changes the `UNREAD` label in Gmail, then updates `isRead` in Supabase; repeating the same request returns 200 with no Gmail call | Jest |
| AC-6 | Every error listed in §4.3 and §5 returns the documented HTTP status and `{ error: { code, message, details? } }` body — no bare strings, no HTML | Jest |

### Sync

| # | Criterion | Verified by |
|---|---|---|
| AC-7 | After a user's first successful OAuth, their most recent 100 messages are imported into Supabase and a Gmail `users.watch` is registered on `GOOGLE_PUBSUB_TOPIC` | Jest + manual |
| AC-8 | `POST /api/webhook/gmail` accepts Pub/Sub pushes, rejects any request without the correct `GOOGLE_PUBSUB_VERIFICATION_TOKEN`, and applies the `history.list` delta since the stored `historyId` (added, deleted, and label-changed messages) | Jest |
| AC-9 | Nothing polls Gmail for new mail. Ingestion after the initial import is driven only by the webhook | Code review |

### Quality and security

| # | Criterion | Verified by |
|---|---|---|
| AC-10 | `npm test` exits 0 with zero failures and zero skipped tests | Local + CI |
| AC-11 | `npx tsc --noEmit` exits 0 under `"strict": true`, and no `any` type appears in `src/` or `api/` | Local + CI |
| AC-12 | No secret is in source control; every credential comes from an environment variable listed in `.env.example` | Code review |
| AC-13 | Google access and refresh tokens are stored AES-256-GCM encrypted (`ENCRYPTION_KEY`) and never appear in logs, responses, or redirect URLs | Jest + code review |
| AC-14 | The Supabase migration is idempotent: running it twice on the same database gives no error and loses no data | Manual |

---

## 2. Two-session sequencing rule

The build runs as two sessions on two branches with non-overlapping ownership.

| Session | Branch | Owns | Never touches |
|---|---|---|---|
| **1 — Server logic** | `main` | `src/`, `api/`, `tests/` | `supabase/migrations/` |
| **2 — Schema** | `schema` | `supabase/migrations/` | `src/`, `api/`, `tests/` |

### The rule

**Server logic ships and its tests pass before the schema is reviewed or merged.**

1. Session 1 builds every endpoint and the sync layer against §3 and §5. Tests mock Gmail and Supabase, so they need no real database.
2. Session 2 may *write* the migration SQL in parallel on `schema`, but it **must not be applied to any database** (local, staging, or production) and **no schema PR may be opened for review** yet.
3. **Gate.** On `main`, both commands exit 0:
   - `npm test` — zero failures, zero skips
   - `npx tsc --noEmit` — zero type errors
4. Only after the gate passes: open the `schema` PR, review it for correctness against §3, idempotency (AC-14), and index coverage (at least `(user_id, internal_date DESC, id DESC)` for list pagination and `(user_id, gmail_id)` unique).
5. Merge `schema` → apply the migration → re-run the suite against the real Supabase project.

If a later change to `main` breaks the gate, schema work pauses until it is green again.

---

## 3. Data model: Message

One row per Gmail message per user, in the Supabase table `messages`. API responses use the camelCase names; the database uses the snake_case column shown.

All Gmail fields come from a single call: `users.messages.get({ id, format: 'full' })`.

### 3.1 Fields

| Field (API) | Column | TypeScript type | Postgres type | Source |
|---|---|---|---|---|
| `id` | `id` | `string` | `uuid PK default gen_random_uuid()` | Supabase-generated |
| `userId` | `user_id` | `string` | `uuid NOT NULL → users.id` | JWT `sub` / OAuth user |
| `gmailId` | `gmail_id` | `string` | `text NOT NULL` | `message.id` |
| `threadId` | `thread_id` | `string` | `text NOT NULL` | `message.threadId` |
| `historyId` | `history_id` | `string` | `text NOT NULL` | `message.historyId` |
| `labelIds` | `label_ids` | `string[]` | `text[] NOT NULL default '{}'` | `message.labelIds` (missing → `[]`) |
| `rfcMessageId` | `rfc_message_id` | `string \| null` | `text` | header `Message-ID` |
| `from` | `from_address` | `string` | `text NOT NULL default ''` | header `From`, e.g. `"Ada <ada@example.com>"` |
| `to` | `to_addresses` | `string[]` | `text[] NOT NULL default '{}'` | header `To`, split on top-level commas |
| `cc` | `cc_addresses` | `string[]` | `text[] NOT NULL default '{}'` | header `Cc`, split on top-level commas |
| `subject` | `subject` | `string` | `text NOT NULL default ''` | header `Subject` |
| `date` | `date_header` | `string \| null` | `text` | header `Date` (raw RFC 2822 string, display only) |
| `internalDate` | `internal_date` | `string` (ISO 8601) | `timestamptz NOT NULL` | `message.internalDate` (epoch ms string → timestamp) |
| `snippet` | `snippet` | `string` | `text NOT NULL default ''` | `message.snippet` |
| `bodyText` | `body_text` | `string \| null` | `text` | first `text/plain` part, base64url-decoded |
| `bodyHtml` | `body_html` | `string \| null` | `text` | first `text/html` part, base64url-decoded |
| `isRead` | `is_read` | `boolean` | `boolean NOT NULL` | derived: `!labelIds.includes('UNREAD')` |
| `isStarred` | `is_starred` | `boolean` | `boolean NOT NULL` | derived: `labelIds.includes('STARRED')` |
| `status` | `status` | `MessageStatus` | `text NOT NULL` + check constraint | derived from `labelIds`, see §3.3 |
| `createdAt` | `created_at` | `string` (ISO 8601) | `timestamptz NOT NULL default now()` | Supabase |
| `updatedAt` | `updated_at` | `string` (ISO 8601) | `timestamptz NOT NULL default now()` | Supabase (update trigger) |

Constraint: `UNIQUE (user_id, gmail_id)` — sync and send upsert on this key.

```typescript
type MessageStatus = 'inbox' | 'sent' | 'archived' | 'trash';

interface Message {
  id: string;
  userId: string;
  gmailId: string;
  threadId: string;
  historyId: string;
  labelIds: string[];
  rfcMessageId: string | null;
  from: string;
  to: string[];
  cc: string[];
  subject: string;
  date: string | null;
  internalDate: string;
  snippet: string;
  bodyText: string | null;
  bodyHtml: string | null;
  isRead: boolean;
  isStarred: boolean;
  status: MessageStatus;
  createdAt: string;
  updatedAt: string;
}
```

### 3.2 Extraction rules

- **Headers** are read from `message.payload.headers[]`, matched by `name` **case-insensitively**. A missing header produces the column default (`''`, `[]`, or `null`).
- **Bodies:** walk `message.payload` depth-first, including nested `multipart/*` parts. Take the first part whose `mimeType` is `text/plain` (→ `bodyText`) and the first `text/html` (→ `bodyHtml`). Decode `part.body.data` as base64url to UTF-8. For a single-part message (no `parts`), use `message.payload.body.data` and assign by `payload.mimeType`. Parts that only have `body.attachmentId` are attachments and are ignored.
- **Derived fields** (`isRead`, `isStarred`, `status`) are recomputed from `labelIds` on **every** write. They are never stored independently and never accepted from a client.
- **Drafts** (messages with the `DRAFT` label) are not stored in this version.

### 3.3 Status derivation

Evaluate in order; the first match wins.

| Priority | Condition on `labelIds` | `status` |
|---|---|---|
| 1 | includes `TRASH` | `trash` |
| 2 | includes `INBOX` | `inbox` |
| 3 | includes `SENT` | `sent` |
| 4 | otherwise | `archived` |

`INBOX` outranks `SENT` so that a message you send to yourself shows in the inbox.

---

## 4. Shared API conventions

### 4.1 Basics

- Base path: `/api/v1`. Each route is one Vercel Function under `api/v1/`.
- JSON in, JSON out (`Content-Type: application/json`), except the OAuth callback, which only redirects.
- Every endpoint except the OAuth callback requires `Authorization: Bearer <jwt>`.
- A user can only ever see or change their own rows; every query filters by `user_id = jwt.sub`.

### 4.2 JWT

Issued by the OAuth callback. HS256, signed with `JWT_SECRET`, valid for 7 days.

```typescript
interface JwtPayload {
  sub: string;    // users.id (uuid)
  email: string;  // Google account email
  iat: number;
  exp: number;    // iat + 7 days
}
```

### 4.3 Error envelope and shared errors

Every non-2xx JSON response has exactly this shape:

```typescript
interface ErrorResponse {
  error: {
    code: string;      // SCREAMING_SNAKE_CASE, from the tables in this contract
    message: string;   // human-readable; never contains tokens or secrets
    details?: unknown; // optional structured context, e.g. field errors
  };
}
```

These apply to **every authenticated endpoint** (§5.2–§5.4) in addition to the endpoint's own errors:

| HTTP | `code` | When |
|---|---|---|
| 401 | `UNAUTHORIZED` | `Authorization` header missing, malformed, expired, or bad signature |
| 401 | `GMAIL_REAUTH_REQUIRED` | Google refresh token is revoked or invalid (`invalid_grant`); the user must sign in again |
| 405 | `METHOD_NOT_ALLOWED` | HTTP method not supported by the route |
| 429 | `GMAIL_RATE_LIMITED` | Gmail API returned 429 (or 403 `rateLimitExceeded`). `details: { retryAfterSeconds?: number }` |
| 500 | `INTERNAL_ERROR` | Unexpected server or Supabase error |
| 502 | `GMAIL_UNAVAILABLE` | Gmail API returned 5xx, or did not respond within 10 s |

---

## 5. Endpoint contracts

### 5.1 OAuth callback — `GET /api/v1/auth/google/callback`

Google redirects the user's browser here after consent. The handler exchanges the code, saves encrypted tokens, upserts the user, starts the initial import and Gmail watch (AC-7), and redirects to the frontend. It never returns JSON.

The consent URL that leads here must be generated with `access_type: 'offline'`, `prompt: 'consent'`, scope `https://www.googleapis.com/auth/gmail.modify` plus `openid email`, and a `state` value the callback can verify.

#### Request

```
GET /api/v1/auth/google/callback?code=<string>&state=<string>
Auth: none

Query
  code    string   required on success   Authorization code from Google
  state   string   required              CSRF value issued when the consent URL was generated
  error   string   present on denial     Google sends "access_denied" when the user clicks Deny
```

#### Success — `302 Found`

```
Location: ${FRONTEND_URL}/auth/callback?token=<jwt>
```

The JWT is the only thing in the URL. Google tokens never leave the server.

#### Errors — `302 Found` to the frontend

Every failure redirects to `${FRONTEND_URL}/auth/callback?error=<CODE>`. No token is issued.

| `error=` | When |
|---|---|
| `OAUTH_DENIED` | Google sent `error=access_denied` |
| `MISSING_CODE` | No `code` and no `error` in the query |
| `INVALID_STATE` | `state` missing or does not match |
| `SCOPE_MISSING` | The granted scopes do not include `gmail.modify` |
| `NO_REFRESH_TOKEN` | Google returned no refresh token (offline access not granted) |
| `TOKEN_EXCHANGE_FAILED` | Google's token endpoint rejected the code |
| `GMAIL_UNAVAILABLE` | Google did not respond within 10 s, or returned 5xx |
| `INTERNAL_ERROR` | Supabase write or any other unexpected failure |

A failure of the initial import or watch registration does **not** fail the login; it is logged and retried on the next login.

---

### 5.2 Message list — `GET /api/v1/messages`

Returns a page of the user's messages from Supabase, newest first.

#### Request

```
GET /api/v1/messages?limit=20&cursor=<string>&status=inbox
Auth: Bearer <jwt>

Query
  limit    integer   optional   1–100, default 20
  cursor   string    optional   nextCursor from the previous page
  status   string    optional   inbox | sent | archived | trash. Omitted = all statuses
```

Ordering is `internal_date DESC, id DESC`. The cursor is an opaque base64url string encoding the last row's `(internalDate, id)`; the next page returns rows strictly after it in that ordering. Clients must not parse or build cursors.

#### Success — `200 OK`

```typescript
interface MessageListResponse {
  messages: Message[];       // at most `limit` items
  nextCursor: string | null; // null when there are no more rows
}
```

An empty mailbox returns `{ "messages": [], "nextCursor": null }`, not an error.

#### Errors

| HTTP | `code` | When |
|---|---|---|
| 400 | `INVALID_LIMIT` | `limit` is not an integer in 1–100 |
| 400 | `INVALID_CURSOR` | `cursor` cannot be decoded |
| 400 | `INVALID_STATUS` | `status` is not one of the four values |

Plus the shared errors in §4.3 (this endpoint makes no Gmail call, so in practice `UNAUTHORIZED`, `METHOD_NOT_ALLOWED`, `INTERNAL_ERROR`).

---

### 5.3 Message send — `POST /api/v1/messages`

Builds an RFC 2822 message, sends it with Gmail `users.messages.send`, fetches the sent message with `messages.get(format: 'full')`, upserts it into Supabase, and returns it.

#### Request

```
POST /api/v1/messages
Auth: Bearer <jwt>
Content-Type: application/json
```

```typescript
interface SendMessageRequest {
  to: string | string[];   // required; 1–20 addresses
  subject: string;         // required; may be "" only when replying
  body: string;            // required; non-empty
  isHtml?: boolean;        // default false. true → sent as text/html
  replyToId?: string;      // optional; Message.id (uuid) of the message being answered
}
```

When `replyToId` is given, the server loads that message (it must belong to the user), sends in its `threadId`, sets `In-Reply-To` and `References` to its `rfcMessageId`, and defaults an empty `subject` to `"Re: <original subject>"`.

#### Success — `201 Created`

```typescript
interface SendMessageResponse {
  message: Message; // status will be "sent" (or "inbox" if sent to self)
}
```

#### Errors

| HTTP | `code` | When |
|---|---|---|
| 400 | `INVALID_BODY` | Body is not valid JSON or not an object |
| 400 | `VALIDATION_FAILED` | A required field is missing or the wrong type, or `to` has 0 or > 20 entries. `details: { field: string; reason: string }[]` |
| 400 | `INVALID_RECIPIENT` | An address in `to` is not a valid email. `details: { invalid: string[] }` |
| 404 | `REPLY_TARGET_NOT_FOUND` | `replyToId` does not match a message owned by the user |
| 502 | `GMAIL_SEND_FAILED` | Gmail `messages.send` returned a non-429 4xx |

Plus the shared errors in §4.3. If the send succeeds but the Supabase upsert fails, the response is `500 INTERNAL_ERROR` with `details: { gmailId }`. The mail is already sent and the webhook will store it later, so the client must not retry the send.

---

### 5.4 Mark as read — `PATCH /api/v1/messages/:id`

Marks one message read or unread. Gmail is changed first, then Supabase is updated from the labels Gmail returns.

#### Request

```
PATCH /api/v1/messages/:id
Auth: Bearer <jwt>
Content-Type: application/json

Path
  id   string   required   Message.id (uuid)
```

```typescript
interface MarkReadRequest {
  read: boolean; // true → remove UNREAD label; false → add UNREAD label
}
```

Unknown body fields are rejected, so later fields (for example `starred`) can be added without silent misuse.

#### Behaviour

1. Load the row for `(id, user_id)`. Not found → `404`.
2. If `isRead` already equals `read`, return `200` with the current row and make **no** Gmail call.
3. Otherwise call `users.messages.modify` with `removeLabelIds: ['UNREAD']` or `addLabelIds: ['UNREAD']`.
4. Write the returned `labelIds` to Supabase and recompute `isRead`, `isStarred`, `status`.

#### Success — `200 OK`

```typescript
interface MarkReadResponse {
  message: Message; // full updated row
}
```

#### Errors

| HTTP | `code` | When |
|---|---|---|
| 400 | `INVALID_ID` | `:id` is not a uuid |
| 400 | `INVALID_BODY` | Body is not JSON, `read` is missing or not a boolean, or unknown fields are present |
| 404 | `MESSAGE_NOT_FOUND` | No message with `:id` for this user |
| 404 | `GMAIL_MESSAGE_GONE` | Gmail returned 404 (message deleted in Gmail). The Supabase row is deleted |
| 502 | `GMAIL_MODIFY_FAILED` | Gmail `messages.modify` returned another non-429 4xx |

Plus the shared errors in §4.3.

---

*Created 2026-12-01.*
