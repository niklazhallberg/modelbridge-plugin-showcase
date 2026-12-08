# Architecture

How modelBridge is built — design principles, how it works with its platforms, and how it stays trustworthy.

---

## System Design

modelBridge is a Premiere Pro panel, a local media backend and a cloud operations service. The panel handles UI and user interaction. The backend handles media extraction, uploads, and downloads. The cloud service monitors the AI model catalog, manages licensing, and delivers remote updates.

The parts are built to fail separately. An outage in the cloud service does not stop an editor's work: the panel runs on its last catalogue and verdicts. The local backend restarts itself after a crash. What generation genuinely needs is the local backend and fal.ai itself, and when either is missing the panel says which.

The cloud service runs autonomously — detecting new models, verifying them and deciding which ones the panel may offer, without manual intervention.

---

## Core Design Principles

**Adaptive.** Almost every model gets its interface generated at runtime from its own schema — no per-model code. A model that is live on fal.ai but whose schema stays unpublished is still offered, with a prompt-only interface, and upgrades itself to the full form once the schema appears. A small number of models carry a hand-tuned interface that ships with the plugin. This is how about 1,200 models (1,190 in the live catalogue on 2026-11-21) across 11 supported image, video, and audio generation or transformation categories are supported without plugin updates — and how a model that launched this morning is usually something an editor can run this afternoon. That is the difference between a live catalogue and a curated list.

**Usage-calibrated.** The plugin learns from usage. When a model rejects media, the constraint is remembered and enforced automatically on future attempts. Cost estimates improve as your metered usage accumulates. Generation time estimates appear after a few uses and converge toward your actual experience.

**Resilient.** User data survives cache clears, application updates, and plugin reinstalls. Installed-model data is backed up before every migration, and restored from the latest backup if primary storage comes back empty.

**Remotely updatable.** Error handling, endpoint changes and configuration are delivered over-the-air. When something changes in the AI ecosystem, the response ships without a plugin release and without user action.

**Defensive.** All external data is parsed defensively — invalid values are rejected before they reach business logic. Validation runs before every generation to prevent wasted API credits.

---

## Model Discovery & Availability

When a provider launches a new model, modelBridge detects it automatically — no one adds it by hand, and no plugin release is involved. A model whose schema verifies typically reaches editors the same day, not the same hour; one whose schema is not yet published takes longer.

**Independent verification, one verdict.** Every model in the supported categories is verified more than once, by independent checks, before an editor is offered it. Verification requires a real input schema, and refuses a model whose output can never carry a file. An inconclusive result never withdraws a model that has already been verified; only proof that it cannot run does. The verdict is one of four:

| Verdict | When | What the editor sees |
|---|---|---|
| **Verified** | the schema resolves with real inputs, and the output can carry media | listed in Browse with **Add**, announced in the news banner |
| **Held back** | the model is listed on fal.ai but its schema cannot be read yet | not offered yet; re-checked automatically |
| **Prompt interface** | still held back after repeated checks, and still live on fal.ai | listed with **Add**; installs as a prompt plus the media input its category implies, and upgrades to the full form once the schema appears |
| **Blocked** | proven incompatible, or excluded by hand | never offered |

A model found by typed search before any scheduled check has seen it is checked when the editor presses Add, with the same refusals — so no verdict from the cloud is the last word. A temporary API problem fails an add loudly rather than installing a degraded form.

