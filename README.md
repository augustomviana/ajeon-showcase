# AJEON — condominium support over WhatsApp, with AI that knows when to stop

[Português](README.pt-BR.md)

> Source code is private. Available for technical walkthrough on request.

## The problem

Residents of a condominium ask the same things all day: what the rules say, what happened to a complaint, whether someone can come
fix a leak. The manager answers from a phone, in the middle of other work, and urgent messages get buried. AJEON is a multi-tenant platform
where residents talk to an assistant on WhatsApp, the assistant answers from the condominium's own rulebook, registers occurrences, and hands
the conversation to the manager, with a prepared file, when it should not decide alone.

## Architecture

```mermaid
flowchart TD
    M["Resident (WhatsApp)"] --> W["WhatsApp gateway (Evolution API)"]
    W --> H["Webhook: ack, drop redeliveries, queue per chat"]
    H --> I["Resolve condominium and resident"]
    I --> T{"Emergency or request for a human?"}
    T -- "yes (rules in code)" --> E["Escalate immediately"]
    T -- "no" --> U["LLM picks one command from a closed set"]
    U --> C["Code executes the command"]
    C --> RAG["Rulebook search (pgvector) + LLM answer"]
    C --> OC["Occurrences and status (PostgreSQL)"]
    RAG --> S["Escalation score on the raw message"]
    OC --> S
    S --> V["Optional natural rewrite, validated (shadow mode)"]
    V --> R["Reply to resident"]
    S -- "high score" --> E
    E --> D["Manager panel: file, AI draft, live updates (SSE)"]
    D -- "resolved answers" --> L["Learning loop: manager approves new automations"]
    L --> RAG
```

## Technical decisions, and why

**1. Critical rules run in code, before any LLM.** Emergency keywords (fire, flooding, legal action) and explicit requests for a
human are matched with rules and escalate right away. No model call is made, so the worst cases do not depend on an API being up, fast or
well behaved.

**2. The LLM picks from a closed menu and never touches identifiers.** The understanding step returns one command from a fixed set (list
occurrences, check status, explain a reason, ask for urgency, rules, out of scope). Unknown values are discarded. Condominium and resident ids
never come from the model, and the dialogue summary sent to it contains no protocol codes. Code queries the database, chooses the occurrence and
escalates. This also limits what a prompt injection can do.

**3. New AI layers start in shadow mode, per condominium.** Each layer (conversation focus, commands, natural rewrite, structured
extraction, severity) has an active flag and a shadow flag. In shadow the layer runs and its output is recorded, but the resident still
gets the old behavior. This is how a layer is measured on real traffic before it is allowed to speak.

**4. The assistant may only claim what the database supports.** A validator in code rejects any rewrite that adds a code, number, date,
status, quantity, deadline or promise not present in the template. "Sent" is never written as "received": the bot says the manager was
notified and that it cannot see whether it was read. In shadow mode, 407 of 1,478 rewrites were rejected by this validator (25% to 28%),
which is why the natural rewrite is still not turned on.

**5. Escalation is a score, not a feeling.** Five dimensions from 0 to 3 (intent clarity, topic sensitivity, sentiment, explicit request for
a human, failure of the previous action) add up to a maximum of 15. Bands: 0 to 4 the assistant handles it; 5 to 7 it tries but is
suspicious; 8 to 9 it escalates normally; 10 to 15 it escalates as an emergency. The score always reads the resident's raw message, so a
smoothing rewrite cannot hide an angry one.

**6. One message at a time per conversation, and no double processing.** Messages from the same chat are serialized with a Redis lock and,
optionally, a queue that merges quick bursts into one turn. Occurrences and messages are idempotent through a unique key on the WhatsApp
message id, so a redelivered webhook neither creates a second protocol nor answers twice.

**7. The LLM is swappable.** One setting selects Gemini, OpenAI, Anthropic or a mock provider, and the model name lives in a single place.
Calls have a hard timeout and a circuit breaker; if the model is slow or down, the flow falls back to the rule-based router in under a second.

**8. Tenant and resident isolation in every query.** Every read and write is scoped by the condominium id taken from the verified token, and
protocol lookups are also scoped to the resident. A protocol that belongs to someone else gets the same "not found" answer as one that does not
exist, so it cannot be used to probe.

**9. Fail safe, and test against the real database.** Any error in a turn answers without promising an action and is logged with context.
Integration tests run on real PostgreSQL and Redis, because mocks hid a bad enum literal that once left residents without an answer.

**10. The manager stays in control of what the assistant learns.** When the same question is answered by the manager repeatedly, the system
suggests turning it into an automatic answer; nothing enters the knowledge base without approval.

## Stack

React + Vite + Tailwind, Node.js/Express, PostgreSQL + pgvector, Redis + Bull, WhatsApp gateway (Evolution API), Gemini (provider swappable), Docker Compose.

## Evidence

- Rulebook search uses a similarity threshold of 0.66, lowered from 0.70 after calibrating against real documents. A hybrid search (vector plus
  lexical coverage) was measured and discarded.
- A simulated-resident evaluation, with checks written in code and an LLM judge that is informative only, gave results between 78% and 91% on
  the same code across runs. The evaluation was closed without passing its strict gate, and it is treated as a regression tool, not a certification.
- The assistant's calls to the LLM for understanding are short: a 3.5 second timeout and a 60 second circuit breaker.

## Screenshots

Add to `docs/screenshots/`, using fictitious data only:

1. Manager dashboard with live updates.
2. Escalation queue with a prepared file and the AI draft reply.
3. Resident approval tab (pending, active, blocked, refused).
4. Conversation audit screen.
5. Rulebook upload with processing status.
6. Chatbot settings (assistant name, hours, escalation rules).
7. A WhatsApp conversation: a rule question answered, then an occurrence registered.

## Demo

Video: _link to be added_ (script in [docs/roteiro-video.md](docs/roteiro-video.md)).

## Status

**Pilot operation**, with the newest AI layers running in shadow mode. The natural rewrite is not turned on, and the high-severity layer is
implemented but off. There is no documented paying customer.

---

Source code is private. Available for technical walkthrough on request.
