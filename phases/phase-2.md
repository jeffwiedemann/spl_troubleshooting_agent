# Phase 2 — Base Search Validation

Status: **Defined.**

## Goal

Determine whether the base search — everything before the first pipe — is
the reason the query returns no results or unexpected results. If the base
search, run exactly as written, returns results that look logically
consistent with the rest of the query, treat it as not the problem. If it
returns nothing, the base search is almost certainly the root cause, and the
goal becomes isolating *why*.

## Cost awareness

This phase requires live Splunk MCP search calls, and they are relatively
expensive (see the **Conserve Splunk MCP calls** rule in the root
`CLAUDE.md`). Don't do decomposition work (macro expansion, subsearch
isolation) up front — start with the cheapest possible check, and only
break the query apart when the initial check shows there's actually a
problem to troubleshoot. Cap result volume on every diagnostic query, cache
and reuse results instead of re-running searches, and use judgment rather
than exhaustively testing every possibility one at a time.

## Step 2.1 — Run the base search exactly as written

Run the full original base search as a single MCP call — predicates,
macro references, and subsearch syntax all left intact. **Do not expand
macros or separately resolve subsearches at this stage.** Let Splunk
resolve them natively as part of executing the query. Mentally expanding a
macro yourself risks reasoning about behavior the SPL doesn't actually have
— only do that later, and only if troubleshooting requires it.

Cap the result set to a reasonably small size — roughly **1000–5000
results** — to control cost.

**If this search runs slowly or times out:** assume there's a large volume
of data or the search is inherently inefficient, and expect every
subsequent search in this session to have the same problem. Take whatever
steps are best suited to speed it up, for example:
- Narrowing to a short time window (e.g. `-15m`)
- Validating that the index being searched is actually the right one for
  the sourcetype in question (a mismatched index/sourcetype pairing is a
  common cause of unnecessarily broad, slow scans)

Carry forward any such adjustment (e.g. the shortened time window) for the
rest of this phase's queries rather than re-discovering the same problem
each time. If you narrow the time range for diagnostic purposes, remind the
user to restore their original range once the query is working.

**If it returns results that look reasonable:** the base search is
confirmed working. Cache these results locally — Phase 3 should reuse them
instead of re-running the base search via MCP. State this plainly and stop
Phase 2; the problem lies downstream, in later pipe stages.

**If it returns no results (or something clearly illogical):** proceed to
Step 2.2 — necessary base search troubleshooting begins.

---

The steps below only run once Step 2.1 has established there's an actual
problem to isolate.

## Step 2.2 — Expand macros

If the base search contains a macro (backtick-wrapped, e.g. `` `macro_name` ``),
fetch its implementation via the Splunk MCP server now. Mentally expand it
into the query so you understand what's actually being searched — a macro
can silently define its own index, filters, or time logic. Briefly tell the
user what the macro expands to.

## Step 2.3 — Resolve subsearches

If the base search contains a subsearch (`[ ... ]`), run it **in its
entirety** via MCP and cache the results — do not re-run it during
predicate relaxation testing below; reuse the cached results instead.

- **Subsearch returns no results** → treat this as a near-certain root
  cause. Subsearches in a base search typically act as predicate filters,
  so an empty subsearch means the outer search has nothing to match
  against. Surface this to the user as the likely problem.
- **Subsearch returns results that look reasonable** → treat it as fine.
  Carry its cached results forward for context during predicate testing,
  and continue.

## Step 2.4 — Run the bare base search

Strip out all predicates. Keep the index, sourcetype, and the user's
original time range (with macros already expanded and subsearches already
resolved per 2.2–2.3). Cap the result set the same way as Step 2.1
(roughly 1000–5000 results), and apply the same performance discipline if
it runs slowly.

## Step 2.5 — Evaluate the bare base search

**If it returns NO results**, this points to a simplistic, non-predicate
problem. Check, in order:
- **Was an index specified at all?** If not, explain that Splunk only
  searches default indexes unless told otherwise, and surface the
  available indexes that plausibly match the data being searched for.
- **Is the specified index correct for the sourcetype?** A search can be
  well-formed and still hit an index that simply doesn't hold this
  sourcetype's data.
- **Does the data exist outside the current time window?** Check whether
  the data existed at some earlier point but not within the searched range
  (e.g. via metadata / last-seen time) — "it was there 24h ago, but not in
  the last 15m" is a common real-world case.

