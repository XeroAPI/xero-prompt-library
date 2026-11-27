# Xero API production gotchas (Python, multi-tenant)

Contents:
1. Tier, connection and egress limits
2. Tokens and tenants
3. Rate limits
4. Reads: pagination and change detection
5. Dates, money, tax
6. Idempotency (avoid duplicate writes)
7. Error handling
8. Resource-specific gotchas

---

## 1. Tier, connection and egress limits (commercial, since 2 March 2026)

These decide whether a multi-tenant product is viable at all, so raise them with the user
early. Verify current numbers at https://developer.xero.com/pricing.

- **Starter tier (free) is capped at 5 connected organisations.** Every new app starts
  here. To connect more, the app moves to a paid tier (Core / Plus / Advanced / Enterprise)
  and goes through **App Partner certification**. Certification takes weeks-to-months and
  has technical checkpoints (Sign in with Xero, error handling, rate-limit handling, etc.).
- End users can also only install a limited number of **uncertified** apps per org.
- Tiers meter **data egress** (GB downloaded from Xero per month) with overage charges.
  A poll-everything sync architecture gets expensive fast. Prefer **webhooks** for change
  notification and `If-Modified-Since` / `where` filters for delta reads (section 4).
- **Journals** (`GET /Journals`) and XPM are **premium endpoints** — Advanced tier or above
  plus approval and a security assessment.
- Disconnecting stale connections (`DELETE /connections/{id}`) reduces the connection count
  that drives your tier — build the disconnect path (SKILL.md section 7) and encourage users
  to use it.

## 2. Tokens and tenants

- **Getter/saver are global — keep context per request.** The #1 Python multi-tenant bug:
  never resolve "the current token" from a global/module/session variable. Always go through
  the `ContextVar` set at the start of the request.
- **`offline_access` is mandatory** for a refresh token.
- **Lifetimes:** access token ~30 min; refresh token ~60 days and **rotates on every
  refresh**. Persist the new refresh token each time (the saver does this) or the next
  refresh fails. A refresh token also expires if unused for 60 days — a dormant customer
  will need to reconnect; design the UI for that.
- **One consent can cover several orgs sharing one token set.** Refresh updates **all**
  sibling rows (find them by the previous ciphertext), or siblings hold a dead token.
- **Always pass `tenant_id` explicitly** to every `AccountingApi` call. There is no implicit
  "current org"; the wrong id silently writes to the wrong company's books.
- **Re-fetch connections periodically.** `IdentityApi.get_connections()` changes as users
  add/remove orgs from inside Xero. Re-run on login or on a schedule, not just at callback,
  and reconcile: new connections → new rows; missing connections → mark `needs_reconnect`.
- **Demo Company.** Users can connect Xero's Demo Company, which resets periodically. Fine
  for testing; warn in the UI if it looks like a production connection.

## 3. Rate limits

Per **tenant** (connection): **60 calls/minute**, **5,000 calls/day**. App-wide: an
additional per-minute cap across all tenants, and a **5 concurrent requests** cap.
Multi-tenant apps hit the app-wide caps fast when looping over orgs.

- On **429**, read the `Retry-After` header (seconds) and back off. `xero-python` raises
  `HTTPStatusException`; the header is on `e.headers` / the response.
- Inspect `X-DayLimit-Remaining`, `X-MinLimit-Remaining`, `X-AppMinLimit-Remaining`
  response headers to throttle *before* you're rejected.
- Queue and space calls **per tenant**; a background sync should be a job queue with
  per-tenant concurrency 1, not a `for tenant in tenants:` loop firing simultaneously.
- Batch where the API allows it (create up to ~50–100 invoices per `create_invoices` call)
  rather than one call per record.

## 4. Reads: pagination and change detection

- **Paged endpoints** (Invoices, Contacts, BankTransactions, ManualJournals, …) return
  **100 records per page**. Pass `page=1, 2, …` and stop when a page comes back short.
  Without `page`, some endpoints return everything (slow, huge, egress-heavy) and others
  omit line items — always page.
- **`if_modified_since`** (a `datetime`) is the cheapest delta filter: only records changed
  since your last sync. Store the sync watermark per tenant.
- **`where`** filters are string expressions, e.g.
  `where='Status=="AUTHORISED" AND Date>=DateTime(2026,01,01)'`. Combine with
  `order="UpdatedDateUTC ASC"` for stable paging.
- **Webhooks** (Invoices, Contacts, Subscriptions) notify you of changes without polling.
  They need a public HTTPS endpoint, HMAC signature verification with the webhook key, and
  a fast 200 response (`Intent to receive` handshake). Worth it for any sync product because
  of egress pricing.
- **`summarize_errors=False`** on batch creates returns per-item validation errors instead of
  one opaque failure.

## 5. Dates, money, tax

**Dates.** `xero-python` parses Xero's Microsoft-JSON date form
(`/Date(1518685950940+0000)/`) into `datetime` for you and accepts `datetime`/`date` on the
way in. If you drop to raw REST (e.g. a report endpoint), `datetime.fromisoformat`
**cannot** parse the MS-JSON string — normalise it:

