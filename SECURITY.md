# Security

modelBridge ships as a Premiere Pro panel that runs on the customer's own machine,
alongside a local backend process and a hosted entitlement service. This document
describes how that surface is defended, what it deliberately does not claim, and how
security work is verified.

It describes behaviour. Exact endpoints, header names and formats are left out.
Statements about the plugin were last checked against the source the 1.0.0 installer
was built from. The hosted service's source is separate, and statements about it are
design statements.

---

## Design principles

1. **The server is the authority for entitlement state.** Entitlement is issued by
   the hosted service. It cannot be minted, extended or transferred by the client.
2. **Nothing is open by accident.** The local backend answers the panel and nothing
   else, and that boundary is audited.
3. **Unknown is not the same as invalid.** A failed check is never treated as proof
   that something is wrong with the customer.

---

## Entitlement integrity

Licence state is issued and signed by the licence service, and paid work starts only
with a valid licence for this computer. What that means for a customer:

- **A licence covers two computers, one of them active at a time.**
- **Offline is tolerated for 14 days.** A panel that cannot reach the licence service
  keeps working for 14 days since its last successful check before it stops starting
  paid work, and it never responds to an unreachable service by asking for the licence
  key again. Setting the computer's clock back does not extend the window.
- **Revocation is an operator action, not a release.** A refunded or revoked licence
  stops working on the next contact with the service, without shipping a new build to
  anyone.

---

## Failure behaviour is asymmetric on purpose

Two different unknowns are treated differently, deliberately:

- **Unknown entitlement blocks spending.** If the product cannot establish that a
  customer is entitled, new paid work is refused rather than allowed. Work that was
  already started is allowed to finish and be collected, so a customer is not charged
  by the provider for a result the panel then discards.

- **Unknown identity does not accuse the customer.** A network failure, an
  unreachable service, or an unreadable local value resolves to *indeterminate*, not
  to *invalid*. A paying customer with a bad connection is not told their key is
  invalid and is not asked to buy again. Only a positively established rejection
  produces a rejection message.

The same answer is used across the whole panel, so two screens cannot disagree about
the same customer.

---

## Local backend surface

The panel is supported by a local backend process on the customer's machine.

- **Loopback only.** It listens on the computer itself and is not reachable from the
  network.
- **The panel only.** Requests from web pages are refused, including DNS-rebinding
  attempts, so a page open in a browser cannot drive the local process. Responses can
  be read only by the panel.
- **File writes stay where they belong.** Output names are reduced to a bare filename,
  exports go to a fixed folder, and results saved into a project go to that project's
  folder.
- **Fetches on the editor's behalf stay on the public internet.** A link the agent is
  asked to fetch must resolve to public addresses, including after redirects. Local,
  private-network and cloud-metadata addresses are refused.
- **Smaller hardening.** External tools are started without a shell. Logs and error
  responses leave out file paths, media links and tool output. Feed content is
  sanitised before the panel shows it. Development features are off in a shipped
  build. The backend ends when the panel that started it is gone.

---

## Credentials

- Customers bring their own fal.ai and Anthropic API keys. The keys are never proxied
  through, or stored by, modelBridge's services.
- **Stored unencrypted, readable by the user's account only.** The keys sit in a file
  in the plugin's data folder, outside the signed extension folder, and in the panel's
  local storage. The file is written with owner-only permissions through an atomic
  replace, and an older, looser file is tightened at every start. The API keys are not
  held in the system keychain in 1.0.0. Anyone with access to the user account can read the keys.
- **The fal.ai key is sent only to fal.ai.** It is attached only to requests for
  fal.ai's own hosts, over HTTPS.

---

## Customer data

- Your project stays on your machine. What you send to a model goes from your machine
  to that provider under your own key. modelBridge's services are not in that path, and
  nothing about your footage is sent for entitlement purposes.
- **One feature sends result links to a modelBridge service.** *Live preview in mobile*
  is off until you open it. From then on the link to each finished result on fal.ai's
  servers goes to the preview service, so your phone can show it. The media itself does
  not. The read link is random and revocable, and the secret that allows writing to it
  never reaches the panel.
- **NDA mode is enforced in the backend, at the point where data would leave**, not
  only in the panel: timeline frames and the mobile preview are refused there.
- Error reports and usage measurements are optional and separate; what each carries is
  in [Privacy & Compliance](PRIVACY_AND_COMPLIANCE.md).
- Entitlement traffic carries the licence key, the installation's identifiers and a
  device name (platform, processor model and a random tag; since 2026-09-27 never
  the computer's network name), and the subscription facts the service returns —
  including the name and email held by the payment provider. It carries no prompt,
  media or project data.

---

## Updates and the installer

- **The installer** is signed with a Developer ID Installer certificate, notarised by
  Apple and stapled. The [release page](https://github.com/niklazhallberg/modelbridge-plugin-showcase/releases/tag/v1.0.0)
  gives its SHA-256 and the commands that check the signature.
- **Updates are never installed automatically.** The panel shows a notice with a link
  to an allowlisted HTTPS address, and the editor installs the update.
- **Over-the-air payloads are data, not code.** Error explanations, configuration,
  renamed-model lists and pricing supplements are fetched from this repository. Each is
  checked against a SHA-256 value pinned in the manifest before use. A mismatch, a
  missing pin or unavailable hashing rejects the payload and keeps the last verified
  copy or the one bundled in the extension.
- **Supported version:** the latest release. Requirements: Premiere Pro 23.0 or later,
  macOS 12 or later.

---

## How this is verified

- **Findings come from dated audits.** Each audit records what was examined, what held
  and what did not, so a claim can be traced to the pass that established it.
- **A fix ships with a test that fails without it.**
- **Public claims are checked against the code**, most recently for 1.0.0, and the ones
  that outran it were corrected here rather than defended.

---

## Stated limits

- **The panel is not sandboxed.** A CEP panel runs with the access of the user's
  account. No claim of sandboxing is made.
- **Other programs on the same account are out of scope.** Like any local process, the
  backend cannot defend against software already running under the same user account.

---

## Reporting

Security reports are handled before feature work. Please do not open
a public issue for anything security-relevant.

Contact: `info@modelbridge.app` — include what you found and how to reproduce it. We
will confirm receipt and tell you what we intend to do about it.

**In scope, in this repository.** The payloads published here are live infrastructure
rather than documentation: installed panels fetch them, and the channel fails closed on
an integrity mismatch, keeping the last verified copy or the one bundled in the
extension. Findings that would weaken that check are in scope, as are the data-access
and erasure paths described in the privacy material.

**In scope, elsewhere.** The plugin source is not in this repository, so an issue in the
panel, the local backend or the Premiere Pro integration cannot be reproduced from here
— but the surfaces this document describes are exactly those, and reports about them go
to the same address and are treated the same way. Say what you observed; we will
reproduce it on our side.