```mermaid
%%{init: {"theme": "base", "flowchart": {"curve": "basis", "padding": 20, "nodeSpacing": 36, "rankSpacing": 44, "htmlLabels": true, "wrappingWidth": 280}, "themeVariables": {"fontFamily": "Arial, Helvetica, sans-serif", "fontSize": "14px", "primaryColor": "#f6f8fa", "primaryTextColor": "#1f2328", "primaryBorderColor": "#d0d7de", "lineColor": "#8c959f", "clusterBkg": "transparent", "clusterBorder": "#8c959f", "titleColor": "#8c959f", "edgeLabelBackground": "transparent"}}}%%
flowchart TD
    A["fal.ai publishes a model"] --> D["Verified independently,<br/>without manual work"]
    D --> F["Verified or prompt interface<br/><i>offered in the panel</i>"]
    D --> Y["Blocked<br/><i>proven unusable, never offered</i>"]
    F --> M["Checked against known limits<br/>before anything is spent"]
    M --> N["Generate, preview,<br/>import to the timeline"]
    N --> O["Each run teaches<br/><i>limits, cost and timing</i>"]
    O -.-> M

    classDef step fill:#f6f8fa,stroke:#d0d7de,stroke-width:1px,color:#1f2328
    classDef ok fill:#dafbe1,stroke:#4ac26b,stroke-width:1px,color:#116329
    classDef stop fill:#ffebe9,stroke:#ff8182,stroke-width:1px,color:#a40e26
    class A,D,M,N,O step
    class F ok
    class Y stop
```

---

## Scale

| | |
|---|---|
| Supported AI models | About 1,200 models (1,190 in the live catalogue on 2026-11-21) across 11 supported image, video, and audio generation or transformation categories — see [README.md](README.md) |
| Catalogue verification | Re-verified twice a day. On 2026-11-21: 1,172 verified, 16 offered through a prompt interface, 12 blocked. Figures in [RELIABILITY.md](RELIABILITY.md) |
| Agent Mode tools | 135 (counted 2026-11-24), each with its own schema |
| Panel codebase | About 229,000 lines of JavaScript and CSS (counted 2026-10-23), plus the ExtendScript host layer and the local backend |
| Documentation site | 91 pages across guides, reference, Academy, and legal (counted 2026-11-24), plus a parameter index generated from the live catalogue |
| Automated tests | Offline and live-panel test suites, plus catalogue audits and end-to-end import tests against a live Premiere |
| Built by | One developer — structured for team onboarding and handover |

---

## Development Practices

**Structured documentation.** Extensive internal documentation — architecture, conventions and behavioural rules — lets a new developer orient within the codebase.

**Test coverage.** Automated suites cover error translation, cost estimation, form generation from schemas, and timeline import, plus catalogue-wide audits of how every model's inputs are classified.

**Conventions and rules.** Every error must go through the translation layer — no raw API output reaches users. Every data migration must create a backup first. Every bug fix must check for the same class of problem elsewhere in the codebase.

**Release process.** Cloud updates are integrity-checked (SHA-256) before deployment. Plugin releases ship as a signed, notarised macOS `.pkg`. The first, 1.0.0, is attached with its SHA-256 to this repository's [v1.0.0 release](https://github.com/niklazhallberg/modelbridge-plugin-showcase/releases/tag/v1.0.0).

---

## Platform Integration

### fal.ai

modelBridge integrates with fal.ai at multiple API levels — not just the generation endpoint.

**Model catalog.** The plugin consumes fal.ai's model listing and search, its category classification, and its per-model schemas, and treats the catalog as a live data source: new models, schema changes, and retirements are detected and handled automatically. The Trending order in Browse is not a fal.ai signal; it comes from public model rankings. Why the product is built on the whole catalogue rather than a hand-picked subset is set out in [Why fal.ai](https://docs.modelbridge.app/why-fal-ai/).

**Pricing.** Cost estimates draw on three sources only: fal.ai's official pricing API, a curated pricing table that ships with the plugin, and the editor's own metered history. Nothing is scraped.

**Storage and language models.** Media is uploaded to fal.ai's own storage. When no Anthropic key is set, the prompt rewrite (Enhance) runs on fal.ai's language-model endpoint, on the editor's own fal.ai key.

**Errors.** Both of fal.ai's error formats are parsed, including structured constraint data and the provider's retry verdict. Documented error types map to specific user-facing copy; an unrecognised type falls back to a generic message rather than raw output. When a billing error and an input error arrive together, both are shown, so one does not hide the other.

