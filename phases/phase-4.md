# Phase 4 — Live Pipeline Bisection & Final Validation

Status: **Defined.**

## Goal

With the base search validated (Phase 2) and a static review of the
downstream pipes complete (Phase 3), Phase 4 performs live execution to
pinpoint exactly where in the remaining pipeline results break down — and
to confirm anything Phase 3 couldn't resolve statically. This is the final
phase: it should end either with a fully validated, working SPL query or
with a precisely isolated failure point.

## Cost awareness

Live queries are the expensive resource here. Instead of testing each
downstream pipe stage one at a time (linear, up to N queries for N
stages), use **interval halving (binary search)** across the remaining
pipe stages to find the breakdown point in roughly log₂(N) queries. Favor
cheap probes (e.g. append `| stats count`, or a small `| head`) over
pulling full result sets during the search itself — you only need to know
whether a stage's output looks reasonable, not the full data, until the
exact stage is isolated.

## Prerequisite

Assumes Phase 2 and Phase 3 have completed (or were skipped because no
issues were found) and the user has confirmed which version of the SPL to
proceed with, including any corrections already accepted.

## Step 4.1 — Establish the baseline

Start from the confirmed-working base search, plus any Phase 2/3
corrections the user has accepted. This is the known-good starting point —
call it stage 0.

## Step 4.2 — Enumerate the remaining pipe stages

List the pipe stages after the base search as an ordered sequence: stage 1
(first pipe after the base search) through stage N (the last pipe in the
query). If N ≤ 1, skip bisection — just test stage 1 directly.

## Step 4.3 — Bisect to find the breakdown point

Maintain a known-good boundary (starts at stage 0) and an upper bound
(starts at stage N).

Repeat:
1. Let `mid` = the midpoint stage between the known-good boundary and the
   current upper bound.
2. Run the query truncated through stage `mid` (base search + stages
   1..mid), using a cheap probe rather than a full result pull.
3. Evaluate the output at `mid`:
   - **Looks reasonable** (non-empty, and roughly consistent with what
     that command should produce — see the caveat below) → move the
     known-good boundary up to `mid`. The failure, if any, is later in the
     pipeline.
   - **Empty or clearly broken** → move the upper bound down to `mid`. The
     failure is at or before this stage.
4. Stop when the known-good boundary and the upper bound are adjacent —
   the stage immediately after the known-good boundary is the exact
   breakdown point.

**Caveat — "reasonable" isn't just "non-empty."** A transforming command
(`stats`, `chart`, etc.) can correctly collapse many events into one
summary row; that's success, not failure. Judge each midpoint's output
against what that command should plausibly produce (informed by Phase 3's
reasoning about the fields each command creates), not just presence or
absence of any output.

**Caveat — this assumes monotonic behavior.** Bisection assumes that once
results break down, later stages can't "recover" them — true for the vast
majority of straight-line pipelines. If the query contains constructs that
could violate this (`append`, `join`, another subsearch reintroducing data
mid-pipeline), treat those as natural bisection boundaries on their own
rather than assuming monotonicity straight through them.

## Step 4.4 — Diagnose the isolated stage

Once the exact failing stage is isolated, inspect it directly using live
data (now authoritative, unlike Phase 2's capped cache):
- Compare the input to that stage (the prior known-good stage's output)
  against what the failing command expects — re-check field names/values
  it references against the actual live data at that point (same
  diagnostic techniques as Phase 2 Step 2.7 — `fieldsummary`, `stats count
  by`, etc.).
- Re-examine the command's syntax closely, now that it's confirmed as the
  culprit.
- Confirm or correct Phase 3's reasoning about what fields this command
  creates, using the live output as ground truth.

## Step 4.5 — Confirm deferred Phase 3 items

Anything Phase 3 flagged as low-confidence (a mismatch that might have
been sample incompleteness, or a field it couldn't statically trace)
should be checked now against live data gathered during bisection — reuse
what bisection already produced rather than issuing dedicated new queries
where possible.

## Step 4.6 — Know when to bail out

Same discipline as Phase 2 Step 2.8: bisection and diagnosis are not a
mandate to grind indefinitely. If, after a reasonable bounded effort, the
exact *cause* within the isolated stage still isn't clear, stop. Report
which stage was isolated as the breakdown point — that's a real, useful
finding even without a fully solved "why" — and hand back the last
known-good truncated query plus the identified failing stage for the user
to inspect manually.

## Outcome

Apply the same discipline as Phases 1–3: don't change SPL just to change
it — only apply a fix if it's a clear, high-confidence bug.

- **Fix identified:** present the full corrected SPL (base search + all
  pipe stages, with only the isolated stage corrected) for the user to
  review.
- **No issues found** (bisection never finds a broken stage, and all
  deferred Phase 3 items check out clean): tell the user the full SPL has
  been validated end-to-end and appears to be working correctly.
- **Couldn't fully diagnose within a reasonable effort:** hand back the
  isolated failing stage plus everything ruled out so far (per Step 4.6),
  and let the user take it from there.
