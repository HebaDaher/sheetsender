# SheetSender

**A hosted web app that lets small shops send their own consented customers an email or an official WhatsApp Business message, starting from one Excel file per shop.**

Built and maintained by [Heba Daher](https://github.com/HebaDaher) for real shops that keep their customer lists in Excel and need to send follow-ups without copying contacts by hand or risking duplicate or unwanted messages.

## Why it is interesting

| Area | What the project does |
|---|---|
| **Reliability** | Messages are never sent twice. Activation happens exactly once (row lock + unique activation key), and workers claim rows with `FOR UPDATE SKIP LOCKED`. A message whose outcome is unclear becomes `unknown` and is never retried automatically. |
| **Security** | AES-256-GCM encrypted credentials, scrypt password hashes, CSRF tokens, a strict Content-Security-Policy, login lockout and signed webhooks. |
| **Systems from scratch** | No npm dependencies: the PostgreSQL client, SMTP client, MIME builder, Excel/CSV reader and multipart parser are small modules written for this project. |
| **Ethics and compliance** | Only rows marked as consented are eligible. Every message carries a one-click opt-out, and provider rate limits are respected rather than worked around. |
| **Testing** | End-to-end tests run against a real PostgreSQL database, a mock Gmail server (SMTP over TLS) and a mock WhatsApp API. |

### Life of one message

```mermaid
stateDiagram-v2
    [*] --> queued: campaign activated
    queued --> sending: worker claims the row (SKIP LOCKED)
    queued --> skipped: opted out / already received
    sending --> sent: provider accepted
    sending --> unknown: no clear answer (never resent automatically)
    sending --> queued: temporary error (back-off)
    sending --> failed: permanent error
    sent --> delivered: WhatsApp webhook
    delivered --> read: WhatsApp webhook
```

## Using it

➡ **To put it online and use it, follow [SETUP.md](SETUP.md) step by step.**

Upload a file → choose a shop and recipients → choose your verified sender → write or attach the message → preview → activate automatic sending → track progress (queued / sent / delivered / failed), pause or cancel at any time.

> The previous "run on your Mac" version is kept in the git history (commit `9fbec70`).

## How it works

```
Browser (any device) ──HTTPS──► Render (free web service)
                                 src/server.js  pages, sign-in, uploads, webhooks
                                 src/worker.js  sends queued messages (every 10 s while awake
                                                + every minute via cron-job.org /cron/tick)
                                     │
                     ┌───────────────┼───────────────────────────┐
              Supabase Postgres   Gmail API ("Continue    Meta WhatsApp Cloud API
              (all app data)      with Google")             (templates, media, webhooks)
```

- **No dependencies.** Plain Node.js 22 (built-in `crypto`, `tls`, `fetch`, `zlib`). The PostgreSQL client, SMTP client, MIME builder, Excel/CSV reader and multipart parser are small files in `src/`. Nothing to install, nothing to break at deploy time.
- **Accounts are isolated.** Every table carries `user_id` and every query is scoped by it (`routes/util.js → owned()`); other users' IDs return "not found".
- **Senders are yours.** Each account connects its own Gmail addresses with "Continue with Google" (send-only permission; Render's free plan blocks SMTP, so email goes through the Gmail API) and WhatsApp number (checked with Meta). Spreadsheet data is never used as the sender.
- **Consent first.** Only rows whose consent column says yes (`Yes`, `Opted in`, `نعم`, …) are eligible. Invalid emails/phones, duplicates, and opted-out people are skipped and the reason is shown.
- **Opt-out.** Emails carry RFC 8058 one-click unsubscribe headers plus a footer link. WhatsApp campaigns can only use templates with an opt-out (a "Stop promotions" button or STOP text); taps/replies arrive by signed webhook and are added to the account's opt-out list (and confirmed to the person).
- **No duplicate sends.** Activation happens once (row lock + status check + unique activation key); each person is one row per campaign (`UNIQUE(campaign_id, dedupe_key)`); the worker claims rows with `FOR UPDATE SKIP LOCKED` under an advisory lock; a row left in "sending" by a crash becomes "unknown" and is never resent automatically.
- **Provider limits are obeyed, never worked around.** Gmail 500/day (Workspace 2,000), WhatsApp portfolio messaging limit (unique people per moving 24 hours, read from `whatsapp_business_manager_messaging_limit`), throughput/rate errors (130429, 80007, 4) wait for Meta's `estimated_time_to_regain_access` or 4^X back-off, pair-rate 131056 retries only that person, 131049 is not retried, 131050 adds an opt-out, 131048 and spam blocks pause the campaign for review. No random delays.
- **Allowed hours** per account (default 09:00–18:00 Asia/Dubai).
- **Security.** Credentials encrypted with AES-256-GCM (key derived from `APP_SECRET`), scrypt password hashes, HttpOnly/SameSite session cookies, CSRF tokens on every form, strict Content-Security-Policy, login lockout and rate limits, signed unsubscribe links, Meta webhook signature check (`X-Hub-Signature-256`), private media URLs.

## Settings (environment variables)

| Name | Required | Meaning |
|---|---|---|
| `DATABASE_URL` | yes | Supabase **Session pooler** connection string |
| `APP_SECRET` | yes | ≥ 32 random characters; never change it (the app shows a generated one on first start) |
| `SIGNUP_CODE` | recommended | code needed to create an account |
| `PUBLIC_URL` | no | detected from Render's `RENDER_EXTERNAL_URL` |
| `DATABASE_CA_CERT` | no | Supabase CA certificate to fully verify the database TLS certificate |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | for Gmail | Google OAuth client (Web application) with redirect URI `<your link>/oauth/google/callback`; scope `gmail.send` only |
| `GRAPH_API_VERSION` | no | default `v26.0` |

## Files

| Path | Purpose |
|---|---|
| `src/server.js` | HTTP server, routing, CSRF, security headers, setup page |
| `src/routes/` | pages: `public` (sign-in, unsubscribe, webhooks, cron), `shops`, `senders`, `campaigns`, `account`, `media` |
| `src/campaigns.js` | eligibility, preview, personalisation, one-time activation |
| `src/worker.js` | sending loop, limits, hours, error handling |
| `src/providers/gmail.js`, `src/providers/email.js`, `src/smtp.js`, `src/mime.js` | Gmail API sending (and SMTP for other providers) |
| `src/providers/whatsapp.js` | WhatsApp Cloud API (templates, media, errors, webhooks) |
| `src/pg.js`, `src/db.js`, `src/schema.sql` | database client and tables |
| `src/excel.js`, `src/xlsx.js`, `src/contacts.js` | file reading, column guessing, email/phone/consent checks |
| `test/` | end-to-end tests with a real PostgreSQL, a mock Gmail (SMTP over TLS) and a mock WhatsApp API |

## Running the tests (developers)

Needs a local PostgreSQL and a self-signed TLS certificate for the mock mail server:

```bash
TEST_DATABASE_URL="postgres://postgres:PASSWORD@localhost:5432/postgres?sslmode=disable" \
TEST_TLS_KEY=server.key TEST_TLS_CERT=server.crt NODE_EXTRA_CA_CERTS=server.crt npm test
```

## Links

- **Repository:** https://github.com/HebaDaher/sheetsender
- **Setup guide:** https://github.com/HebaDaher/sheetsender/blob/main/SETUP.md
- **Author:** [Heba Daher](https://github.com/HebaDaher) · Computer Science, Canadian University Dubai

## More projects by Heba

- [VERA](https://github.com/HebaDaher/vera-study): graduation project: verifiable, human-confirmed AI-assisted research data analysis (study tool + prototypes)
- [Square POS Sales](https://github.com/HebaDaher/square-pos-showcase): multi-shop sales and expense platform on Square, with live sync, MFA, an audit trail and 200+ tests
- [Meal Planner & Ingredient Checker](https://github.com/HebaDaher/meal-planner): HCI project: allergen and sugar checking for real packaged food, with usability tracking
- [AI Medicine Recommender](https://github.com/HebaDaher/-ai-searching-for-medicine-part2-): Prolog knowledge base + Flask: ranks medicines by how many symptoms they match
- [Independent Set](https://github.com/HebaDaher/independentset): NP-completeness proof and greedy vs brute-force visualizer
- [0/1 Knapsack Visualizer](https://github.com/HebaDaher/01knapsack): animated dynamic-programming table, traceback and greedy counterexample
- [HCI Study Tool](https://github.com/HebaDaher/hci-study): interactive lessons on business-function analysis and screen design
- [File Transfer Application](https://github.com/HebaDaher/file-transfer-application): TCP client/server for uploading, downloading and listing files
- [Configurable FSM in VHDL](https://github.com/raafehmd/BCS-307-Digital-Systems-Project) (team project, BCS 307 Digital Systems): ROM-driven finite-state-machine core with four controllers. I worked on the vending-machine controller and its testbench, the traffic-light testbench and the configuration ROM
- [StreamVault](https://github.com/HebaDaher/StreamVault) (team project, Database course, Spring 2026): streaming and analytics web app with Java Servlets/JSP, MySQL and MongoDB. Original repository by Sara Ammar