```python
import re
from datetime import datetime, timezone

def normalize_xero_date(v):
    if v is None or isinstance(v, datetime):
        return v
    if isinstance(v, str):
        m = re.search(r"/Date\((-?\d+)([+-]\d{4})?\)/", v)
        if m:
            return datetime.fromtimestamp(int(m.group(1)) / 1000, tz=timezone.utc)
        try:
            return datetime.fromisoformat(v.replace("Z", "+00:00"))
        except ValueError:
            return None
    return None
```

Dates on invoices are **org-local calendar dates** with no timezone; don't shift them by
converting through UTC.

**Money.** The SDK uses `float` for amounts. For exact arithmetic convert deliberately —
`Decimal(str(amount))`, never `Decimal(float)`. Control rounding on writes with `unitdp`
(unit decimal places, up to 4). Every connected org may have a different **base currency**
(`Organisation.base_currency`); multi-currency invoices need `currency_code` and Xero
applies its own `currency_rate` unless you set one.

**Tax is the org's, not yours.** Each connected organisation applies **its own** tax config,
so `amount_due` / `total` may exceed the sum of your line amounts — a 15% GST org turns a
2495 line into 2869.25. The `unit_amount` you posted is still correct; do **not** "fix" the
discrepancy. Set `line_amount_types` (`Exclusive`, `Inclusive`, `NoTax`) deliberately when
you need control, and use each org's own `TaxRates` (`get_tax_rates`) for `tax_type` — the
codes differ by region (NZ `OUTPUT2`, AU `OUTPUT`, UK `OUTPUT2`, US none). **Never
hard-code a tax assumption in multi-tenant**; whatever each org returns is correct for it.

## 6. Idempotency (avoid duplicate writes)

Defend at two layers.

**Layer 1 — app level (cheapest):** don't call Xero twice for the same logical action.
Upsert contacts by email (section 8) and dedup the order on a stable identifier (a DB
unique constraint) so a double-submitted form never reaches Xero twice.

**Layer 2 — Xero idempotency (the safety net):** pass `idempotency_key=...` on the mutating
call. The accounting create/update methods accept it as a keyword argument. Xero caches the
first response and returns it for any repeat with the same key, so a network-timeout retry
can't create a second invoice.

Rules that bite (from Xero's idempotency guide):

- **Only POST/PUT/PATCH** honour the key; ignored on GET.
- **Max 128 characters.** A `uuid.uuid4()` (36 chars) is the sensible default.
- **Keys expire after ~6 minutes.** They protect transient retries, not long-term dedup —
  that's Layer 1's job.
- **Same key + a *different* request → `400` "used with a different request".** A request
  differs if URL, body, or method changes. Persist the key with the record and retry with
  the *identical* request.
- **Errors are cached too.** A keyed request that failed returns the *same cached error* on
  retry with the same key, even after the cause is fixed. To recover, **GET to check whether
  the resource was actually created**; if not, create again with a **new** key.

When a user *re-submits* a previously **failed** order later, mint a **new** key — but first
GET to confirm no invoice was created, so you don't duplicate a silent success.

## 7. Error handling

`xero_python.exceptions`:

- `AccountingBadRequestException` (400) — validation. `e.error_data` (also `e.body`) carries
  Xero's `Elements[].ValidationErrors[].Message`. Show these to the user; they're specific
  ("Account code '200' is not a valid code for this document").
- `HTTPStatusException` — everything else. Branch on `e.status`:
  - **401** — token invalid/expired and refresh failed → `needs_reconnect`.
  - **403** — missing scope or tier restriction (Journals, uncertified limits) → config
    problem, not a retry.
  - **404** with a tenant id you believe is valid → the user removed the connection in Xero.
  - **429** — rate limited, honour `Retry-After`.
  - **5xx** — transient, retry with backoff **and the same idempotency key**.
- Never swallow these into a generic "sync failed" — the distinction between "reconnect",
  "fix your data", and "try later" is exactly what the user needs to see.

## 8. Resource-specific gotchas

- **Contacts are not auto-deduplicated by email.** Posting an invoice with a new contact
  *name* creates a NEW contact every time. Upsert yourself: `get_contacts(where='EmailAddress=="…"')`
  or by `contact_id`, and reuse the id. Contact **names** must be unique per org — a
  duplicate name is a validation error.
- **Invoice status flow:** `DRAFT` → `SUBMITTED` → `AUTHORISED` → `PAID`/`VOIDED`. Only
  `AUTHORISED` invoices are real receivables, appear in reports, and expose an online payment
  URL (`get_online_invoice`). `ACCREC` = sales invoice, `ACCPAY` = bill — getting this wrong
  puts customer sales into payables.
- **Account codes and tracking categories are per org.** Never hard-code `account_code`;
  fetch `get_accounts` for each tenant and let the user map (or default to the org's
  `Sales` account by `Type == "REVENUE"`).
- **Locked periods.** Orgs lock past periods; a write dated inside one returns a validation
  error. Surface it rather than silently redating.
- **Attachments** need `accounting.attachments`, a separate upload call after the parent
  record exists, and are capped at ~25 MB / 10 per record.
- **Payments** need the invoice to be `AUTHORISED` and an account with
  `EnablePaymentsToAccount` true — another per-org setting to check, not assume.
