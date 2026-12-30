# Decisions

Recorded on 2026-12-30 from the README, code and git history.

## Keyword matching instead of an LLM
**Decision:** Questions and scenarios are matched against a hand-written library.

**Why:** Answers can be inspected and tested, and there is no API to depend on before the content is proven.

**Trade-off:** Only questions covered by the library get an answer.

## One copy of the answer logic
**Decision:** The server, service worker and static demo share the code in `shared/`.

**Why:** Offline and online answers can't drift apart.

## No accounts
**Decision:** Anyone who can open `/admin.html` can publish content.

**Why:** Accounts and billing were left out of the free version.

**Trade-off:** It is only safe as a demo.
