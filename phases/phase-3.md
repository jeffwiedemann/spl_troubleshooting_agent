# Phase 3 — Downstream Pipe Stage Review

Status: **Defined.**

## Goal

With the base search confirmed working (Phase 2), visually inspect
everything after the base search — every downstream pipe stage — for
clear, obvious bugs. This is a static/visual review, similar in spirit to
Phase 1, but now grounded in real data: the base search results cached
during Phase 2.

## Cost awareness

This phase makes **no new Splunk MCP calls.** It works entirely off the
results already cached in Phase 2 plus reasoning about the SPL text
itself. If Phase 2 didn't end with a cached result set (e.g. it bailed out
per Step 2.8, or the user chose not to proceed with a fix), Phase 3 cannot
run as designed — flag this to the user rather than improvising new
searches.

## Check 1 — Field name/value mismatches against cached data

Compare every field name and field=value comparison referenced in the
downstream pipe stages (`where`, `eval` conditionals, `stats ... by`,
`table`, etc.) against what's actually present in the Phase 2 cached
results.

- Flag a field name referenced downstream that never appears in the cached
  results.
- Flag a specific value comparison that doesn't match any value seen in
  the cached results for that field.

**Important caveat:** the cached result set is a capped sample (roughly
1000–5000 events from Phase 2), not comprehensive. Before flagging
something, reason about which is more likely:
- A genuine mismatch — e.g. the referenced name/value is a near-miss
  variant of something actually seen in the cache (casing, typo, similar
  spelling) → high confidence, flag it as a likely bug.
- Simply an artifact of an incomplete sample — the field or value could
  legitimately exist in the broader dataset but just doesn't appear in
  this particular capped/time-limited sample → do **not** treat this as a
  confirmed bug. Note it as an open item to verify with live testing in
  Phase 4 instead.

## Check 2 — Command syntax review

Carefully review the syntax of every command used downstream — this is a
common place where SPL fails silently: syntax that's malformed but throws
no error, and simply produces no or wrong results. Check each command's
arguments, flags, and structure against correct SPL usage. This goes
beyond Phase 1's command-name-typo check — here you're validating that
commands you *do* recognize are being used correctly.

## Check 3 — Reason through fields created by each command

For each command in the pipeline, attempt to determine what new field(s)
it creates, renames, or modifies (e.g. `eval` creates a named field,
`stats`/`rex`/`rename` define new names).

- Where you can confidently trace the resulting field name, do so, and
  verify it's referenced correctly in later stages — this extends Phase
  1's continuity check with actual semantic reasoning about each command.
- Where you cannot confidently determine the resulting field (e.g. a
  complex or dynamic `rex` pattern, conditional `eval` logic), don't
  guess. Acknowledge the uncertainty explicitly and defer confirmation to
  Phase 4's live testing.

## Outcome

Apply the same discipline as Phase 1: **don't change SPL just to change
it.** Only flag something as a fix if it's a clear, obvious bug. Anything
lower-confidence — an ambiguous mismatch that might just be sample
incompleteness, or a field you couldn't confidently trace — is not a bug
to fix here; carry it forward as an open item for Phase 4 to confirm via
live testing.

- **Clear, obvious bug(s) found:** same hand-off pattern as Phase 2 — return
  the full corrected SPL for the user to review, and ask if they want to
  proceed to Phase 4 with the corrected version.
- **No clear bugs found:** note that the visual review didn't turn up
  anything conclusive (mentioning any lower-confidence open items worth
  keeping an eye on), and proceed to Phase 4 for live testing.