**Resilience to API changes.** A new model, and every parameter it declares, needs no release. A temporary API issue does not stop an installed model from generating. A renamed endpoint is migrated to its new id, and a retired one is confirmed absent from the catalogue before anything is removed.

### Consuming the fal.ai API in production

**The schema is the interface.** Every generation form on the automatic path is rendered from the model's own schema. The form follows what the schema declares, not what a field's name suggests; composite inputs such as start and end frames, masks and reference sets are laid out as what they are; and a model whose output can never carry a file is refused before it can be installed. An input the classifier does not recognise is shown as an explicitly labelled fallback field, never a silent bare text box, so its failure mode is a visible field rather than a paid-for malformed request. A schema can change with no revision marker, so changes are detected by the plugin and the form is rebuilt.

**A status word is not the whole status.** Live runs showed that a terminal failure can arrive on a status other than FAILED. The plugin is built around that:

- **Failure is concluded only from provider evidence.** Ending a run that is still live is the worse mistake.
- **An unknown status renders as unknown, never as progress.**
- **"Generating" carries a freshness requirement.** A run that has gone too long without an understood response shows an explicit checking state, with when contact was last confirmed.
- **No clock ends the wait.** A long video run can legitimately outlast any deadline. A watch ends when the run finishes, when the editor cancels, or after a sustained loss of contact — and then points to the fal.ai dashboard, because the charge may be real even when delivery is not. A run interrupted by a Premiere restart resumes watching on the next panel open.
- **"Not sent" and "unconfirmed" are different answers.** A run that ended before anything reached fal.ai never counts as spend. A submission fal.ai never confirmed is marked as possibly charged.
- **Cost settles after the fact.** A cancelled or failed run, or a success without a usage count, is re-read from fal.ai for several days and priced from the count fal.ai then reports.
- **The provider's retry verdict decides** what the editor is told. Nothing is resubmitted automatically.

**The dollar is a derivation, and every label says whose.** A result carries a usage quantity, never a dollar, and the unit is each model's own convention. The product's cost labels map one-to-one onto what backs that specific number:

| Label | Backed by |
|---|---|
| **Metered $X** | fal.ai reported a usage quantity for this run — the dollar is that quantity × the known rate |
| **Calculated $X** | the run finished without a quantity modelBridge can price — the dollar is modelBridge's own formula |
| **Estimated $X** | pre-run, fal.ai's published price for this model applied to your settings |
| **Rate** | pre-run, for a model priced per block of tokens — the rate is shown, not a total |
| **Learned ≈$X** | pre-run, from your own metered history with this model |
| **From $X** | pre-run, fal.ai's lowest published price for this model — a floor, not a prediction |
| **No price** | no source qualifies, so no number is shown |
| **Metered / Calculated (failed run)** | post-run — the run failed, but fal.ai reported usage for it or reported it completed, so it is counted as spend |
| **Charged, amount unknown** | post-run — fal.ai reported usage in a unit modelBridge has no rate for, so the count is shown and no amount |

No label presents a figure as fal.ai's invoice. Where no source qualifies, the product shows "No price" rather than an approximation. The reasoning is in [COST_SIGNALS.md](COST_SIGNALS.md).

**What the panel knows before you spend.** Selected media is checked against the model's declared and learned limits — dimensions, duration, file size, aspect ratio — and a failing clip is refused with the reason on the thumbnail ("Video too long (21.6 s, max 20 s)") before any request leaves the machine. Few models declare their limits in machine-readable form, so a validation rejection teaches the limit once, and the same mistake does not cost money twice. A learned limit never overrides a declared one.

How often modelBridge asks of each service it depends on is in [PERFORMANCE_AND_LOAD.md](PERFORMANCE_AND_LOAD.md).

### Agent Mode