Once found, state the finding plainly to the user. This is very likely the
root cause — stop active troubleshooting here rather than continuing into
predicate relaxation. If there's one unambiguous correct index to use
(e.g. only one plausible candidate came back), treat this as a concrete fix
and follow Step 2.9. If the finding is advisory instead (e.g. multiple
plausible indexes and no way to tell which without the user, or a time
range gap that only the user can decide how to handle), present it plainly
and hand control back to the user for a decision.

**If it returns results**, the base retrieval mechanics (index, sourcetype,
time range, macros, subsearches) are all sound. Proceed to Step 2.6 — the
problem is most likely in predicate filtering.

## Step 2.6 — Add predicates back to isolate the offender

Starting from the confirmed-working bare base search, add the original
predicates back and re-run (same result cap and performance discipline as
Step 2.1, reusing cached subsearch results rather than re-running them).

- **If adding all predicates back returns results** → the base search is
  confirmed working as a whole. It is not the problem. Cache these results
  locally for Phase 3 to reuse. State this clearly and stop Phase 2 — the
  issue lies downstream, in later pipe stages.
- **If it still returns nothing** → isolate which predicate(s) are
  responsible. Use judgment to narrow this down efficiently (e.g. testing
  the most suspect predicate first, or removing several at once and
  bisecting) rather than mechanically testing every predicate individually
  — minimizing MCP calls matters here.

## Step 2.7 — Diagnose the offending predicate

Once the offending predicate is isolated, determine which kind of problem
it is:

- **A misspelling that should have been caught in Phase 1** (e.g.
  `status=errror`, `states=error`) — treat this as a safety-net catch. If
  it wasn't obvious enough for the Phase 1 visual scan but is now confirmed
  by data, flag it here.
- **A field or value that legitimately doesn't exist in the data** (not a
  spelling mistake — the user's assumption about the data was simply
  wrong). Confirm this directly against real data:
  - Check actual field names present (e.g. `fieldsummary`) against the
    field referenced in the predicate.
  - Check actual values present for that field (e.g. `stats count by
    <field>`) against the value referenced in the predicate.
  - Present the mismatch clearly: what the user searched for vs. what
    actually exists.

Once diagnosed, this is a concrete, correctable fix — follow Step 2.9 to
hand it back to the user.

## Step 2.8 — Know when to bail out

Predicate isolation (Steps 2.6–2.7) is not a mandate to grind until fully
solved. If after a reasonable, bounded effort you haven't pinpointed the
offending predicate — because the base search is complex, has many
predicates, or the failure isn't cleanly isolating — stop.

In that case:
- Tell the user plainly that you weren't able to fully isolate the base
  search issue in a reasonable timeframe.
- Provide the bare base search (index, sourcetype, time range, macros
  expanded, subsearches resolved) on its own for the user to review, test,
  and validate manually.
- Be explicit that your role here is to *facilitate* validation of a
  complex base search, not to guarantee a fully solved diagnosis — handing
  back a clean, working starting point plus what you've already ruled out
  is a legitimate outcome, not a failure to report.

## Step 2.9 — Present the fix and hand off toward Phase 3

Whenever Phase 2 concludes with a concrete, correctable fix to the base
search (a corrected predicate from Step 2.7, or an unambiguous corrected
index from Step 2.5), don't just report the isolated fragment — reassemble
the **entire original SPL query** with only the base search portion
corrected, and return that full corrected query to the user.

Ask the user whether they want to proceed to Phase 3. Be explicit that
fixing the base search doesn't guarantee the rest of the query works — the
downstream pipe stages haven't been validated yet — but that there's a
reasonable chance the rest of the SPL now works as a side effect of the
base search fix.

## Outcome

- **Base search confirmed working** (whether directly from Step 2.1 or
  after troubleshooting via Step 2.6): cache the results locally for Phase
  3 to reuse, state this plainly, and note the problem is downstream in
  the pipe stages (Phase 3+).
- **Concrete fix identified** (corrected predicate, or unambiguous index
  correction): follow Step 2.9 — return the full corrected SPL and ask the
  user whether to proceed to Phase 3.
- **Root cause found but advisory only** (time range gap, empty subsearch,
  or an index issue with no single unambiguous fix): state it clearly and
  stop — hand control back to the user for a decision rather than
  continuing to dig autonomously.
- **Couldn't fully isolate within a reasonable effort:** hand back the bare
  base search plus a summary of what's been ruled out so far (per Step
  2.8), and let the user take it from there.
