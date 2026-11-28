# The AI assistant

## The problem

The client wanted customers on social channels to write in their own words, in Spanish or English,
instead of tapping through button menus. Free text needs a language model. A language model, left
alone, will confidently state a price, an opening hour or an order status that is not true. For a
shop that must publish truthful prices under consumer law, one invented price is a real defect.

The design goal: the model understands the message and chooses what to do, but every fact the
customer reads comes from the business's own data, and the engine, not the prompt, enforces that.

## Bounded tools

The model can only act through a small set of tools backed by the API's services:

| Tool | Backed by |
| --- | --- |
| Search the menu, breads and drinks, with prices and units | The same catalog web orders are priced from |
| List stores with address and hours | The stores' data |
| Order status by code | Web orders, answered only when the order's mobile is the chat's own |
| Quote and save a pickup order draft | The order pricing function and the existing order limits; staff confirm drafts from the inbox; nothing is charged |
| Survey link, complaints book link | Fixed official links |
| Hand over to a person | The inbox |

The assistant never replaces the official complaints book: it gives the link and hands over.

## Guards in the engine

After the model drafts a reply, the engine checks it before anything is sent. A reply is withheld
and the conversation goes to a person when it contains:

- an **amount** (currency sign or word, any two-place decimal, any number after a price word,
  compared in cents) that no tool result, earlier reply or staff message in the conversation gave;
- a **promotion word** (discount, offer, free, 2x1, any percentage, and their Spanish forms);
- a **clock time** that does not match a store's hours or a returned pickup time;
- an **order code** that the order status tool did not return.

Illustrative pseudo-code:

```text
reply = brain.next(history, tools)
facts = facts_from(tool_results, earlier_replies, staff_messages)
for claim in extract(reply, kinds = [amount, promotion, clock_time, order_code]):
    if claim not in facts:
        hand_over(reason = "unverified")
        return "Una persona del equipo te responderá pronto."
send(disclose_if_due(reply))
```

A time or price the customer typed is not evidence: echoing it back before a tool confirmed it hands
over. Known limit, recorded as an advisory: a price written with no currency, no decimals and no
price word is caught only by the prompt.

## Disclosure and hand-over

- The first reply of a conversation, and the first after staff hand it back, says the customer is
  talking to an automated assistant and can ask for a person. The engine prepends it; the model
  cannot forget it.
- The conversation goes to "needs a person" when the customer asks for one, after two
  misunderstandings in a row, on a model or API failure, on a complaint (after the link), or when a
  guard withholds a reply. The assistant then stays silent until staff hand it back.
- Limits: a reply budget of 25 seconds and a cap of 40 model calls per conversation.

## Provider-agnostic Brain

The engine talks to a `Brain` port. Two adapters implement it: one for the Anthropic Messages API and
one for any OpenAI-compatible Chat Completions API (selected by base URL). Both run the same tool
loop contract.

One contract test suite runs against both adapters with fake HTTP servers: a full round-trip, two
tool calls with one failing, a refusal or content filter, a cut-short answer, rate limiting (429), a
server error (500), a timeout, the call cap, a strict tool list, and an identical engine outcome for
the same scripted conversation. The suite itself was checked by mutation: breaking an adapter's error
mapping made contract tests fail.

Switching provider or model changes no engine rule: disclosure, tools, guards, hand-over and limits
live in the engine. A wrong or incomplete configuration stops the start-up with a clear log line
naming the setting, never mid-conversation, and never echoes the key.

## Configuration from the panel

The client wanted to configure the assistant from the staff panel, like a product module, without
editing server files. The "Asistente IA" page lets a user with the "Configurar asistente" permission
choose the provider and model, enter the key, run "Probar conexión", turn the assistant on or off,
and see a change history and the month's usage.

Key handling:

- The key is encrypted with **AES-256-GCM** under one master key from the server environment, with a
  random nonce.
- The provider and host (with port) the key was entered for are the encryption's associated data.
  Changing provider or host drops the key; a key cannot be moved to another endpoint by editing a
  database row.
- The key is write-only: the page shows only its last four characters; it never appears in HTML,
  logs, change history or the database in clear.
- Without a master key the page says so and stores nothing; the server's environment configuration
  stays as the fallback.

**Hot swap**: the active brain sits behind an atomic pointer that the engine reads once per message.
Saving new settings swaps it without a restart and without cutting conversations in progress. Each
stored reply records the model that wrote it.

## Model choice and cost

Replies are short sales and support messages that must arrive within the reply budget, so the
choice weighs per-token price and latency over peak reasoning. Prompt caching covers the frozen system
prompt and tool list, which carry no dates and no customer data.

Price snapshot used for the decision (OpenRouter list prices on **2026-11-28**, USD per million
tokens, input / output; prices change, check before reuse):

| Model | Input | Output |
| --- | --- | --- |
| Claude Haiku 5.5 | 0.10 | 0.50 |
| GPT-6 Luna | 0.10 | 0.50 |
| DeepSeek V4.1 Flash | 0.036 | 0.50 |
| Qwen3.8 Flash | 0.15 | 0.47 |
| Claude Opus 5.5 | 4 | 20 |

The first version used Claude Opus 5.5 at low effort. After the provider abstraction, the default
moved to Claude Haiku 5.5 at low effort, at a fortieth of the Opus 5.5 list price per token in both
directions. Spend is also capped at the provider and by the per-conversation call limit.

## What data goes to the model

Per call: the frozen system prompt and tool list, the last 30 messages of the conversation as text
(customer, assistant and staff), the date and time in Lima, the channel and the conversation
language, and the results of the tools the model called.

Never sent: complaints, contact cards, staff notes, email addresses, survey answers, or any other
customer's data. Sending customer messages to an AI provider is recorded as a decision, and a new
provider must be declared under Peru's personal data law (Ley 29733) before it receives them.