Agent Mode is a natural-language layer on top of modelBridge's Premiere Pro integration. Editors describe what they want in plain language; the agent reads the timeline, plans the operation, executes edits, and reports back. It runs on the editor's own Anthropic API key, but it isn't a general chatbot bolted onto Premiere:

- **Wired into the Premiere toolkit.** 135 tools (counted 2026-11-24) read timelines, edit clips, run quality checks and deliver, all from plain language.
- **Knows where Premiere's scripting stops.** When an operation is outside what Premiere's scripting can do, the agent says so and gives the manual step.
- **Checks its own work.** Edits to the timeline's shape are re-read from the real timeline after they run, and when a change can't be confirmed the agent says so instead of reporting success.
- **Honest by design.** It says plainly when something genuinely can't be done, and never guesses at a cause it can't see.
- **Scopes its answers to what it read.** Tools that sample rather than read everything report what they could not read, so the agent does not give a confident verdict over an unread item.
- **Cannot spend money by itself.** A generation requested in chat is staged, validated and returned with a cost estimate. Firing it requires a button the agent can only ask for, and the click refuses if the model or the media changed since approval. The gate is code on the click path, not an instruction in a prompt.

**What Agent Mode can do today.** Timeline introspection, clip editing (move, trim, split, delete), property adjustment (scale, position, opacity, speed, Lumetri), effect and transition management, track and sequence operations, LUT scans and batch color operations, multi-platform export (Instagram / TikTok / YouTube / Twitter / X / LinkedIn / Facebook), silence analysis with a cut list and, on the editor's go-ahead, a new sequence assembled from the kept ranges with the working sequence left untouched, quality-control inspection, and direct handoff into modelBridge generation flows.

**Available models.** Claude Haiku 5.5 (default, fast + cheap) and Claude Sonnet 5.5 (deeper reasoning). Editors can switch at any point in a conversation.

**Privacy.** Conversations are sent directly to Anthropic's API using the editor's own key. modelBridge's servers do not store, log, or relay conversation content. Chats are kept on the editor's own computer, per Premiere project, until the editor deletes them or 30 days after last use. Absolute media paths are replaced with session-scoped references before anything is sent; filenames still travel, and a few kinds of path travel as written. The exact boundary is in [PRIVACY_AND_COMPLIANCE.md](PRIVACY_AND_COMPLIANCE.md).

### Adobe Premiere Pro

modelBridge is a deep Premiere Pro integration, not a standalone panel that happens to run inside the application.

**Timeline interaction.** The plugin reads and writes to the active sequence — clip selection, track identification, In/Out points, playhead position, and sequence metadata. Generated media is placed on the correct track, at the correct timecode, with frame-accurate positioning. An extend-video result that confidently matches its source clip is placed as only the new footage, directly after that clip; otherwise it imports like any other result. When an image model needs a still and a video is selected, **Capture frame** takes the frame at the playhead.

**Source Monitor.** Results can be opened in Premiere Pro's Source Monitor for full-resolution evaluation, and editors can import only a marked In/Out range.

**Media awareness.** Clip properties from the timeline are used for validation, media extraction, and context-aware import decisions (replace in-place vs. insert at playhead vs. route to audio track).

---

## Operational Infrastructure

The cloud operations service runs on an edge runtime and is stateless by design. If it is unavailable, the panel keeps working with cached catalog, pricing and model data, and refreshes silently when the service recovers. The operator gets instant alerts for urgent licensing and catalogue events and one daily report on customers, usage, health and catalogue movement.

The local backend binds to localhost, restarts itself after a crash, and if it stays unreachable the panel shows a clear status message with a manual restart option.

### Self-running systems

