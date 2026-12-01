# Timeline

Dates are merge dates on the private repository's `main`, from `gh pr list --state merged` and
`git log`. PR numbers refer to that repository. Work before 2026-11-17 was committed directly to
`main`, so those milestones are dated by commit.

| Phase | Dates | PRs | What shipped |
| --- | --- | --- | --- |
| Website | 2026-11-08 to 2026-11-27 | commits, then #1, #2, #5, #6, #13, #15, #17-#21 | WordPress rebuilt as a static Astro site with every URL and SEO kept; menu, stores, cakes, corporate, FAQ; English version and device language; dark mode; image-led front |
| CI/CD | 2026-11-13 | commits | Deploy on every push to `main` |
| Complaints book | 2026-11-13 | commits | Libro de Reclamaciones form and API: yearly codes, legal deadline, email copies, admin list and CSV |
| Accounts and orders | 2026-11-24 to 2026-11-27 | #3, #16 | Emailed-code sign-in, pickup orders priced from the menu, per-store board; breads and drinks for pickup |
| Surveys | 2026-11-24 to 2026-11-30 | #3, #9, #22, #37-#55 | QR satisfaction survey, numbered QR cards, store picker, limits; satisfaction by store and week; branded cards in A4, A5, A6, sticker and social formats; low-score follow-up with states and owner; distraction-free survey page; versioned survey definitions; the survey drawn from its published version with several products per answer; editor with preview and publishing in the panel; several surveys per point and a staff question; redesigned survey page with a menu search; low-score cases with a deadline, a question to the store and store-scoped access; one results page with dates, a minimum sample and every question; a home summary led by what needs action; survey setup in its own menu group; points created in bulk, rooms and a survey-only place |
| Base and backups | 2026-11-27 | #8, #10 | Nightly checked copies, restore test, system documentation |
| Roles | 2026-11-26 to 2026-11-27 | #4, #7, #11 | Staff users managed from the panel; configurable roles with per-section permissions |
| Mini CRM | 2026-11-27 | #12, #14, #22 | Contacts with duplicate review, timeline and access log; home dashboard |
| AI assistant | 2026-11-28 | #23, #24, #25 | Engine, tools, guards, conversation storage; Claude adapter; inbox and simulator |
| Swappable model | 2026-11-28 | #26, #27, #28 | Provider and model from configuration; one contract suite for two adapters; hot swap |
| Settings module | 2026-11-28 | #29, #30 | Encrypted key store and the "Asistente IA" settings page |
| Admin redesign | in progress | not merged | Grouped navigation, top bar, quick search, guided assistant page |
| Channel adapters | pending | not started | WhatsApp, Messenger/Instagram, TikTok, waiting on the client's accounts |
