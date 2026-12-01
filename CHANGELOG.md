# Changelog

Milestones of the Basílica project, newest first. Dates are merge dates on the private repository's
`main` branch. Update this file as the project advances.

## Unreleased

- Channel adapters for WhatsApp, Messenger/Instagram and TikTok: waiting on the client's business
  accounts and platform reviews.

## 2026-11-30: survey points in bulk, rooms and a survey-only place

- QR points can be created many at a time: the numbers continue on their own and the codes are built
  from the place's letter, all or nothing.
- Rooms join tables as a numbered point kind, and a new place takes part only in surveys (quality pages
  and users), not in the complaints book, orders or the public site.

## 2026-11-29: survey setup in its own menu group

- The quality menu keeps only the daily work (results, low scores, complaints book); survey design,
  QR points and limits moved to a group of their own, shown only to people who configure surveys.

## 2026-11-29: a summary that leads with what needs action

- The panel's home now opens with "needs attention today": overdue and pending low-score cases, cases
  waiting for a store, claims overdue or due soon, a store whose weekly score fell, and a dish repeated
  in low scores, each with its count and a link; with nothing pending it says so.
- A store counts as falling only when both weeks have at least 10 answers; both thresholds are editable
  by management.
- Empty blocks shrink to one line, and the week's satisfaction marks figures with few answers.
- Screenshot: `docs/screenshots/quality/summary-attention-desktop.png` (demo data).

## 2026-11-29: one results page for the surveys

- One "Resultados" page replaces the two survey summaries: filtered by period (7 days, 30 days, 8 weeks
  or exact dates), store and survey, so figures never mix surveys.
- Every average, NPS and percentage shows how many answers it rests on; below 10 answers it is
  attenuated and marked "few answers", never hidden. The headline compares with the previous period.
- A weekly chart and per-question results read the answers already stored: wait times with the score
  of those who chose them, dishes as guests wrote them, ratings, tables, latest comments, and staff
  listed by name with their comments and no score or ranking.
- Screenshots: `docs/screenshots/quality/results-desktop.png`, `results-few-answers-phone.png` (demo data).

## 2026-11-29: low-score cases with the store

- A low score nobody has acted on shows the time left or how long it has been overdue, against a
  deadline management sets (48 hours by default); overdue cases come first and have their own count.
- Management can ask the store about a case from the panel; the store's own list gets an e-mail with a
  link and no guest contact details, and the case waits for the store's account.
- A store's manager sees only that store's cases, replies there, and never sees the guest's contact
  details or management's notes; resolving stays with management.
- Checked by an independent verifier (access by store, history kept across the migration) and an
  approved code review.
- Screenshots: `docs/screenshots/quality/cases-list-desktop.png`, `case-store-reply-desktop.png` (demo data).

## 2026-11-29: search for what you ordered

- "What did you order?" became a search over the menu, with its sections as quick filters, and guests
  can add a dish that is not listed.

## 2026-11-29: survey page redesign

- Each question sits in its own card with an icon and its number; the 0-10 scale stays neutral until
  chosen (two rows on phones), table service is rated with stars, and choices are large tiles.
- A slim progress bar and the send button stay docked on phones; the thank-you moment names the store
  and offers the Google review to every guest, whatever the score.
- Choices grounded in survey research (neutral scales, labelled ends, stars over faces, 44 px targets)
  and checked for contrast in light and dark.
- Screenshots: `docs/screenshots/survey/redesign-phone-dark.png`, `redesign-desktop-light.png` (demo data).

## 2026-11-29: several surveys and a staff question

- Staff create more than one survey, each with a purpose (satisfaction, product, social media, other),
  and choose which survey each QR point opens; existing points keep the satisfaction survey.
- The satisfaction figures and the dashboard score count only satisfaction answers, so other surveys
  never move them; low scores of any survey still raise an alert naming its survey.
- A per-store staff list (first name and last-name initial, switched off rather than deleted) feeds a
  "who served you?" question; each answer keeps the person and the name as it was shown.
- Independently verified (permissions, migration on a copy of the previous schema, reports, browser
  end to end) and reviewed for risk and reliability.

## 2026-11-29: survey editor with preview and publishing

- Staff with the survey-design permission edit a draft of a survey from the panel: add, edit, reorder
  and remove questions of a closed list of types, and change the closing message. Every save is
  validated, so a draft is always publishable.
- A preview link (valid one hour, stored only as a hash, kept out of analytics) opens the public survey
  with the draft and a notice that answers are not saved.
- Publishing shows what changed against the live version, warns when a question that reports rely on
  changes meaning, and switches versions in one transaction; earlier answers keep their version.
- Independently verified (permissions, hostile input, migration, browser end to end; two issues found
  and fixed before release) and reviewed for risk and reliability.

## 2026-11-29: the survey is drawn from its published version

- The survey page now draws its questions from the published version stored in the database, so
  questions can change without a new deploy. "What did you order?" takes several products, each
  shown as a removable chip; the thank-you page shows the version's ending.
