# Basílica case study

Basílica Café is a bakery and café with three shops in Cusco, Peru. This project replaced its
WordPress site with a static website, then grew a backend around it: customer accounts with pickup
orders, the official complaints book (Libro de Reclamaciones), an in-store satisfaction survey, a
staff panel with configurable roles, a mini CRM, and an AI assistant that answers customers in free
text on social channels using only the business's own data. The public site is
[basilica.com.pe](https://www.basilica.com.pe).

**The production code is private and belongs to the client.** This repository documents the design,
the engineering process and the outcomes. It contains no business code, no customer data and no
credentials. Code fragments here are short illustrative pseudo-code.


![Staff panel home dashboard (demo data)](docs/screenshots/admin/resumen-desktop-light.png)

More captures, light, dark and phone: [docs/screenshots](docs/screenshots/README.md).
## My role

Full-stack and AI engineering: architecture, Go API, Astro site, deployment, and the design of the
AI assistant (tools, guards, provider abstraction, key handling). I did the work with AI coding
agents under a documented workflow: each feature starts from a written specification that quotes the
client's request, changes are test-first, and high-risk changes get an independent verification pass
before merge (see [engineering process](docs/engineering-process.md)).

## Stack

| Layer | Technology |
| --- | --- |
| Public site | Astro (static output), Tailwind CSS v4, served by nginx (non-root, read-only filesystem) |
| API | Go, hexagonal layout (domain packages, ports, SQLite and HTTP adapters), server-rendered staff panel |
| Database | SQLite in WAL mode, ordered migrations, nightly checked copies |
| AI assistant | Provider-agnostic `Brain` port; adapters for the Anthropic Messages API and OpenAI-compatible Chat Completions APIs |
| Routing and TLS | Traefik in front of two containers on one arm64 server |
| CI/CD | GitHub Actions builds arm64 images, pushes them to GHCR, deploys by commit SHA |
| Tests | `go test` for the API, Node's built-in test runner over the site build |

## Highlights

- [Architecture](docs/architecture.md): system context, request routing and the assistant's message flow, as Mermaid diagrams.
- [AI assistant](docs/ai-assistant.md): bounded tools, engine-side guards against invented prices, hours and order statuses, hand-over rules, one contract suite for two provider adapters, an encrypted API key bound to its provider and host, hot swap of the model without a restart.
- [Engineering process](docs/engineering-process.md): specification-first feature documents, test-first changes, reviewable pull requests, and real defects an independent verifier found before release.
- [Decisions](docs/decisions.md): the main architecture decisions and why.
- [Timeline](docs/timeline.md): dated milestones from the merged pull requests.
- [Screenshots](docs/screenshots/README.md): planned captures, demo data only.

## Status and timeline

Numbers below were taken from the private repository on 2026-11-28; the method is next to each one.

| Measure | Value | Method |
| --- | --- | --- |
| Commits on `main` | 250 | `git log origin/main --oneline \| wc -l` |
| First and latest commit | 2026-11-08 to 2026-11-28 | `git log origin/main --format=%ad --date=short` |
| Merged pull requests | 30 | `gh pr list --state merged` (the first weeks were direct commits) |
| Lines in merged pull requests | +52,364 / -3,687 | sum of `additions` and `deletions` over those 30 PRs (includes docs, tests and assets) |
| Go test functions | 264 in 45 files | `git grep -hoE "^func Test[A-Za-z0-9_]+"` over `apps/api/*_test.go`; subtests not counted |
| Site tests | 283 in 34 files | count of `test(` calls in `apps/web/tests/*.test.mjs` |
| Recorded decisions | 22 | entries D1 to D22 in the project's decision log |

In production: the website, accounts and pickup orders, the complaints book, surveys, roles, the mini
CRM, and the assistant engine with its staff inbox and simulator. Waiting on the client's accounts:
the WhatsApp, Messenger/Instagram and TikTok channel adapters. In progress: a redesign of the staff
panel (grouped navigation, quick search, a guided assistant settings page). See the
[timeline](docs/timeline.md) and the [changelog](CHANGELOG.md).

## License

Text in this repository: [CC BY 4.0](LICENSE). Brand names belong to their owners.