- **Catalog pipeline.** The full fal.ai catalog is re-read several times a day. A model with a broken or unpublished spec is held back and promoted automatically once it becomes usable. A disappearance is confirmed over several complete checks before a model is marked gone, an implausibly large disappearance is treated as an API fault, and a model that returns is listed again automatically.
- **Plugin-side health checks.** Installed models are re-checked quietly in the background. Renamed endpoints are migrated silently. A model gone from complete catalogues is surfaced with a one-click cleanup; a partial catalogue never convicts anything.
- **News feed.** New models are announced once they can actually be added, as compact banners with one-click install, alongside operator notices.
- **OTA updates.** Error documentation, error copy, endpoint migrations and remote configuration are verified against a pinned hash before they are applied, and the channel fails closed to the last verified or bundled copy.
- **Self-learning validation.** A limit a model enforces but never declared is remembered and enforced before the next attempt, survives a cache clear, and you're told once that it was learned.
- **Cost and time learning.** Cost and time estimates sharpen from your own runs, and a learned cost estimate that goes unused long enough retires rather than going stale.
- **Background generation recovery.** If Premiere Pro restarts during a generation, watching resumes on the next panel open.
- **Model insights.** Every model card says what the model is good at, in an editor's terms.
- **Capability badges.** HD, 4K, audio, LoRA support and extendable duration, mostly derived from the model's own spec, so new models mostly arrive labelled.
- **Licensing.** Licences are signed, revalidated regularly, and tolerate short outages on our side. Trials, renewals and other status changes are handled without user action, with the same wording on every surface.
- **Exchange rates.** Costs display in multiple currencies, with the rate stored per generation for accurate retrospective reporting.
- **Visibility-aware work.** When the panel is hidden, non-critical background work pauses.
- **Anonymous error telemetry.** Unrecognized errors produce anonymous reports (error type and source from a fixed list, HTTP status, whether it was retryable, plugin and Premiere version, platform — no message text, model, prompt, path, URL, key, timestamp or personal data). Shown switched on in the setup guide; nothing is sent before Continue is pressed, and it can be switched off there or at any time in Settings.
- **Support.** Over 700 hand-written parameter explanations behind ⓘ icons; a field without one links to a parameter index rebuilt from the live catalogue. About fifty documented error types (53 in the published error documentation, 2026-11-14) link to troubleshooting pages.

---

## Data Architecture

All user data — saved models, settings, generation history, cost logs, and learned constraints — is stored locally on the user's machine. None of it is stored on modelBridge servers. Generated media is downloaded directly from fal.ai to a local project folder.

The cloud operations service stores catalog state and licensing state (subscription status, device identifiers). It does not store user-generated content, prompts, API keys, or personal information beyond what is provided during license activation — or in a bug report or rating you explicitly choose to send.

API keys are stored locally and transmitted only to their own provider directly — the fal.ai key to fal.ai, the Anthropic key to Anthropic — never to modelBridge infrastructure.

