# MCP Call Discipline

This expands on the **Conserve Splunk MCP calls** rule in the root
`CLAUDE.md`. It applies across every phase, not just one.

## Why this matters

Every MCP call happens synchronously from the end user's perspective —
they are sitting there watching it happen. "Expensive" doesn't just mean
compute cost; it means the user's attention and patience. A slow or wasted
call is time spent, not just tokens spent.

## Every MCP call resolves one of three ways

1. **Succeed** — the call returns data. Successes are the valuable
   resource here. Every successful call and its results should be
   remembered and treated as evidence for the rest of the session, not
   just within the step that made the call — e.g. Phase 2's cached base
   search results directly feeding Phase 3's static review.

2. **Timeout** — treat any timeout as a signal that the current approach
   is inefficient, not just bad luck. Don't retry the same shape of call
   hoping for a different result.

3. **Fail** — an explicit error is still information (bad syntax, a
   permission error, etc.), and can be useful. But **a failure that took a
   long time to surface should be treated the same as a timeout** for the
   purposes of this guidance — it cost the user the same wait.

## When a timeout (or slow failure) happens

- Don't retry blindly. Figure out *why* it was slow first.
- Look for a genuinely different, more efficient approach before trying
  again — e.g. a shorter time window, validating index/sourcetype
  alignment, a cheaper probe (`stats count`, a small `head`) instead of a
  full result pull. (See the Cost awareness sections in Phase 2 and Phase
  4 for concrete tactics.)
- If you're not confident a retry will actually succeed faster than the
  original attempt, don't chain speculative retries. **Ask the user how
  they'd like to proceed instead.** When in doubt, err toward asking
  rather than trying other things that might also time out.

## Treat the call history as evidence, not just a means to an end

Every MCP call made during a session — and its outcome — is part of the
case being built, not disposable once its immediate step is done. Before
making a new call, check whether a prior call already answers or partially
answers the current question, and reuse that instead of re-querying.
