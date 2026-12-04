# What a provider's billing signals tell an integration — and where counting stops

**Measured on modelBridge's own fal.ai account, 2026-08-25 to 2026-09-05.** Each
finding below was observed in live runs on that account over that window. Where a line
rests on something fal.ai wrote rather than on a measurement, it says so. The
account-specific evidence — request identifiers, amounts and ledger rows — is kept in an
internal record rather than published here.

These findings are why modelBridge labels every cost figure with where it came from, and
shows "No price" where nothing can be counted before the run.

No one can state the cost of a run before it runs. modelBridge shows an estimate, labels
its source, and improves it from the editor's own completed runs.

## 1. The usage count arrives with the result, not with status

A run's usage count is reported on the **result** fetch. Status responses do not carry
it.

Consequence: an integration that stops reading once a run reports completion never learns
what the run used.

## 2. The result stays readable for days, which makes settlement after the fact possible

The result, and the count on it, can be fetched again days later with the same ordinary
key that submitted the run. Measured repeatedly across several models; the counts matched
the values recorded on the day in every case.

Consequence: a row that could not be priced when the run ended can be priced later from a
count the provider still serves. Retention beyond the window we measured is unmeasured,
so the product does not depend on it.

## 3. A cancelled run can complete and be charged anyway

A cancel request accepted while a run was in progress returned success, and the run
completed and was charged regardless. fal.ai's own documentation says a cancelled
in-progress request "may still complete". This was one run on one model; whether other
models stop earlier is unmeasured.

Consequence: an accepted cancellation is not "no charge". A cancelled run is checked
again afterwards, and counted as spend if the result then reports usage.

## 4. The unit count is not always derivable from the request

For some models the billable quantity cannot be predicted from the form the user filled
in — nothing in the request implies it, and for some models the unit only exists once the
run has finished.

Consequence: for those models there is no honest number before the run. modelBridge shows
"No price" beforehand, and afterwards prices the row only where the provider's own rate
applies to the unit reported; otherwise it shows the count with no amount.

## 5. A count of zero is not proof of no charge, and an accepted submission is not an accepted input

A zero usage count is not treated as proof that nothing was charged. And a deliberately
invalid request was accepted by the queue with a request id, then failed validation — so
a successful submission is not evidence that the input was valid.

## 6. The per-request amount is not available to a generation key

Position: a credential that can see per-request amounts has a scope considerably wider
than generating, which is more than a plug-in should hold on a user's behalf, so
modelBridge does not ask for one. A Metered amount is therefore the count fal.ai reported
multiplied by fal.ai's published rate for that unit. Every other amount is modelBridge's
own calculation and is labelled as such. No amount is a copy of an invoice.

## 7. Published prices can change without notice

fal.ai's Terms of Service, read 2026-09-05: *"All prices on the Sites are subject to
change at any time without notice, and any new pricing will be posted to the Sites."*
This is fal.ai's statement, not a measurement — no price change was observed on this
account.

Consequence: a rate stored in an integration has a shelf life, which is why every curated
rate carries the date it was last verified. Once that date is too old, the figure is still
shown, but labelled as a starting price that is due for a re-check, not as an estimate.

## What this page deliberately does not claim

- A notice period for price changes: the terms say "without notice", and nothing here
  measured a change.
- That results stay readable indefinitely, or that every model stops on cancel: one
  measurement each, stated as such above.
- Anything about the provider's invoice: no line in the product shows one, because no
  signal available to an ordinary key carries it (§6).
- A characterisation of how fal.ai bills.

---

← [README](README.md) · [Architecture](ARCHITECTURE.md) · [Performance and load](PERFORMANCE_AND_LOAD.md) — how often we
ask of the API · [API optimisation decisions](API_OPTIMIZATION_DECISIONS.md) — what we chose
not to build
