# Engineering process

I built this project with AI coding agents. The process below is what kept the output reviewable and
correct: the agents write, but every change is anchored to a written specification, tests and an
independent check.

## Feature documents

Each feature has a document in the repository with a fixed order:

1. A short header: objective, branch, delivery strategy, test runner.
2. **Specs** `S1..Sn`: numbered requirements. The client's request is quoted verbatim, in the
   language and spelling it arrived in, so intent survives summarising. Assumptions are marked as
   assumptions.
3. **Tasks**: one line per task with its linked specs, route, risk, RED/GREEN evidence and commit.
4. **Log**: the original request first, then corrections, decisions, verification findings and fixes,
   dated.

Agents receive the document by reference ("task T2, specs S3-S4") rather than a paraphrase, and
report which specs they covered.

## Test-first

When a deterministic test can express the rule, the failing test (RED) is observed before the change
(GREEN). Each rule gets its own test through the public interface, asserting every observable effect.
When a change touches code that existing behaviour also uses, a differential check compares the old
and new code on the same inputs; for example, the configuration refactor of the assistant was
compared over 5,376 environment combinations with identical results (figure from the feature log).

## Reviewable pull requests

Work lands in Conventional Commits and pull requests of reviewable size (a planning heuristic of
about 400 changed lines), chained when a feature is larger. A change whose risk touches data,
security, contracts others consume, concurrency or delivery gets its own commit.

## Independent verification on high-risk changes

High-risk changes get a separate verifier that reads the whole feature document, probes the change in
a scratch copy and reports blockers per spec. Blockers get one correction batch and one recheck.
Three real blockers it caught before release:

- **Simulator order-status leak.** The staff simulator runs the real engine. The order-status tool
  answered any web order for a typed mobile, so a staff user could read orders outside their store,
  and test chats were linked to a real contact. Fix: in the simulator the tool answers only orders
  the signed-in user could already open in the orders board, and test chats never link to contacts.
- **Price-spelling guard.** The first price guard matched one currency format. The verifier found
  replies with an invented price written as a currency word, a bare decimal, a dollar sign or a
  trailing currency code that passed. Fix: one guard that normalises every spelling to cents and also
  covers promotions, clock times and order codes, each with its own failing test first.
- **API key reaching another host.** After adding OpenAI-compatible providers, a configuration with
  the Anthropic provider and a different base URL would have sent the Anthropic key to that third
  party. Fix: that key is used only for Anthropic's own host; any other host requires its own key, or
  the start-up is refused with a message that names the rule. A fake host recording request headers
  confirmed the key no longer left. The same pass removed SDK default headers read from the
  environment and refused plain HTTP except to loopback.

The settings module's verification then reported no blockers: the key never appeared in HTML, logs,
history or the database in clear, 33 crafted key-binding forms were refused, the hot swap passed
under the race detector, and the migration upgraded and rolled back (figures from the feature log).
Remaining advisories are recorded in the log, not hidden.

## CI/CD and rollback

- Every push to `main` builds arm64 images for the site and the API, tags them with the commit SHA,
  pushes them to GHCR and deploys that SHA on the server.
- Rollback redeploys an earlier SHA from the server's deploy history.
- The database has nightly checked copies; a restore was tested on a laptop copy before relying on it.
- Secrets live only in the server environment. The admin password has no default and is set as a
  bcrypt hash.
