# CEP → UXP: where this migration stands

Adobe has announced that CEP is retired at the end of 2029. For Premiere Pro, new
CEP submissions end in December 2027 and CEP is disabled by default from December
2028 ([Adobe's September 2026 announcement](https://blog.developer.adobe.com/en/publish/2026/09/investing-in-the-future-of-creative-cloud-extensibility-uxp-comes-to-our-flagship-applications)).
modelBridge 1.0.0 is a CEP panel and keeps working on Premiere versions that run
CEP. This document says where the migration stands, what we will not ship a UXP
beta without, and which of our earlier public statements we have corrected.

Every figure is dated: these are measurements of a moving codebase, not properties
of it. Anything we have not measured is marked as unmeasured, not estimated.

## How to read this document: five classes of claim

A migration document mixes things that are true in different ways.

| Class | What it means | How it can be wrong |
|---|---|---|
| **[SOURCE]** | A fact about our own code, produced by search over the tree on a stated date | It rots. The codebase changes weekly, so a figure is a reading, not a property |
| **[PLATFORM]** | A statement Adobe publishes about UXP, quoted from Adobe's own material | It can be superseded, and we can have read it wrong or read a stale page |
| **[ASSUMPTION]** | Something about the UXP runtime we have *not* verified, inferred from documentation, from third parties, or from the CEP behaviour we know | It can simply be false. We have not run it |
| **[PROTOTYPE]** | Work that would settle an assumption, which we have not done yet | It does not exist yet, and no conclusion may rest on its expected result |
| **[DEPRECATED]** | A claim we published that measurement or a later reading has falsified | It is here to be retired, not believed |

A [PLATFORM] row is a statement about what Adobe said on a date, never about what
is true now. No UXP API has been exercised for this document.

---

## 1. Where the adapter work stands  — [SOURCE]

The strategy has been to put platform-specific calls behind adapters inside the
CEP codebase, so the migration becomes a swap of implementations instead of a
rewrite of everything that touches them. At 1.0.0 (2026-11-24), path
construction, opening external URLs and provider key storage are fully behind
adapters; host calls, file access and browser storage are still in progress.

Some of the work is not an adapter swap. We expect the local media processing to
run as a separately installed companion application under UXP — an [ASSUMPTION]
until Adobe's APIs settle it — and much of that application already exists: a standalone backend, a signed and notarised
installer, and user data kept outside the extension folder. Some of the agent's
timeline operations have no supported UXP path yet; the core generation path —
generate, import, place on the timeline — does not depend on them.

## 2. What we got right  — [SOURCE]

These were decisions made for other reasons, mostly to stop recurring bug classes,
that turned out to be migration groundwork.

- **A machine-checked load order.** A commit fails when one panel script depends
  on another that loads after it.
- **One resolver per question.** Questions that used to be answered in several
  places have one implementation each, so a port re-verifies each once.
- **One error pipeline.** Every user-facing error passes through one translator
  and one renderer, so a change in how UXP surfaces behave lands in one component.
- **Backup before migration.** Migrations of the installed-model list write a
  backup of the whole list first.
- **A newer file is never overwritten.** A versioned store written by a newer
  build is refused, not overwritten — the behaviour needed while a CEP and
  a UXP build read the same data.

## 3. Corrections

Three [PLATFORM] statements we published were wrong and were corrected on
2026-11-16 against Adobe's announcement and reference pages: the support window
(we had read it as CEP removal around November 2026), `localStorage` (we had
written that UXP has none), and bundling (we had written that it is required).
All three had made the migration sound harder or more urgent than it is.

## 4. No-Go criteria for our UXP beta  — refusals, not claims

We will not ship a UXP beta while any of these is true. They are written as
refusals so that a slipping date cannot quietly become a lowered bar.

1. The core path — select a clip, generate, import, place on the timeline — does
   not work end to end on both macOS and Windows.
2. The companion application fails to launch or loses its connection without a
   recovery path a non-technical user can follow.
3. Data migration loses any irreplaceable customer data: installed models,
   credentials, licence state or cost history.
4. Licence migration consumes an additional device slot without explicit consent.
5. Any operation the product advertises has no working UXP path, including its
   error, timeout and Stop behaviour.
6. Startup, responsiveness, memory or media-processing time is worse than the
   budgets set from the CEP baseline before the beta.
7. The Windows path is unverified on real hardware, including installation, media
   extraction, import and behaviour after an application restart.

## 5. What the platform has said, and what we measured

**The support window.** [PLATFORM] Adobe's September 2026 announcement places CEP
retirement at the end of 2029, with new CEP submissions for Premiere ending in
December 2027 and CEP disabled by default in December 2028. The announcement also
says ExtendScript is not affected by this transition. The schedule we plan
against is that one.

**CEP works today, measured.** [SOURCE] On 2026-09-01, against **Premiere Pro
26.3.2**:

| Step | Result |
|---|---|
| Panel loads and renders | works |
| Local backend spawns and answers its health check | works |
| A generation runs end to end | works |
| Result imports to the timeline through the ExtendScript bridge | works |

On 2026-10-21 the panel was loaded and running in **Premiere Pro 26.5.1** (CEP
12.0.1) and its backend answered its health check; no generation was run for that
check. This is one version on one platform on one machine. It says nothing about
Adobe's intent and does not buy time.

### Deprecated — public statements that are superseded

Earlier versions of this repository overstated how soon CEP would be removed and
how limited UXP is (on `localStorage`, bundling and launching processes), and
quoted adoption figures that are no longer published. Those statements are
retired; the schedule above is the one we plan against.

---

## In summary

The CEP build keeps working through Adobe's schedule: new CEP submissions until
December 2027, and December 2028 before CEP is off by default. The adapter work
is well along, much of the companion application already exists, and what remains
depends partly on platform APIs we track. The beta ships only when every No-Go
criterion above is cleared.

*Last measured against the 1.0.0 source, 2026-11-24. Platform statements last read
2026-11-16.*

---

← [README](README.md) · [Architecture](ARCHITECTURE.md) — the CEP system this migration starts from
