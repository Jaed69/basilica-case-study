# Decisions

A curated summary of the project's decision log, which records 22 decisions (D1 to D22) with their
date, reason and consequence. Superseded decisions stay in the log with a new entry pointing to them.
Numbers below are the log's own IDs.

| ID | Decision | Why |
| --- | --- | --- |
| D1 | Static Astro site on nginx, Go API beside it, one server behind Traefik | Fast and cheap, no WordPress maintenance; state only where it is needed |
| D2 | SQLite in a docker volume as the only database | One business, low write volume, almost no operations work; easy copies |
| D3 | Customer and staff accounts stay separate | Different security needs: staff see every customer's data |
| D4 | Customers sign in with an emailed one-time code, no password | Easy for customers, nothing to leak |
| D5 | Own orders, customers and satisfaction system instead of point-of-sale add-ons | Add-ons cost extra and are rigid; WhatsApp is a channel, not the backbone |
| D6 | No default admin password; set from the server environment as a bcrypt hash | A default anyone can read in the code is a way in |
| D8 | Prices only from the point of sale, the repository or sources the client names | Truthful offers under consumer protection rules |
| D9 | Nightly checked database copies, 14 kept | The data cannot be rebuilt |
| D10 | The CRM and bots live in the same API and panel, talking to the platforms directly | One place for orders, surveys, claims and conversations; no per-message middleman fee |
| D13 | Real products keep real photos; generated images are ambience only | Customers must see what they buy |
| D17 | Configurable roles: named permission sets per panel section | The client grants each section separately as roles appear |
| D18 | The assistant understands free text with AI and acts only through bounded tools | Free text for customers; tools keep prices, hours and statuses truthful |
| D19 | The provider's message API with our own tool loop, not a hosted agent | Tools are the API's own services; replies within 30 s; conversation data stays on our server |
| D20 | First model: a large model at low effort with a cached system prompt (superseded by D21) | Quality on short chats within the reply time |
| D21 | Provider-agnostic `Brain` with one contract suite; a smaller model as default | Change to a better or cheaper model later without code or behaviour changes |
| D22 | Assistant provider, model and key set from the panel; key encrypted and bound to provider and host; hot swap | Configure the assistant as a product module without touching server files |