Full data architecture, retention policies, and third-party data flows are documented in the [Privacy Policy](https://docs.modelbridge.app/legal/privacy-policy/).

---

## Security & Privacy

User API keys never transit modelBridge infrastructure. The update channel is read-only and carries no user data.

A licence check carries the information needed to validate product access and support device management, including a device name made of the platform, the processor model and a random four-character tag (for example "macOS · Apple M2 Pro · 3f9a"). Since 2026-09-27 the device name no longer contains the computer's network name; a device activated by an earlier build keeps its old name, which did, until it is activated again. Licence checks are not used to transfer creative project content.

The local backend is not exposed to the network. Optional error reporting and usage measurement are shown switched on in the setup guide and can be switched off before anything is sent, or later in Settings.

For the data inventory, GDPR measures, subprocessor list, and retention policies, see [PRIVACY_AND_COMPLIANCE.md](PRIVACY_AND_COMPLIANCE.md) and the [Privacy Policy](https://docs.modelbridge.app/legal/privacy-policy/).

---

## Scalability

Each installation runs its own panel and local backend, so there is no shared server that becomes a bottleneck as the user base grows. The cloud service's workload is bounded by the size of the catalog, not by the number of users. OTA files are static, served from a global CDN. Generation runs on each editor's own fal.ai account, so the limits that apply are that account's, not a shared modelBridge quota. See [Known Limitations](https://docs.modelbridge.app/reference/limitations/).

---

## Dependencies & Licensing

The modelBridge codebase — panel, design system, cloud operations service, schema-driven interface generation, cost estimation, self-learning validation, error handling, OTA infrastructure and all documentation — is proprietary. Part of Agent Mode's Premiere Pro control tools are vendored from the open-source `leancoderkavy/premiere-pro-mcp` project (MIT); see [NOTICE.md](NOTICE.md) for attribution.

| External service | Role | License / Terms |
|---|---|---|
| fal.ai API | AI model generation, schema, pricing, catalog | Commercial API — user authenticates with their own key |
| Lemon Squeezy | Merchant of Record: subscription billing, license validation | Commercial SaaS |
| GitHub raw content | OTA delivery, each file verified against a pinned hash | Public CDN — read-only, no user data sent |
| Anthropic API | Agent Mode, and Enhance when an Anthropic key is present | Commercial API — user authenticates with their own key |
| Cloudflare Workers | modelBridge's own service: licence checks, catalog monitoring, news feed, support reports | Operated by modelBridge |

| Local runtime | Role | License |
|---|---|---|
| Node.js + Express | Local backend server | MIT |
| FFmpeg / FFprobe | Media extraction (video frames, audio, metadata) | LGPL — bundled as LGPL-only builds, invoked as external processes |
| Sharp | Image processing (thumbnails, format conversion) | Apache-2.0 |
| libvips | Image processing library used by Sharp | LGPL-3.0-or-later (dynamically linked, user-replaceable) |

FFmpeg and FFprobe ship as **LGPL-only builds**, invoked as separate processes and never linked. The macOS binaries are built from source with network support compiled out, so the bundled macOS binary has no network code in it at all. No Windows build ships today — the product is macOS-only. Each binary's origin, configure string and SHA-256 ship inside the extension, so the claim is checkable without trusting this document; the no-network guarantee covers the bundled macOS build only. In every case ffmpeg is invoked on local file paths only. The full subprocessor list is in [PRIVACY_AND_COMPLIANCE.md](PRIVACY_AND_COMPLIANCE.md).

---

## Platform

UXP migration is planned and active; CEP is verified working in Premiere Pro 26.x (full chain measured on 26.3.2, 2026-09-01). See [UXP_MIGRATION.md](UXP_MIGRATION.md).

---

## Further Reading

- [What is modelBridge](https://docs.modelbridge.app/what-is-modelbridge/) — product overview and comparison
- [Schema-Driven UI](https://docs.modelbridge.app/features/schema-driven-ui/) — how the adaptive interface works
- [Cost Estimation](https://docs.modelbridge.app/models/costs/) — confidence tiers and pricing sources
- [Self-Learning Validation](https://docs.modelbridge.app/reference/self-learning/) — how constraints are learned and enforced
- [Error Handling](https://docs.modelbridge.app/troubleshooting/how-errors-work/) — translation pipeline and user-facing messages
- [Privacy Policy](https://docs.modelbridge.app/legal/privacy-policy/) — full data architecture, GDPR/CCPA/LGPD compliance
- [Terms & Conditions](https://docs.modelbridge.app/legal/terms-and-conditions/) — IP, liability, AI Act positioning
- [Compatibility](https://docs.modelbridge.app/reference/compatibility/) — supported platforms and requirements
- [Known Limitations](https://docs.modelbridge.app/reference/limitations/) — honest list of current constraints
- [Built for reliability](RELIABILITY.md) — catalogue verification and deploy provenance, with measured figures
- [CEP → UXP migration](UXP_MIGRATION.md)
- [Privacy & Compliance](PRIVACY_AND_COMPLIANCE.md) — data inventory, GDPR measures, subprocessor list
