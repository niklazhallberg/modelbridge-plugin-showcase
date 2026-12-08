# How modelBridge is built for reliability

modelBridge renders an interface for every model in the fal.ai catalog from that
model's own schema, and the catalog changes every week. A per-model fix does not
scale to that. What follows is the machinery that keeps a new model, a new schema
shape or a new code change from reaching an editor as a broken form, a refused
run or a wrong number.

Figures are dated, and those marked 1.0.0 were read from the source the 1.0.0
installer was built from. The plugin source is private; the files behind each
claim can be shown to a reviewer on request, and every figure here comes from a
run or a count that can be repeated.

| Area | What it catches | Where it runs |
|---|---|---|
| [Catalog verification](#1-the-catalog-is-verified-on-a-schedule) | a model whose schema does not resolve, or whose output cannot reach Premiere | Worker schedule, and CI twice a day |
| [Interpretation sweep](#2-every-field-of-every-model-through-every-layer) | two layers of the product disagreeing about one value | CI, after each catalog verification |
| [One answer per question](#3-one-answer-per-question-shared-by-every-layer) | the same question answered differently in different places | every layer, at runtime |
| [Parameter help](#4-parameter-help-coverage) | a field shipping with no explanation, or a help text inventing a number | commit, CI, docs build |
| [Guards](#5-guards-before-a-commit-a-push-and-a-release) | a known defect class re-entering the code | commit, push, release build |
| [Deploy provenance](#6-what-is-running-is-recorded-not-assumed) | "we think production runs X" | every deploy, on demand |
| [Licence simulator](#7-every-licence-state-replayed-before-release) | a licence state the panel renders wrongly | on demand, offline and in the live panel |
| [Live verification](#8-verified-in-the-real-panel-and-with-real-generations) | a finding that holds in source but not on screen | the running panel in Premiere |
| [Run-time behaviour](#9-at-run-time-a-paid-generation-is-not-lost) | a paid run lost to a dropped connection, a restart or a stalled upload | the panel and local backend, on the editor's machine |

---

## 1. The catalog is verified on a schedule

Two systems check the catalog independently, so neither one's outage hides the
other's.

**The Worker** picks up a new model the same day and schema-validates it before
it is announced in the panel. A model is treated as removed only once its absence
is confirmed, and a provider-side outage is never mistaken for removals.

**CI** runs a catalog verification twice a day. It classifies each model with the
same check the panel runs when a user adds a model, so the catalog verdict and
the install verdict cannot drift apart. Its requests to fal.ai are paced and back
off when fal.ai asks it to.

| Verdict | Meaning | 2026-10-21 | 2026-11-21 |
|---|---|---|---|
| Verified | the schema resolved and parsed | 1,225 | 1,172 |
| Prompt interface | live on fal.ai with a supported category, but its schema is unavailable. Offered with a prompt interface and re-checked regularly | 69 | 16 |
| Blocked | proven incompatible: the schema resolved and no output can ever carry a media URL | 8 | 12 |
| Pending | a transient failure, retried | 1 | 0 |

The rules that keep this honest:

- **Blocked means proven.** Timeouts, 5xx, 404s and schema-expansion failures are
  never grounds to block. An access refusal (401/403) is never escalated to
  a prompt interface: a schema the verifier may not read says nothing about whether a
  customer's key can run the model.
- **The stronger verdict wins.** When the Worker has validated a model itself, a
  later CI "pending" for the same model does not delete that approval. A CI
  "blocked" still does.
- **Ask fal.ai with the id fal.ai published.** An endpoint is always queried by
  the id the catalog gives it, so a missing schema is a statement about the schema
  and not about a string we invented.

**The monitoring is itself monitored.** The daily job pings an external dead man's
switch only after it succeeds, so a schedule that silently stops running raises an
alert. A separate step checks the Anthropic model ids the agent is pinned to against
their retirement dates, and treats a source it could not read as unverified, not as
clear.

## 2. Every field of every model, through every layer

A value the user picks passes through several layers before fal.ai sees it, from
the form that collects it to the local backend that sends it. When two of them
answer "is this value allowed?" differently, the user sees a form that says yes
and a run that fails, or a form that refuses a valid value.

An automated sweep runs every non-media field of every installable model through
each of those layers as shipped, and flags any disagreement.

Run on 2026-10-21: **1,289 of 1,294 installable models, 11,919 fields, 90,738 candidate
values, in about 70 seconds.**

It runs after every catalog verification. A new disagreement sends a
notification, and a sweep that could not run, or that read too few schemas to
mean anything, is reported the same way and never read as a clean result.

**Before and after the first full sweep (2026-10-21).**

| Disagreement | Before | After |
|---|---|---|
| The form accepts a value the backend refuses | 0 | 0 |
| The backend sends a value the schema rejects | 4,231 | 9 |
| Dual Mode refuses what the form accepts | 4,160 | 8 |
| A decimal in an integer field is sent unrounded | 2,072 | 0 |
| The form refuses what schema and backend accept | 6 | 6 |

The largest single finding was that a decimal typed into any of 2,072 integer
fields in 924 models passed the form and was refused by fal.ai. The baseline shipped
with 1.0.0 names one remaining row: a valid value refused on a single field.

## 3. One answer per question, shared by every layer

The catalog grows every week, and a new schema shape usually arrives on many models
at once. On 2026-10-21 one shape, a `duration` enum mixing a string with numbers
(`["auto", 5, 6, … 20]`), was on 16 fields in 16 models. A per-model
fix would have to be repeated for each model, and again for the next family.

Instead, each question — is this one of the field's options, is this number
allowed here, which fields are required — has one shared answer that every layer
uses, instead of each layer answering on its own. A value the schema refuses, such
as a decimal in an integer field or a value outside its bounds, is refused before
Generate is pressed, in the same words as the field's hint.

The sweep in section 2 is what checks that this holds: a layer that starts
answering on its own shows up as a new finding.

## 4. Parameter help coverage

Every input field a model exposes gets a plain-language explanation and, where the
topic deserves one, a link to a docs section. A check at every commit and at
release fails if help is removed from a field, or if a field is added in panel
code without it. Fields new in fal.ai's catalog are tracked until their help
lands.

**The parameter index.** Every field also gets a factual entry on
[docs.modelbridge.app/academy/parameter-index](https://docs.modelbridge.app/academy/parameter-index/),
rebuilt after each verification, so a field fal.ai added this morning has a
working help link before anyone has written a word about it.

**Drafted by AI, shipped by a person.** Claude drafts help for the most-used
uncovered fields. A draft is discarded unless its docs link and every number in it
are backed by the provider's own field data or the target docs section. Surviving
drafts are proposed for review, never merged automatically. A person reviews and
merges; the panel entry ships with the next release.

## 5. Guards before a commit, a push and a release

**Before a commit.** About thirty mechanical checks run. Each exists because a
defect of its kind once shipped or nearly did. Among them:

| Guard | Refuses |
|---|---|
| Docs links | a "Learn more" link the panel can emit that lands on a docs heading which does not exist |
| Render contract | a schema field shape the renderer does not know. An unknown shape is a failure, never a silent fallback |
| Cost terminology | cost wording that presents modelBridge's arithmetic as fal.ai's invoice |
| Over-the-air hashes | an over-the-air payload whose pinned hash no longer matches, which installed panels would silently reject |

**The guards are tested too.** Each guard case plants a violation the guard must
refuse and a clean input it must pass, against the real guard on the real tree. A
guard that has never been seen to fail is treated as a step, not a check.
Regression rows written for every finding fixed after a paid live generation test
run before every push and in CI.

**Test counts have one producer.** A published test count can only come from a
recorded run. A suite that does not report fails that run, and a ratchet refuses a
suite that was green going red without a written reason.

**Before a customer build.** A release build is refused unless it is built from a
clean, published state of the main branch, with a bundled ffmpeg that carries
everything the backend uses and an identity that matches the extension manifest.
The 1.0.0 installer, rebuilt 2026-11-25, is signed with a Developer ID Installer
certificate, notarised by Apple and stapled (checked 2026-11-25 with
`pkgutil --check-signature`, `spctl -a -vv -t install` and `xcrun stapler validate`).

## 6. What is running is recorded, not assumed

Every deploy of the panel and of the Worker records the commit it came from, and
a check compares what is running with that record. An answer of "cannot
determine" is never reported as a pass.

## 7. Every licence state, replayed before release

A customer can be in one of a set of licence states, from trial and active
through paused, unpaid, refunded, revoked and "this computer is not the active
one". Each state is designed and reviewed on all three surfaces where it appears:
the Generate tab, the Agent tab and Settings. Licence handling is described in
[Security](SECURITY.md).

A licence simulator replays those states, and the transitions between them, the
way the payment provider produces them, through the real licence service code in a
sandbox and on through the shipped panel code. Nothing touches production state
or the payment provider.

Run on 2026-10-21: **25 scenarios, each reaching its intended state with zero
findings, in about 15 seconds.**

Each state is then rendered into the running panel and all three tabs are
captured, which is how every state was reviewed. A test fails if a state has a
fixture and no way to display it.

## 8. Verified in the real panel, and with real generations

**On screen, not in source.** A claim about what an editor sees is checked in the
running panel inside Premiere. A suite that cannot report counts as a failure, so
a suite that never ran cannot read as green.

**With fal.ai, cheaply.** When a finding depends on what fal.ai itself does, we run
the cheapest real generation that settles it. On 2026-10-21 the sweep predicted that
fal.ai refuses a decimal in an integer field and a value off a `multipleOf` grid.
Two real requests confirmed both: refused before running with
`int_from_float` and `multiple_of`, at no cost. That is what justified refusing those
values before Generate rather than rounding them silently.

**Agent behaviour as a frequency.** Agent Mode behaviour is measured with repeated
runs of the same case, reported as a pass rate
and the number of distinct tool paths. A single run cannot tell a fix from chance.

## 9. At run time: a paid generation is not lost

Sections 1 to 8 are about what happens before a build reaches an editor. This one
is about what the shipped panel does when something goes wrong during a run. Read
from the 1.0.0 source.

- **Lost contact is kept apart from provider failure.** A status request that errors,
  or a dropped connection, is not shown as a failed generation. After a sustained
  loss of contact it is reported as lost contact that the editor can act on. The
  run stays recoverable.
- **A failure is final only when fal.ai says so for that request.** Error-shaped
  fields on a queued, running or completed status are not taken as proof. The rule
  was built from captured real responses and is tested offline.
- **Interrupted generations are resumed.** Each submitted request is recorded durably,
  holding metadata only, and is picked up again after a panel or Premiere restart,
  within a limit that a restart cannot extend.
- **Delivery is tracked per output, not per request.** An output that was saved and
  whose file has since disappeared is a different state from one never delivered, so
  a result is neither downloaded twice nor reported as present when it is gone.
- **Uploads are bounded by stall, not by elapsed time**, so a large clip on a slow
  connection is not cut off.
- **A silent agent reply is detected.** An Agent Mode reply that starts and then goes
  quiet, as after sleep or on a captive network, is reported as a connection error
  instead of waiting out a much longer request timeout.
- **Over-the-air payloads fail closed.** Each payload is checked against its pinned
  hash before use. A mismatch or a missing pin leaves the last verified or bundled
  copy in place.
- **A renamed model is migrated, not marked gone.** Known endpoint renames move an
  installed model to its new id, from a table that accepts only confirmed moves.
- **Dual Mode sends two prepared payloads under one authorisation**, and stops both
  if the inputs change in between.

---

← [README](README.md) · [Architecture](ARCHITECTURE.md) · [Security](SECURITY.md) ·
[Performance and load](PERFORMANCE_AND_LOAD.md)
