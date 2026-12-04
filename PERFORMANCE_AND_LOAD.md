# Performance, load and long-running behaviour

modelBridge is a Premiere Pro panel that renders generation forms from fal.ai's
OpenAPI documents, runs the generations through a local backend, and keeps a
per-project record of what each one cost. It talks to three outside parties:
fal.ai, a Cloudflare Worker we operate, and — when the editor supplies their own
key — the Anthropic API. Its update payloads are static files served from GitHub.

This document covers three things: what the panel asks of each of those
services; how fast the panel starts and responds; and what accumulates over long
sessions and months of use. It does not describe how fal.ai works internally. We
have no view of that.

**Where the figures come from.** Every measurement was taken on one development
machine (macOS, CEP 12), not on a customer install, between 2026-08-30 and
2026-11-24, and each figure carries its date. That machine has seen months of
heavy use, so its storage figures are an upper reference point, not a typical
install. *Measured* means observed on a live panel or the file system on the date
given; *derived* means arithmetic on a measured input and is marked as such.
Timings were not re-taken after 2026-09-01.

---

## 1. What we ask of each service

Each cadence is a choice that trades freshness for not making somebody answer
more often than the product needs.

### 1.1 fal.ai

- **Polling a running generation:** a mean of 37.2 requests per generation
  (median 20), derived from 235 real generation durations the product recorded.
  Polling is quick at first, because a five-second generation that takes six
  seconds to appear feels broken, and slows once a second of latency is invisible
  against the wait.
- **No time limit on a run, and no lost runs.** A watch ends on a result, an
  explicit failure, a cancel, or a sustained loss of contact. Lost contact is never
  recorded as a failure by the provider: the editor is told the status could not
  be confirmed, and the run stays recoverable, including after a restart, within a
  bounded window.
- **The catalogue is synchronised once for all customers** by our worker, a few
  times a day. Each install refreshes its own copy only when it is stale, and if
  fal.ai cannot answer, the last copy is served and marked stale. Thumbnails are
  fetched once and kept on disk.
- **Installed models are re-checked at most once a day each.** The load grows
  with the editor's installed models, not with fal.ai's catalogue. A changed
  schema must parse to usable fields before it replaces the installed one, so a
  change on the provider's side cannot break a form that works.
- **Prices are refreshed at most once a day per model.** The refresh matters: a
  rate can change on the provider's side with nothing announcing it, and a stale
  rate gives a confident wrong number. A failed or rate-limited response does not
  count as a refresh.
- **Uploads end on stalled progress, not on a clock**, so a slow but moving
  upload is not cut off.
- **Health monitoring is conservative about blaming the provider.** It needs
  repeated failures before it reports an outage, tells "this machine is offline"
  apart from "the provider is down", and counts a finished generation as proof of
  health.

**None of the recurring requests reaches an endpoint that charges.** They fetch
public documents, and a status poll reads a request that was paid for at submit.
Money leaves only at submit, which the editor starts.

### 1.2 Our Cloudflare Worker

The worker serves the catalogue snapshot, model insights, a news feed, licensing
and telemetry. Recurring checks pause while the panel is hidden, apart from
telemetry, and licence revalidation is spread out so installs do not synchronise.

Measured over four boots on 2026-09-01, a boot makes a handful of small worker
requests, and only one catalogue request reaches the network; the browser's HTTP
cache answers the rest. At most one catalogue request per hour reaches the worker.

### 1.3 Static update files on GitHub

Update files are read with a timeout and a cached or bundled fallback.

### 1.4 Anthropic

Agent Mode runs on the editor's own Anthropic key.

---

## 2. Startup and interaction timings

### 2.1 Start, measured 2026-09-01

| Phase | At |
|---|---|
| DOM interactive | 111 ms |
| DOMContentLoaded | 625 ms |
| Load event end | 1,509 ms |
| **Panel ready** — catalogue complete (1,295 models), 67 installed models resolved, licence settled | **≈2.2 s** |

Nothing after DOMContentLoaded blocks the interface, and every remote fetch on
the start path has a fallback, so 2.2 s describes the build rather than that
morning's network. This is a panel restart with a warm backend and warm caches; a
first run with empty caches and a Premiere launch were not part of this
measurement.

### 2.2 Interactions

| Interaction | Measured | Date |
|---|---|---|
| Model switch, text-to-image model, 19 controls | 55.7 ms | 2026-09-01 |
| Model switch, 19-input video model, 90 controls | 50.7 ms | 2026-09-01 |
| Model switch, reference-to-video model | 25.7 ms | 2026-09-01 |
| Full Browse render, 1,233 model rows | 147.7 ms median, ~440 ms to painted | 2026-08-30 |
| Heaviest generation form, 19 inputs | 7.2 ms median | 2026-08-30 |

The model-switch figures come from performance markers in the shipping build and
are computation, not network.

**A returning model.** Selecting a model used before is the most repeated action
in the product. Measured 2026-09-01: its schema and fields came from local
storage on every switch, and no schema request fired. The only call that could go
out was a non-blocking pricing refresh for a model whose stored rate had aged out.

---

## 3. Long-running behaviour

**Memory.** Measured 2026-09-06, 30 seconds after opening the panel: 2,705 DOM
nodes, 345 event listeners and 12.7 MB of JS heap. Closing and reopening the
panel starts a fresh renderer process.

**Storage.** Every persistent store the panel writes is bounded, rotated or kept
on purpose. An unreadable store is set aside and recovered or regenerated rather
than breaking the panel, and a store written by a newer build is refused, not
overwritten. On the heavy-use development machine the whole data directory was
32.7 MB on 2026-09-06. What each stored category holds and how it is cleared is
in [Privacy and compliance](PRIVACY_AND_COMPLIANCE.md).

**Browser storage.** Caches give way before the editor's data does: when browser
storage runs short, cached data is evicted first, and if a write of the editor's
own data still fails, the editor is told.

**Kept on purpose.** Two things are never deleted automatically:

- **Backups taken before each migration** of the installed-model registry. A
  migration does not proceed if its backup cannot be written. A stale backup costs
  a little disk space; a backup deleted too early costs the only copy of the
  editor's models.
- **Cost history.** It is what an editor hands to a client. Clearing it is left
  to the editor, in Settings.

**Built not to grow with the catalogue:** browser storage, the schema cache, the
set of recurring timers, and the worker's catalogue sync, which runs once per
catalogue, not per customer.

**When the panel is hidden,** background work pauses. The exceptions protect the
editor: collecting a paid generation whichever tab is in front, finishing an
upload in flight, and keeping the local backend alive. The backend ends when the
panel that started it is gone, so a Premiere crash does not leave it running.
Automated checks at every commit hold these rules in place.

---

## 4. How the figures are kept honest

Our reviews keep a tally of their own corrections and their direction, and a byte
count is not accepted as a performance finding without a matching time
measurement.

---

← [README](README.md) · [Architecture](ARCHITECTURE.md) ·
[API optimisation decisions](API_OPTIMIZATION_DECISIONS.md) ·
[UXP migration](UXP_MIGRATION.md) ·
[Privacy and compliance](PRIVACY_AND_COMPLIANCE.md)
