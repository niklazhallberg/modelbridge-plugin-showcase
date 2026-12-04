# API Optimization Decisions

A log of optimizations considered for the fal.ai API path and deliberately not
built. Format follows lightweight ADR (Architecture Decision Record)
convention: each entry records the context, what was verified in the actual
codebase, the decision, and the concrete condition that would reopen it. The
last section lists what is built.

## Decision log

### 2026-09-01: X-Fal-Runner-Hint — not implemented

**Context.** fal.ai's runner-affinity mechanism: the client sends a hint on
submit, and the receiving fal app — if it implements `provide_hints()` — can
steer the request to a runner that already holds the right weights in memory.
Investigated as a cold-start optimization.

**Verified in code.** Every endpoint modelBridge calls is either a
user-installed model from fal's public catalog or a fal-owned public model.
modelBridge has no fal deployment of its own.

**Decision.** Not implemented. Runner affinity requires the *receiving* app to
implement `provide_hints()`. modelBridge calls only public models it neither
owns nor controls, so a client-side hint has no measurable effect.

**Reconsider when.** modelBridge ever deploys its own fal app under its own
account.

### 2026-09-01: Cloudflare AI Gateway in front of fal.ai calls — not implemented

**Context.** Cloudflare AI Gateway has first-party provider support for
fal.ai, offering request logging, edge caching of identical requests, rate
limiting and fallback rules. It does not speed up GPU work. Investigated as an
observability and resilience layer.

**Verified in code.** A gateway could not carry media uploads, which go
straight to fal's storage, and fitting it in would mean rebuilding how runs
are submitted, watched and cancelled. Caching has no value: a submit with
media is unique to each run, and a repeated text-only submit is a request for
a new generation, so a cached response would bind two jobs to one request.

**Decision.** Not implemented. Beyond the mechanics: modelBridge's data flow
is deliberately decentralized — every customer's machine talks to fal
directly with the customer's own API key, and neither the key nor any prompt
ever transits infrastructure we operate. A gateway under our Cloudflare
account would invert that: customer credentials and content through our
account, a new subprocessor in the privacy documentation, and an operated
single point of failure in a product whose resilience rule is that no dead
remote service may ever blank the plugin. The observability gain is small
(per-generation duration and usage-based cost are already recorded locally),
and a cache would return the wrong thing.

**Reconsider when.** Generation traffic ever originates from infrastructure
we operate with our own fal credentials — the privacy and resilience calculus
inverts at that point.

## What is built

The other side of the log: request economy that is in the shipping build. The
measured effect, where there is one, is in
[PERFORMANCE_AND_LOAD.md](PERFORMANCE_AND_LOAD.md).

**Toward fal.ai**

- Status polling slows down as a run gets longer.
- A model's rate is read when the editor selects the model and the stored rate
  has aged out, not on a timer per catalogue entry.
- A failed or rate-limited pricing answer is never cached as if it were a rate.
- The fal.ai key is attached only to requests for fal.ai's own hosts.
- Recomputing the estimate while the editor types is local. It makes no
  request.

**Toward static files and our own service**

- Recurring fetches revalidate with the validators the server sent, and concurrent
  requests for one document share one call.

**Toward Anthropic, in Agent Mode**

- Agent Mode uses prompt caching and loads tools on demand, to keep the cost of
  each turn low.

## How this file is used

New optimization candidates are evaluated against the actual codebase before
being built — not against generic best-practice articles. This file exists so
a rejected idea is never re-investigated from scratch, and so the reasoning
survives beyond whoever raised it.