- Each answer is checked against the version the customer saw and stored with one row per answered
  question, while the existing columns keep the panel, CSV and alerts working. The new version was
  published by migration; earlier answers stay on version 1.
- Shipped as two chained pull requests (API, then web). Independently verified (every stored answer
  unchanged, all-or-nothing writes, hostile labels never become page elements) and reviewed for
  risk and reliability.

## 2026-11-28: distraction-free survey and versioned survey definitions

- The customer survey and its thank-you page drop the site's header, footer and intro animation: a
  brand mark, one card and the legal links. The thank-you page draws a check seal before the title,
  message and review button; reduced motion keeps only fades.
- An approved design for configurable surveys by purpose (versions with draft and preview, a closed
  list of question types including several products and the staff who served, an editable ending).
- First step built: surveys and numbered versions in the database, today's form stored as
  "Satisfacción" version 1, every answer linked to the version it was given on, and an endpoint that
  serves the published definition. Independently verified (every existing answer unchanged) and
  reviewed for risk and reliability.

## 2026-11-28: low-score follow-up

- Every survey answer scored 6 or less becomes an alert with a state (Pendiente, En curso, Resuelta),
  an owner, notes and whether the customer was contacted (only when they consented). The history is
  append-only; the answer itself never changes.
- A "Notas bajas" page with filters, counts per state and the average time to resolve, linked from
  the satisfaction page and the dashboard. A new role permission decides who can act on alerts.
- Shipped as two chained pull requests (storage, then panel). Independently verified (permission
  matrix, migration on a copy with every row kept) and reviewed for risk and reliability.

## 2026-11-28: branded survey QR cards in print and social formats

- The survey card page prints in several formats: a sheet of cards, A4, A5 and A6 posters (one table
  per page), square stickers (5, 7 or 10 cm on A4 with a cut line), and post (1080 × 1080) and story
  (1080 × 1920) images for social media, drawn in the browser.
- Every format carries the brand: logo, palette, Montserrat, and the windmill in the QR centre. The
  QR uses high error correction so the logo does not stop it scanning; checked by decoding every
  code, also at small sizes and from the exported image.
- Screenshots with demo data in [docs/screenshots](docs/screenshots/README.md).

## 2026-11-28: staff panel redesign

- Side menu grouped by area (Inicio, Ventas, Clientes, Calidad, Asistente IA, Administración) with
  counts scoped by store and permission, a top bar with the page path, and a quick search (`Ctrl+K`)
  that only returns records the user may open. Independently verified: no blockers.
- Every screen polished: page header with the main action, stat cards, badges with words, tables with
  their filters, timelines, chat bubbles; light, dark and phone layouts. Presentation only, checked by
  comparing every form and link on 34 pages for 3 roles against the previous version.
- The panel takes the public site's identity: brand palette in light and dark (contrast ≥ 4.5:1),
  self-hosted Montserrat, the official logo and favicon.
- Screenshots with demo data in [docs/screenshots](docs/screenshots/README.md).

## 2026-11-28: Assistant settings module

- "Asistente IA" page in the panel: provider, model and API key set from the browser, a connection
  test, on/off, change history and monthly usage.
- The key is encrypted with AES-256-GCM and bound to the provider and host it was entered for;
  changes apply without a restart.

## 2026-11-28: Swappable model

- Provider, model and settings come from configuration, not code: Anthropic Messages API or any
  OpenAI-compatible Chat Completions API.
- One contract test suite runs against both adapters; the default model moved to a cheaper one.

## 2026-11-28: AI assistant

- Channel-agnostic engine with bounded tools over the catalog, stores and orders.
- Engine-side guards withhold replies that quote amounts, promotions, clock times or order codes no
  tool returned; rule-based hand-over to a person.
- Staff conversations inbox and a simulator that runs the real engine.

## 2026-11-27: Mini CRM and dashboard

- Contacts built from accounts and consented survey answers, duplicate review, timeline, access log.
- Satisfaction by store and week, and a home dashboard.

## 2026-11-27: Roles and survey points

- Configurable roles with per-section permissions.
- Numbered QR survey cards, store picker and configurable answer limits.
- Nightly checked database copies and system documentation.

## 2026-11-26: Staff users

- Staff users managed from the panel; the customer sign-in page leads staff to theirs.

## 2026-11-24: Accounts, pickup orders and survey

- Customer sign-in with an emailed one-time code, pickup orders priced from the menu, per-store
  order board.
- In-store QR satisfaction survey with low-score alerts.

## 2026-11-17: Website phase 1

- Menu, stores, cakes, corporate and FAQ pages, English version, cookie consent and SEO groundwork.

## 2026-11-13: Complaints book and CI/CD

- Own Libro de Reclamaciones form and API, with codes, legal deadlines and email copies.
- Deploy on every push to `main`.

## 2026-11-08: Website rebuild

- The WordPress site rebuilt as a static Astro site, keeping every URL and its SEO metadata.
