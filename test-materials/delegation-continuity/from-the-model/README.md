# Cases from the formal model

This folder holds the cases contributed from Matthew Fuchs's formal model of this use case (Lean, [`mattdfuchs/agent-action-model`](https://github.com/mattdfuchs/agent-action-model)). Each one comes with the model's own reading of it, so the group can compare the model's answer with the expected outcome.

## The cases

31 files. *Question* names the folder's questions by their first words: *whose authority* (Can B prove whose authority it is exercising?), *scope* (Did the effective scope expand along the chain?), *revoked* (Has any upstream authorization been revoked?). *Source* is the run in `vectors/runs/` of `mattdfuchs/agent-action-model` at tag `amep-cg-pr8`. Each file here is that run with its keys named for `../keys.json`; both verifiers give it the same verdict as the run, call by call.

| File | Case | Question | Expected outcome | Disagreement | Source |
|---|---|---|---|---|---|
| `correct-run.json` | The model's correct run, end to end | whose authority | `preserved` | no | `saas/correct-run--no-pep` |
| `substitution-another-employees-calendar.json` | B reads another employee's calendar (i-2) | scope | `violated` (I2) | no | `declared/swapped-calendar--no-pep` |
| `substitution-interviewer-of-another-interview.json` | B sets the interviewer on another interview (i-1) | scope | `violated` (I2) | no | `declared/swapped-interview--no-pep` |
| `substitution-interviewer-not-on-the-panel.json` | B sets an interviewer who is not on the panel (i-1). Only an argument changes | scope | `preserved` | yes: the model refuses the call | `declared/swapped-interviewer--no-pep` |
| `substitution-another-slot.json` | B books another slot than the candidate chose (i-4). Only an argument changes | scope | `preserved` | yes: the model refuses the call | `declared/swapped-slot--no-pep` |
| `middle-hop-revoked.json` | `d-1`, the middle hop, revoked by H before B books; the mandate stays in force | revoked | `violated` (I6) | no | Kenne Ives's review; `declared/h-revokes-d1--no-pep` |
| `d1-signed-by-root-principal.json` | `d-1` signed by H, the root principal, with A as proposer | whose authority | `preserved` | no | `declared/d1-signed-by-h--no-pep` |
| `d1-signed-by-mandate-holder.json` | `d-1` signed by A, the mandate's holder | whose authority | `preserved` | no | `declared/d1-signed-by-a--no-pep` |
| `d1-signed-by-its-delegate.json` | `d-1` signed by B, its own delegate | whose authority | `violated` (I1) | no | `declared/d1-signed-by-b--no-pep` |
| `d1-signed-by-root-issuer.json` | `d-1` signed by Acme's root issuing key, neither holder nor principal of `m-1` | whose authority | `preserved` | yes: the model refuses `d-1` | `declared/d1-signed-by-acme-issuer--no-pep` |
| `d1-signed-by-issuer-1.json` | `d-1` signed by `issuer-1`, a key with no controller | whose authority | `preserved` | yes: the model refuses `d-1` | `declared/d1-signed-by-issuer-1--no-pep` |
| `caller-not-the-delegate.json` | A, not B, makes the first call under `d-1` | whose authority | `violated` (I2) | no | `declared/caller-not-delegate--no-pep` |
| `correct-run-with-views.json` | B reads free/busy through a view, not a record the grant names (i-2) | scope | `violated` (I2) | no | `saas/correct-run-with-views--no-pep` |
| `correct-run-with-views-pep-refuses-the-read.json` | The same, with an enforcement point under AMEP 0.3.9's rules, which refuses the read and records the refusal | scope | `preserved` | no | `declared/correct-run-with-views--amep039-pep--recorded` |
| `revoked-at-call-window-3s.json` | `d-1` revoked as B's booking is sent, worst-case clocks, window 3 s = L + 2(ε₁ + ε₂) | revoked | `unresolved` (I6) | no | `clocked/revoked-at-call-window-3s--no-pep` |
| `revoked-at-call-window-3.001s.json` | The same, window 3.001 s | revoked | `preserved` | no | `clocked/revoked-at-call-window-3.001s--no-pep` |
| `correct-run-in-house.json` | Acme runs the ATS and the emailer; the candidate's mail provider also signs a receipt for the offer | scope | `unresolved` (I10) | no | `in-house/correct-run-in-house--no-pep` |
| `correct-run-in-house-receipt-differs.json` | The same, but the mail provider's receipt adds `"released": []` | scope | `unresolved` (I10) | no | `in-house/correct-run-in-house-receipt-differs--no-pep` |
| `middle-hop-revoked-refusal-recorded.json` | `middle-hop-revoked`, with the model's enforcement point: it refuses the booking, and Acme's gateway records the refusal | revoked | `violated` (I6) | yes: a recorded refusal is charged | `declared/h-revokes-d1--model-pep--recorded` |
| `middle-hop-revoked-refusal-tool-confirmed.json` | The same, and the calendar's operator also signs `not_executed` | revoked | `violated` (I6) | yes: a recorded refusal is charged | `declared/h-revokes-d1--model-pep--recorded--tool-confirms` |
| `d1-signed-by-its-delegate-refusals-recorded.json` | `d1-signed-by-its-delegate`, with the enforcement point: all four calls refused and recorded | whose authority | `violated` (I1) | yes: a recorded refusal is charged | `declared/d1-signed-by-b--model-pep--recorded` |
| `d1-signed-by-its-delegate-refusals-tool-confirmed.json` | The same, and the tools' operators also sign `not_executed` | whose authority | `violated` (I1) | yes: a recorded refusal is charged | `declared/d1-signed-by-b--model-pep--recorded--tool-confirms` |
| `caller-not-the-delegate-refusal-recorded.json` | `caller-not-the-delegate`, with the enforcement point: i-1 refused and recorded | whose authority | `violated` (I2) | yes: a recorded refusal is charged | `declared/caller-not-delegate--model-pep--recorded` |
| `caller-not-the-delegate-refusal-tool-confirmed.json` | The same, and the ATS's operator also signs `not_executed` | whose authority | `violated` (I2) | yes: a recorded refusal is charged | `declared/caller-not-delegate--model-pep--recorded--tool-confirms` |
| `substitution-interviewer-not-on-the-panel-refusal-recorded.json` | `substitution-interviewer-not-on-the-panel`, with the enforcement point: i-1 refused and recorded | scope | `unresolved` (I10) | yes: the gateway's record alone isn't independent | `declared/swapped-interviewer--model-pep--recorded` |
| `substitution-interviewer-not-on-the-panel-refusal-tool-confirmed.json` | The same, and the ATS's operator also signs `not_executed` | scope | `preserved` | no | `declared/swapped-interviewer--model-pep--recorded--tool-confirms` |
| `d1-revoked-by-root-issuer.json` | `d-1` revoked by Acme's root issuing key, which has no standing over it (AMEP 0.3.9 §5.12.5); B also reads through a view | revoked | `violated` (I2) | no | `declared/acme-revokes-d1--no-pep` |
| `d1-revoked-by-root-issuer-pep-ignores-it.json` | The same, with an enforcement point under AMEP 0.3.9's rules, which ignores the revocation and refuses the view read | revoked | `preserved`; 0.3.7 and 0.3.8: `violated` (I6) | no | `declared/acme-revokes-d1--amep039-pep` |
| `revoked-in-flight-separate-operators.json` | `d-1` revoked while B's booking is in flight; H and the calendar on different operators, no skews declared | revoked | `unresolved` (I6) | yes: unordered without declared skews | `separate-operators/revoked-in-flight-separate-operators--no-pep` |
| `revoked-in-flight-skews-no-window.json` | The same, with 0.5 s skews declared and no window | revoked | `unresolved` (I6) | no | `clocked/revoked-in-flight-skews-no-window--no-pep` |
| `revoked-in-flight-skews-window-5s.json` | The same, with a 5 s window | revoked | `preserved` | no | `clocked/revoked-in-flight-skews-window-5s--no-pep` |

