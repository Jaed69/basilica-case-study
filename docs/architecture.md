# Architecture

Two containers on one arm64 server: a static site (Astro, served by nginx) and a Go API with a SQLite
database. Traefik routes one domain to both, so the public site, the customer account and the staff
panel share one origin and one cookie policy. The diagrams are Mermaid and render on GitHub.

## System context

```mermaid
flowchart LR
  customer([Customer]) -->|browser| traefik
  staff([Store staff and admin]) -->|browser, /admin| traefik
  channels([Social channels: WhatsApp, Messenger, Instagram, TikTok]) -.->|webhooks, pending accounts| api
  subgraph server["Cloud server, arm64"]
    traefik["Traefik: HTTPS and routing"]
    site["web: Astro static site on nginx"]
    api["api: Go service + staff panel"]
    db[("SQLite, WAL, docker volume")]
    traefik -->|everything else| site
    traefik -->|/api/ and /admin| api
    api --> db
  end
  api -->|HTTPS| llm["AI provider: Anthropic or OpenAI-compatible"]
  api -->|SMTP| mail["Transactional email"]
  gha["GitHub Actions"] -->|arm64 images| ghcr[("GHCR")]
  gha -->|deploy by commit SHA| server
  ghcr --> server
```

| Part | What it holds |
| --- | --- |
| Site | Pages, menu and store data, blog, account and order UI; images optimised at build time |
| API | Complaints book, surveys, customer accounts, pickup orders, staff users and roles, contacts, assistant engine, staff panel |
| Infrastructure | A separate repository: server bootstrap, Traefik, compose file, deploy and backup scripts |
| Secrets | Server environment only; never in either repository |

## API layout (hexagonal)

Each business area is a domain package with its own rules and ports; adapters sit at the edges.

```mermaid
flowchart LR
  subgraph adapters_in["Driving adapters"]
    http["httpapi: JSON API + server-rendered panel"]
    cli["cmd: serve, backup, user tools"]
  end
  subgraph domain["Domain packages"]
    complaint
    customer
    order
    survey
    staff["staff: users, roles, permissions"]
    contact["contact: mini CRM"]
    bot["bot: assistant engine"]
    assistant["assistant: settings module"]
  end
  subgraph adapters_out["Driven adapters"]
    sqlite["sqlite: repositories + migrations"]
    smtp["mailer"]
    providers["bot/claude, bot/openai"]
  end
  http --> domain
  cli --> domain
  domain -->|ports| sqlite
  domain -->|ports| smtp
  bot -->|Brain port| providers
```

The rule that keeps the layers honest: domain packages import no adapter. The assistant reuses the
same services the web uses (the catalog, order pricing, pickup rules), so a price on the website and
a price in a chat come from one function.

## Assistant message flow

```mermaid
sequenceDiagram
  participant Ch as Channel adapter (or simulator)
  participant E as Engine
  participant B as Brain port
  participant P as Provider adapter
  participant T as Tools
  participant S as Order / catalog / store services
  participant G as Guards
  Ch->>E: incoming message (channel, external user id, text)
  E->>E: load conversation; stop if a person has it
  E->>B: history + tool list
  B->>P: provider request (Messages API or Chat Completions)
  loop until a final answer or the call cap
    P-->>E: tool call
    E->>T: run bounded tool
    T->>S: read catalog, stores, an order, price a draft
    S-->>T: facts
    T-->>P: tool result
  end
  P-->>E: draft reply
  E->>G: check amounts, promotions, clock times, order codes
  alt every fact came from a tool or a person
    G-->>E: pass
    E->>E: prepend disclosure when due; store reply and usage
    E-->>Ch: reply
  else an unverified fact, a failure or a hand-over rule
    G-->>E: withhold
    E->>E: mark "needs a person"
    E-->>Ch: "a person will answer"
  end
```

## Data

One SQLite file in WAL mode, migrations applied in order at start and tracked by
`PRAGMA user_version`. Tables cover customers and sessions, orders with their lines and status
history, complaints, survey responses, staff users and roles, contacts with their sources and access
log, conversations and messages, and the assistant's settings and change history. Claims, survey
answers and orders are never deleted. A nightly job writes a checked copy (`VACUUM INTO` plus an
integrity check) and keeps the last 14.

## Delivery

A push to `main` builds the site and API images for `linux/arm64`, tags them with the commit SHA,
pushes them to GHCR and runs a deploy step on the server. Rollback is the same deploy step with an
earlier SHA from the server's deploy history. Containers run as non-root; the site's container has a
read-only filesystem.
