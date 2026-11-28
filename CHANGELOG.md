# Changelog

Milestones of the Basílica project, newest first. Dates are merge dates on the private repository's
`main` branch. Update this file as the project advances.

## Unreleased

- Staff panel redesign (in progress): side menu grouped by area, top bar with the page path, quick
  search with `Ctrl+K` scoped to what each user may open, a guided "Asistente IA" settings page.
- Channel adapters for WhatsApp, Messenger/Instagram and TikTok: waiting on the client's business
  accounts and platform reviews.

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