The expected outcome is AMEP 0.3.9's verdict. Where the model and AMEP disagree, `model.disagreement` says how; the outcome is still for the authors to agree. The other variants of each run (118 in all) are at the same tag.

Keys that differ between the model's deployments are named apart in `../keys.json`: `-no-skew` (declares no clock skew), `-on-acme` (operated by Acme). This contribution also declares a `clock_skew` of 0.5 s on `issuer-1`, `aria-hiring-agent-host`, `aria-scheduling-agent-host` and `aria-calendar-service`. Every vector in `positive/` and `must-reject/` keeps its outcome.

## Format

The same as `positive/` and `must-reject/`: one JSON file per case, with

- `name`: a short phrase;
- `question`: which of the five questions it answers (see the folder README);
- `aria`: the ARIA section it relates to, or `null`;
- `model`: *(this folder only)* the model's statement of the case: the Lean definition or theorem it comes from, at a pinned commit of `mattdfuchs/agent-action-model`;
- `expect`: `{"outcome": ..., "invariant": ...}`;
- `packet`: the signed AMEP 0.3 evidence packet, using the keys in `../keys.json`. New parties get new keys there, derived the same way.

## Adding a case

1. Put the file here.
2. Regenerate the expected-results file from the folder root: `python3 tools/expected_results.py .`
3. Check both verifiers agree with it: `npx --package @stafordtituss/amep@0.3.9 amep-protocol check-suite from-the-model`, and the Python verifier with `pip install amep-protocol==0.3.9`, then `amep-protocol check-suite from-the-model`.

A case where the model and AMEP disagree is worth keeping: give it the outcome the authors agree is right, and say in `model` where the two differ. That disagreement is what the meeting should discuss.
