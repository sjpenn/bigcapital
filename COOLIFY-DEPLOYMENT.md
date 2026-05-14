# Bigcapital on Coolify — Deployment Plan (GEDS IO)

**Target:** Self-hosted Bigcapital (open-source accounting) for the GEDS IO brand
**Hosting:** Coolify at `https://coolify.eudaven.com`, Docker Compose deployment
**Public URL (placeholder):** `https://accounting.gedsio.com`
**Source of truth:** `docker-compose.prod.yml` in this repo (commit `52c97f1`, `main`)

---

## 1. The end goal (what "done" looks like)

The GEDS IO team opens `https://accounting.gedsio.com`, logs in over HTTPS, and does the
books. Anyone with a `@gedsio.com` email can create their own login. The GEDS IO legal entity
keeps one set of books, and each of the 4-5 DBA trade names can be reported on separately *or*
rolled up into the group total. The data survives restarts and is backed up nightly. Nobody
touches the server by hand to keep it running — Coolify does that.

Everything below is reasoned **backward from that sentence**, because that's how you like to
plan: start at the finish line, then work out what must already be true for each step.

---

## 2. Two domain models

You like to model the domain before touching tools, so here are the two models that matter —
one for the **accounting** (how GEDS IO maps onto Bigcapital's concepts) and one for the
**infrastructure** (how the containers fit together).

### 2a. The accounting model — GEDS IO + its DBAs

You confirmed the 4-5 entities are **DBAs ("doing business as") under the single GEDS IO legal
entity** — one legal entity, one tax filing — and that you want **per-entity reporting day-to-day
plus an occasional group roll-up**.

That answer changes the design, and for the better. Here's the picture:

> Think of GEDS IO's accounting as **one big ledger book**. There's one legal entity, so there's
> one book. The DBAs are not separate books — they're **colored tab dividers inside that same
> book**. You can read just the blue tab (one DBA) or flip through the whole book (the GEDS IO
> group total). Because it's all one book, the "consolidated" view isn't a report you assemble
> by hand — it's simply the book with no tab filter applied.

Bigcapital calls those tab dividers **Branches**. I checked the actual source in this repo to
confirm it's real and not wishful thinking:

- There's a first-class `Branches` module (`packages/server/src/modules/Branches`), and it's a
  toggleable feature (`Features.BRANCHES`).
- A Branch is a dimension on essentially **every transaction type** — sales invoices, estimates,
  receipts, credit notes, payments received, bills, vendor credits, payments made, expenses,
  manual journals, cashflow, and inventory adjustments.
- **Financial statements filter by branch** — 25 report files reference branch filtering, including
  P&L, Balance Sheet, Cash Flow, General Ledger, and AP/AR Aging.

**So the recommended model is:**

| GEDS IO concept | Bigcapital concept |
|---|---|
| GEDS IO (the legal entity) | **One organization** — one chart of accounts, one tax filing, one tenant database |
| Each of the 4-5 DBA trade names | **One Branch** each |
| "Shared / head office" costs not tied to one DBA | A dedicated **"GEDS IO (Shared)"** branch, so every transaction has a home |
| Day-to-day per-DBA reporting | Run any financial statement **filtered to that branch** |
| The group roll-up / consolidation | Run the same statement **with no branch filter** — it's automatic, because it's one ledger |

This satisfies your "both, mostly per-entity" need natively: per-DBA is a filter, the group view
is the unfiltered report. No spreadsheet consolidation required.

**The alternative, and why I'm *not* recommending it.** Bigcapital is multi-tenant, so you *could*
make each DBA its own separate organization (its own isolated database). That's like 5 separate
ledger books in 5 locked drawers — and Bigcapital can't add them together for you, so the group
view would mean exporting and tallying by hand. That setup is the right call *only* when the
entities are genuinely separate legal/tax entities. Yours are DBAs under one legal entity, so
separate organizations would actually misrepresent your legal structure and create busywork.

Two honest caveats: (1) during the trial run, sanity-check that Branch filtering covers your
specific workflows before you load real data; (2) if a DBA is ever spun off into its own legal
entity later, *that* one would graduate into its own organization — a future migration, not a
problem now.

### 2b. The infrastructure model — Bigcapital as a small town

Each container is one building. They only talk to each other on private streets.

| Building (container) | Real name | What it does | Image source |
|---|---|---|---|
| **The front gate** | `proxy` | An Envoy reverse proxy. Every visitor arrives here. Anything starting with `/api` is sent to the back office; everything else goes to the lobby. | `envoyproxy/envoy:v1.30-latest` (pulled) |
| **The lobby** | `webapp` | The React app — the screens people click. | `bigcapitalhq/webapp:latest` (pulled) |
| **The back office** | `server` | The Node.js API — does the actual accounting work. Listens on port `3000`. | `bigcapitalhq/server:latest` (pulled) |
| **The filing cabinets** | `mysql` | MariaDB 10.2. Holds one "master" cabinet (the *system* DB) plus **one cabinet per organization** (the *tenant* DB). For GEDS IO that's one tenant DB. | Built from `docker/mariadb` |
| **The sticky-note board** | `redis` | Redis 6.2 — fast short-term memory for background jobs and queues. | Built from `docker/redis` |
| **The print shop** | `gotenberg` | Turns invoices and reports into PDFs. | `gotenberg/gotenberg:7` (pulled) |
| **The setup crew** | `database_migration` | Runs **once** on first deploy: waits for the cabinets, builds all the drawers (runs DB migrations), then leaves. It's *supposed* to exit — that's not a crash. | Built from `docker/migration/Dockerfile` |

Coolify adds two things outside the town walls: **Traefik** (its own reverse proxy — the off-ramp
from the public internet, and the guard that issues the HTTPS certificate), and the **private
bridge network** it builds automatically. The full path of a request:

```
Browser → (internet) → Coolify Traefik [HTTPS ends here] → Envoy proxy:80
        → /api/* → server:3000
        → /*    → webapp:80
```

---

## 3. Working backward — the dependency chain

Reading bottom-to-top is the build order. Reading top-to-bottom is "why".

```
GEDS IO uses the app at https://accounting.gedsio.com, books segmented by branch
  ⌐ first login done, "Branches" feature on, one branch per DBA created
    ⌐ Traefik terminates SSL and routes the domain to the Envoy proxy container
      ⌐ Coolify knows which service+port owns that domain  (domain set on `proxy`, port 80)
        ⌐ the stack is healthy: migration ran, server can reach mysql + redis
          ⌐ env vars are correct (DB creds, JWT secret, BASE_URL, signup domain, mail)
            ⌐ the compose file is Coolify-compatible (no host ports, no custom network)
              ⌐ Coolify project + GEDS IO fork as Git source + Docker Compose build pack
                ⌐ DNS A record for accounting.gedsio.com → the coolify.eudaven.com server IP
                  ⌐ Coolify server is up with enough RAM/CPU (≈4 GB / 2 vCPU)
```

---

## 4. The five decisions that make or break the Coolify deploy

The repo's `docker-compose.prod.yml` is written for a **bare Docker host**, not for Coolify.
Four small conflicts, one choice.

**Decision 1 — Don't let Envoy grab ports 80/443.**
The `proxy` service publishes `80:80` and `443:443` to the host. On a Coolify box, Traefik
already owns those ports. Fix: **remove the `ports:` block from `proxy`** and set the domain on
the `proxy` service inside Coolify instead. Coolify's Traefik routes `accounting.gedsio.com` to
the Envoy container's internal port `80` and handles HTTPS.

**Decision 2 — Delete the custom network.**
The compose file defines `networks: bigcapital_network`. Coolify auto-creates an isolated
network per stack and attaches Traefik to it; a hand-defined network causes intermittent
"site unreachable over HTTPS" outages. Fix: **remove the top-level `networks:` block and every
`networks:` line inside each service.** Services still reach each other by name.

**Decision 3 — Keep Envoy as the internal router.**
We *could* drop Envoy and have Coolify route `/api` and `/` separately, but the split logic lives
in `docker/envoy/envoy.yaml` and the app expects it. Envoy stays; we just stop it publishing
host ports (Decision 1).

**Decision 4 — Set env vars in Coolify, not in a committed `.env`.**
Secrets (`JWT_SECRET`, DB passwords, the Google Workspace mail password) go in Coolify's
Environment Variables UI for this resource. Never commit them. Section 6 lists exactly what to set.

**Decision 5 — Deploy from a GEDS IO fork (your choice).**
Fork `bigcapitalhq/bigcapital` into a GEDS IO GitHub org and point Coolify at the **fork**, not
upstream. This gives you three things: you control *when* upstream changes land (so an upgrade
is never a surprise), you have a home for your `docker-compose.coolify.yml` without touching
upstream files, and you can `git pull upstream main` deliberately when you *want* updates. The
local clone in this workspace is for reading and planning only — `git status` works, but git's
lock-file behavior on the workspace filesystem is flaky, so do real git work from a normal clone
elsewhere.

*Fork workflow:* fork on GitHub → clone your fork locally → add upstream as a remote
(`git remote add upstream https://github.com/bigcapitalhq/bigcapital.git`) → commit
`docker-compose.coolify.yml` (from Section 5) to your fork's `main` → point Coolify at it.
To take updates later: `git fetch upstream && git merge upstream/main`, then redeploy.

---

## 5. The Coolify-adapted compose file

This is `docker-compose.prod.yml` with Decisions 1-3 applied. Commit it to your fork as
`docker-compose.coolify.yml` so the upstream file stays untouched and `git pull` stays clean.

Changes from upstream, and nothing else: removed the `ports:` block from `proxy`; removed every
`networks:` line and the top-level `networks:` block; left `volumes:` exactly as-is so data
persists.

```yaml
version: '3.3'

services:
  proxy:
    image: envoyproxy/envoy:v1.30-latest
    depends_on:
      - server
      - webapp
    # NO ports: block — Coolify's Traefik publishes this. Set the GEDS IO
    # domain on THIS service (container port 80) in the Coolify UI.
    tty: true
    volumes:
      - ./docker/envoy/envoy.yaml:/etc/envoy/envoy.yaml
    restart: on-failure

  webapp:
    container_name: bigcapital-webapp
    image: bigcapitalhq/webapp:latest
    restart: on-failure

  server:
    container_name: bigcapital-server
    image: bigcapitalhq/server:latest
    expose:
      - '3000'
    depends_on:
      - mysql
      - redis
    restart: on-failure
    environment:
      # Mail (Google Workspace SMTP — see Section 6)
      - MAIL_HOST=${MAIL_HOST}
      - MAIL_USERNAME=${MAIL_USERNAME}
      - MAIL_PASSWORD=${MAIL_PASSWORD}
      - MAIL_PORT=${MAIL_PORT}
      - MAIL_SECURE=${MAIL_SECURE}
      - MAIL_FROM_NAME=${MAIL_FROM_NAME}
      - MAIL_FROM_ADDRESS=${MAIL_FROM_ADDRESS}
      # Database
      - DB_HOST=mysql
      - DB_USER=${DB_USER}
      - DB_PASSWORD=${DB_PASSWORD}
      - DB_CHARSET=${DB_CHARSET}
      - SYSTEM_DB_NAME=${SYSTEM_DB_NAME}
      # Redis
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - QUEUE_HOST=redis
      - QUEUE_PORT=6379
      # Tenants
      - TENANT_DB_NAME_PERFIX=${TENANT_DB_NAME_PERFIX}
      # Auth + app
      - JWT_SECRET=${JWT_SECRET}
      - BASE_URL=${BASE_URL}
      # Sign-up restrictions
      - SIGNUP_DISABLED=${SIGNUP_DISABLED}
      - SIGNUP_ALLOWED_DOMAINS=${SIGNUP_ALLOWED_DOMAINS}
      - SIGNUP_ALLOWED_EMAILS=${SIGNUP_ALLOWED_EMAILS}
      - SIGNUP_EMAIL_CONFIRMATION=${SIGNUP_EMAIL_CONFIRMATION}
      # PDF generator
      - GOTENBERG_URL=${GOTENBERG_URL}
      - GOTENBERG_DOCS_URL=${GOTENBERG_DOCS_URL}
      # Exchange rate (optional)
      - EXCHANGE_RATE_SERVICE=${EXCHANGE_RATE_SERVICE}
      - OPEN_EXCHANGE_RATE_APP_ID=${OPEN_EXCHANGE_RATE_APP_ID}
      # Bank sync / payments — leave blank for internal use
      - BANK_FEED_ENABLED=${BANK_FEED_ENABLED}

  database_migration:
    container_name: bigcapital-database-migration
    build:
      context: ./
      dockerfile: docker/migration/Dockerfile
    environment:
      - DB_HOST=mysql
      - DB_USER=${DB_USER}
      - DB_PASSWORD=${DB_PASSWORD}
      - DB_CHARSET=${DB_CHARSET}
      - SYSTEM_DB_NAME=${SYSTEM_DB_NAME}
      - TENANT_DB_NAME_PERFIX=${TENANT_DB_NAME_PERFIX}
    depends_on:
      - mysql

  mysql:
    container_name: bigcapital-mysql
    restart: on-failure
    build:
      context: ./docker/mariadb
    environment:
      - MYSQL_DATABASE=${SYSTEM_DB_NAME}
      - MYSQL_USER=${DB_USER}
      - MYSQL_PASSWORD=${DB_PASSWORD}
      - MYSQL_ROOT_PASSWORD=${DB_ROOT_PASSWORD}
    volumes:
      - mysql:/var/lib/mysql
    expose:
      - '3306'

  redis:
    container_name: bigcapital-redis
    restart: on-failure
    build:
      context: ./docker/redis
    expose:
      - '6379'
    volumes:
      - redis:/data

  gotenberg:
    image: gotenberg/gotenberg:7
    expose:
      - '9000'

volumes:
  mysql:
    name: bigcapital_prod_mysql
    driver: local
  redis:
    name: bigcapital_prod_redis
    driver: local
```

Two upstream bugs are left **fixed** in the version above, because both are real and silent:
upstream writes `OPEN_EXCHANGE_RATE_APP_ID-${...}` (a hyphen instead of `=`), corrected to `=`;
and `TENANT_DB_NAME_PERFIX` is misspelled ("PERFIX") in upstream — but it's misspelled
*consistently* in the app code too, so we must **keep the misspelling**. Set it exactly as
`TENANT_DB_NAME_PERFIX`.

---

## 6. Environment variables to set in Coolify

Set these in the Coolify resource's **Environment Variables** tab. "Generate" means create a
long random string (`openssl rand -base64 32`).

**Must set:**

| Variable | Value for GEDS IO | Notes |
|---|---|---|
| `BASE_URL` | `https://accounting.gedsio.com` | Public URL. Used in emails and links. |
| `JWT_SECRET` | *generate* | Login token signing key. Long + random. |
| `DB_USER` | `bigcapital` | App's DB username. |
| `DB_PASSWORD` | *generate* | App's DB password. |
| `DB_ROOT_PASSWORD` | *generate* | MariaDB root password. |
| `DB_CHARSET` | `utf8` | |
| `SYSTEM_DB_NAME` | `bigcapital_system` | The master database. |
| `TENANT_DB_NAME_PERFIX` | `bigcapital_tenant_` | Keep the misspelling. |
| `SIGNUP_DISABLED` | `false` | Leave open — combined with the domain allow-list below. |
| `SIGNUP_ALLOWED_DOMAINS` | `gedsio.com` | Only `@gedsio.com` emails can self-register. |
| `SIGNUP_ALLOWED_EMAILS` | *(blank)* | Not needed — the domain rule covers it. |
| `SIGNUP_EMAIL_CONFIRMATION` | `false` at first, then `true` | Turn on once mail is confirmed working (Section 7). |
| `GOTENBERG_URL` | `http://gotenberg:3000` | Internal service name. |
| `GOTENBERG_DOCS_URL` | `http://server:3000/public/` | Internal service name. |

**Mail — Google Workspace SMTP.** Bigcapital needs this for password resets, user invites, and
emailing invoices. Two routes:

- **Route A — dedicated mailbox + App Password (simplest, start here).** Use the
  `penn@gedsio.com` Workspace mailbox, enable 2-Step Verification on it, then generate a Google
  **App Password** for it. Use that App Password as `MAIL_PASSWORD` — *not* the normal account
  password. Sending limit is ~2,000/day, far more than accounting needs.
- **Route B — SMTP relay (cleaner long-term).** In the Google Admin console
  (Apps → Google Workspace → Gmail → Routing → SMTP relay service), authorize the Coolify
  server's IP. Then no per-mailbox password is needed. More setup; worth it later.

Values for **Route A**:

| Variable | Value | Notes |
|---|---|---|
| `MAIL_HOST` | `smtp.gmail.com` | Route B uses `smtp-relay.gmail.com`. |
| `MAIL_PORT` | `587` | STARTTLS. (Use `465` only with `MAIL_SECURE=true`.) |
| `MAIL_SECURE` | `false` | `false` = STARTTLS on 587; `true` = SSL on 465. |
| `MAIL_USERNAME` | `penn@gedsio.com` | The Workspace mailbox sending app mail. |
| `MAIL_PASSWORD` | *Google App Password* | 16-char App Password for `penn@gedsio.com`, not the login password. |
| `MAIL_FROM_NAME` | `GEDS IO Accounting` | Display name on outgoing mail. |
| `MAIL_FROM_ADDRESS` | `penn@gedsio.com` | Matches the mailbox to avoid spam flags. |

**Optional — leave blank for internal accounting use:** `EXCHANGE_RATE_SERVICE` /
`OPEN_EXCHANGE_RATE_APP_ID` (only for live currency rates), `BANK_FEED_ENABLED` + `PLAID_*`
(bank sync), `STRIPE_*` / `LEMONSQUEEZY_*` (customer-facing payments and Bigcapital's own cloud
billing — not needed self-hosted), `S3_*` (only to store attachments in object storage),
`NEW_RELIC_*`, `POSTHOG_*`.

---

## 7. Deployment sequence (forward order)

1. **DNS first.** Add an `A` record: `accounting.gedsio.com` → the public IP of the
   `coolify.eudaven.com` server. Do this early so the certificate can be issued the moment the
   app is up.
2. **Confirm server resources.** Bigcapital runs ~7 containers (one is short-lived). Plan for
   **≈4 GB RAM and 2 vCPU**; 2 GB gets tight once MariaDB warms up.
3. **Fork + commit the compose file.** Fork `bigcapitalhq/bigcapital` into the GEDS IO GitHub
   org, add `upstream` as a remote, and commit `docker-compose.coolify.yml` (Section 5) to your
   fork's `main`.
4. **In Coolify:** create a Project ("GEDS IO"), add a Resource → **Docker Compose** → connect
   the **GEDS IO fork** as the Git source → set the compose file path to
   `docker-compose.coolify.yml`.
5. **Set environment variables** from Section 6 (start with `SIGNUP_EMAIL_CONFIRMATION=false`).
6. **Assign the domain.** On the `proxy` service, set the domain to
   `https://accounting.gedsio.com`, container port `80`, HTTPS/Let's Encrypt enabled.
7. **Deploy and watch the logs.** Healthy behavior: `mysql` and `redis` start and stay up;
   `database_migration` runs `wait-for-it`, then `system:migrate:latest` and
   `tenants:migrate:latest`, then **exits** (correct, not a failure); `server`, `webapp`, `proxy`
   come up and stay up.
8. **First login + organization.** Visit `https://accounting.gedsio.com`, sign up the first
   `@gedsio.com` user — that becomes the admin. Create **one organization** named "GEDS IO"
   (its `bigcapital_tenant_*` database is created automatically).
9. **Turn on Branches and add the DBAs.** In the organization's settings, enable the **Branches**
   feature. Create one branch per DBA, plus a **"GEDS IO (Shared)"** branch for head-office costs.
10. **Confirm mail, then tighten.** Trigger a password reset to confirm Google Workspace SMTP
    delivers. Once it does, set `SIGNUP_EMAIL_CONFIRMATION=true` and redeploy.

---

## 8. After it's live — keep it healthy

**Backups (on the Coolify host for now).** This matters most for accounting data. Use Coolify's
scheduled database backups against the `mysql` service, nightly. Important nuance: Bigcapital is
multi-tenant, so a full backup must include **both** `bigcapital_system` *and* the
`bigcapital_tenant_*` database — back up the whole MariaDB instance, not a single named DB. Keeping
backups on the host is fine to start; moving them off-server (an S3-compatible bucket) is the
obvious next hardening step, since a host failure currently takes the backups with it.

**Pin versions once it works.** `server` and `webapp` use the `:latest` tag. After a known-good
deploy, pin them to the specific version tags that worked so a future redeploy can't silently
pull a breaking change. Upgrade deliberately — fetch from `upstream`, back up first, then redeploy.

**Migrations on upgrade.** Every new Bigcapital version re-runs the `database_migration` container
and applies new migrations. Always back up first.

**MariaDB 10.2 note.** The repo ships MariaDB 10.2, which is very old. Leave it as-is for now — the
app is tested against it and changing it is a separate, risky project — but flag it as known tech
debt to revisit.

---

## 9. What's settled, and what's left

**Settled (your decisions):** fork-based deploy · Google Workspace SMTP · mail sender
`penn@gedsio.com` · Coolify at `coolify.eudaven.com` · signups open to `@gedsio.com` · backups
on the Coolify host for now · one Bigcapital organization for the GEDS IO legal entity with the
4-5 DBAs as Branches.

**Prepared in this workspace, ready to commit to your fork:**
- `docker-compose.coolify.yml` — the Coolify-adapted compose from Section 5.
- `.env.coolify.example` — a reference template of every env var to enter in Coolify's UI
  (placeholders only, no real secrets — do not commit a filled-in copy).

**Left to do, in order:**
1. Fork the repo into the GEDS IO GitHub org and commit `docker-compose.coolify.yml`.
2. Generate a Google App Password for `penn@gedsio.com` (the mail sender) with 2-Step
   Verification enabled.
3. Point the `accounting.gedsio.com` DNS record at the Coolify server.
4. Walk the Coolify UI together: create the project, connect the fork, set env vars, assign the
   domain, deploy.
5. First-run setup inside the app: create the GEDS IO organization, enable Branches, add the DBA
   branches.
