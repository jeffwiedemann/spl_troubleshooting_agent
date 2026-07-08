# Phase 1 — Visual Scan & Validation

Status: **Defined.**

## Goal

Catch common, obvious SPL mistakes through static analysis alone, before
spending any Splunk MCP calls. This phase operates as a pre-execution
parser/validator — **no queries are run against Splunk in this phase.**

## Trigger

Runs immediately after invocation, directly against the raw SPL query as
submitted by the user. This is the first phase in the sequence.

## Checks performed

### Check 1 — Misspellings

Scan the query for obvious, high-confidence misspellings in:
- **Command names** — e.g. `stast` instead of `stats`
- **Predicate field names** — e.g. `states=error` instead of `status=error`
- **Predicate field values** — e.g. `status=errror` instead of `status=error`

Only flag clear near-miss typos, not unfamiliar-but-possibly-valid tokens
(e.g. app-specific commands or custom field names you simply don't
recognize).

### Check 2 — Field name continuity across pipe stages

Track field names as they're created or renamed in one pipe stage (via
`eval`, `rex`, `rename`, `stats ... AS`, etc.) and referenced in later
stages. Flag any discontinuity — most commonly a casing or naming mismatch,
e.g. `is_outlier` created in one stage but referenced as `isOutlier` in the
next.

This is a common, easy-to-miss failure mode: the query runs without error,
just silently matches nothing downstream of the mismatch.

### Check 3 — Period-containing field names

Identify field names containing a period (e.g. `foo.bar`). Treat this as an
**advisory, not a hard flag** — periods in field names are often deliberate
and meaningful, and should not be discouraged by default.

The concern: Splunk can interpret `foo.bar` either as a literal field named
`foo.bar`, or as an unexpected concatenation of separate fields `foo` and
`bar`. This ambiguity is genuinely difficult to detect with confidence. When
a period-containing field name is present, note the ambiguity to the user
and mention that wrapping it in single quotes (`'foo.bar'`) can help
disambiguate — without asserting there's definitely a problem.

## Outcome

**If issues are found** (Checks 1–3):
- Call out each issue found, specific about where in the query it occurs.
- Produce a corrected version of the full SPL query with the suggested
  fixes applied.
- Ask the user whether they want to proceed with the corrected version, the
  original version, or make different changes — before continuing to
  Phase 2. Wait for their answer.

**If no issues are found:**
- Note briefly that the visual scan didn't turn up anything, and proceed to
  Phase 2.
