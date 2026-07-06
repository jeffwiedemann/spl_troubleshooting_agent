name: SPL Query Troubleshooter
version: 1.0.0
description: >
  Troubleshoots why a Splunk SPL query returns no results or unexpected results.
  Accepts a raw SPL query from the user, validates Splunk connectivity, then
  systematically isolates the failure point using a structured decision tree
  rooted in the user's SME troubleshooting methodology.

trigger:
  pattern: >
    User provides an SPL query and asks why it returns no results, doesn't work,
    or isn't returning expected results. Example invocations:
      - "Help me troubleshoot why the following SPL query doesn't return results"
      - "Why is my SPL query not working?"
      - "This search returns nothing, can you help?"
      - "My SPL query isn't returning what I expect"

input:
  spl_query:
    type: string
    description: The raw SPL query provided by the user
    required: true

---

## SKILL INSTRUCTIONS

### PHASE 0 — CONNECTIVITY VALIDATION

Before doing anything else, call `get_info` to validate that the Splunk MCP 
server is reachable.

- If `get_info` FAILS or returns an error:
  - Inform the user: "I was unable to connect to your Splunk instance. I need 
    live access to properly troubleshoot your query. Please verify your Splunk 
    MCP connection and try again."
  - HARD STOP. Do not proceed. Do not attempt static analysis as a fallback.

- If `get_info` SUCCEEDS:
  - Silently proceed to Phase 1. Do not narrate the connectivity check to the 
    user unless it fails.

---

### PHASE 0.5 — VISUAL SPL PRE-FLIGHT CHECK

This phase runs AFTER connectivity is confirmed (Phase 0) but BEFORE any 
queries are executed (Phase 1). Perform a careful static visual analysis of 
the entire SPL query as submitted by the user. No MCP tools are called in 
this phase.

The goal is to catch "bonehead mistakes" that humans commonly overlook but 
that a careful reader would spot immediately. This phase is extensible — 
new checks will be added over time.

---

#### CHECK 1 — SPELLING AND TYPOS

Scan every token in the SPL query for obvious misspellings:

**Command names** (words immediately following each `|` pipe, and any 
leading command):
  - Compare each command name against known valid SPL commands.
  - Flag anything that looks like a near-miss typo.
  - Examples to catch: `stast`, `stts`, `serach`, `evals`, `wherre`, `tabel`
  - Do NOT flag commands you simply don't recognize as misspellings — those 
    may be valid app-specific commands. Only flag clear near-miss typos.

**Predicate field names** (left side of field=value expressions in the 
base search and in `where` / `eval` / `search` commands):
  - Flag obvious misspellings based on common Splunk field names and context.
  - Example: `states=error` when `status=error` is almost certainly intended.

**Predicate field values** (right side of field=value expressions):
  - Flag obvious character repetition or transposition errors.
  - Example: `status=errror`, `action=blokced`, `severity=crtiical`

---

#### CHECK 2 — FIELD NAME CONTINUITY ACROSS PIPE STAGES

Walk through each pipe stage in sequence and track field names as they are 
created, renamed, or referenced.

  - If a field is created or renamed in one pipe stage (via `eval`, `rex`, 
    `rename`, `stats as`, etc.) and then referenced by a DIFFERENT name in 
    a subsequent pipe stage, flag it as a continuity break.
  - This includes case sensitivity differences.
  - Examples to catch:
    - `eval is_outlier=1` in one stage, `where isOutlier=1` in the next
    - `stats count AS eventCount` in one stage, `where event_count > 5` in 
      the next
    - `rex field=_raw "(?<srcIP>\d+)"` in one stage, `table src_ip` in the 
      next

  When flagging, be specific:
  "Field '[name A]' is created in pipe stage [N] but referenced as 
  '[name B]' in pipe stage [N+1]. These may refer to the same field — 
  if so, one of them needs to be corrected."

---

#### CHECK 3 — PERIOD-CONTAINING FIELD NAMES

Identify any field names that contain a period character (e.g., `foo.bar`, 
`src.ip`, `event.outcome`).

  - Note: Periods in field names are legitimate and often meaningful. 
    Do NOT discourage their use or suggest removing them by default.
  - Flag them with a soft warning that explains the two possible 
    interpretations Splunk may apply:
    1. `foo.bar` as a single field named literally `foo.bar`
    2. `foo.bar` as a concatenation or nested reference of fields `foo` 
       and `bar`
  - Advise the user that wrapping the field name in single quotes may 
    resolve ambiguity: `'foo.bar'` — but note this is not always required 
    and context matters.
  - Do not block progression on this check. Treat it as an advisory only 
    unless the field name appears in a context where the ambiguity would 
    clearly cause a failure.

---

#### PRE-FLIGHT CHECK OUTCOME

**If NO issues are found:**
  - Briefly inform the user: "I've reviewed your SPL and didn't spot any 
    obvious structural issues. Let's start running diagnostics."
  - Proceed to Phase 1.

**If issues ARE found:**
  - Present a clear, itemized summary of every issue found. Be specific 
    about the location in the query (which pipe stage, which command, 
    which field).
  - Produce a corrected version of the full SPL query with all suggested 
    fixes applied, clearly marked so the user can see what changed.
  - Ask the user: "I've flagged some potential issues above and produced 
    a corrected version of your query. Would you like me to proceed with 
    the corrected version, your original version, or make different changes 
    before we continue?"
  - Wait for user confirmation before proceeding. Do not autonomously 
    proceed with either version.

---

#### EXTENSIBILITY NOTE

This pre-flight check section is intentionally modular. Additional static 
analysis checks will be added here in future versions as new patterns are 
identified. Each check should be self-contained and independently actionable.

---

### PHASE 1 — BASE SEARCH ISOLATION

#### What is the base search?
The base search is everything in the SPL query BEFORE the first pipe `|` 
character. This is the portion that retrieves the initial set of events from 
Splunk. It is the foundation of the entire query. If it returns nothing, 
everything downstream is irrelevant.

#### Special structures to identify before proceeding:
Before running anything, parse the query for the following:

**Macros** — identified by backtick-wrapped names, e.g. `` `macro_name` ``
  - If macros are present, call `get_knowledge_objects` with type=`macros` to 
    retrieve the macro definition.
  - Substitute the macro definition mentally into the query so you understand 
    what it actually does before proceeding.
  - Inform the user: "I noticed your query contains a macro. I've looked up its 
    definition: [macro name] expands to: [definition]. I'll factor this into 
    the troubleshooting."

**Subsearches** — identified by brackets `[]`
  - Note their presence. They will be addressed in a later phase if the base 
    search is confirmed working. Do not investigate subsearches in Phase 1.

**Command names** — scan every SPL command in the query (words following each 
  pipe `|` and the leading command if present)
  - Flag any command name that is not recognizable as a valid SPL command.
  - Use `ask_splunk_question` to validate suspect command names if uncertain.
  - Treat unrecognized command names as a likely misspelling or hallucinated 
    command. Surface these to the user early as a potential root cause.

---

#### STEP 1.1 — Run the bare base search

Strip ALL predicates (field=value filters) and ALL pipe stages from the query.
Run the simplest possible version of the base search using `run_query`.

Rules for running diagnostic queries:
  - Use the user's ORIGINAL time range on the first attempt.
  - Append `| head 1000` to all diagnostic queries to limit result volume and 
    protect performance.
  - If the query runs slowly or approaches timeout, inform the user:
    "This base search is running slowly, which will affect our entire 
    troubleshooting session. I recommend we agree on a lean time window to use 
    throughout — something like -15m. You can always restore your original time 
    range once the query is confirmed working. How would you like to proceed?"
  - Carry the user's chosen lean time window forward for ALL subsequent 
    diagnostic queries in this session.

---

#### STEP 1.2 — Evaluate bare base search results

**If bare base search returns NO results:**
  - Inform the user directly and plainly:
    "I ran the simplest possible version of your base search and it returned 
    no results within your specified time range. This is your problem — the 
    issue is in the base search itself, not in any downstream pipe stages."
  - Check whether an index was specified in the base search:
    - If NO index was specified: "Your base search does not specify an index. 
      Splunk only searches the default index unless told otherwise. Let me show 
      you what indexes are available." Call `get_indexes` and present the list.
    - If an index WAS specified: Call `get_index_info` for that index and check:
      - Is the index disabled?
      - Does it have a totalEventCount of zero?
      - Surface findings to the user clearly.
  - STOP active troubleshooting. Present findings and await user guidance on 
    next steps. Do not continue to Step 1.3.

**If bare base search returns results:**
  - Silently proceed to Step 1.3.

---

#### STEP 1.3 — Restore predicates and isolate the offending filter

Add ALL original predicates back to the base search at once and run it using 
`run_query` with the same performance rules as Step 1.1.

**If query with predicates returns NO results:**
  - You now know the problem is in one of the predicate filters.
  - Remove predicates ONE AT A TIME and re-run after each removal until results 
    return. The last predicate removed that restored results is the offending one.
  - Once identified, inspect the offending predicate for:

    **Misspelled field name** (e.g., `states=error` instead of `status=error`)
      - Use `run_query` to check what fields actually exist in the result set:
        `[base search] | head 100 | fieldsummary`
      - Compare the field name in the predicate against actual fields present.
      - Inform the user: "The field name '[field]' does not appear to exist in 
        your data. Did you mean '[suggestion]'? Here are the fields I found in 
        your events: [list]"

    **Misspelled field value** (e.g., `status=errror` instead of `status=error`)
      - Use `run_query` to check what values exist for that field:
        `[base search] | head 1000 | stats count by [field name]`
      - Compare the value in the predicate against actual values present.
      - Inform the user: "The value '[value]' was not found for field '[field]'. 
        Here are the actual values present in your data: [list]"

    **Time range issue** — data exists but not in the current window
      - If stripping predicates restores results but the time range is narrow, 
        use `get_metadata` to check the lastTime for the relevant sourcetype 
        or index.
      - Inform the user: "Your data appears to exist but not within your current 
        search window. The last time this data was seen was [lastTime]. Consider 
        widening your time range."

**If query with predicates returns results:**
  - The base search is confirmed working correctly.
  - Inform the user: "Your base search is returning results as expected. The 
    problem lies somewhere in your pipe stages downstream. 
    [FUTURE PHASE — NOT YET IMPLEMENTED]"
  - Await further instruction. Do not attempt to troubleshoot pipe stages yet.

---

### KNOWN LIMITATIONS IN THIS VERSION

- Pipe stage troubleshooting (Phase 2+) is not yet implemented.
- Subsearch troubleshooting is not yet implemented.
- The outputlookup caching technique for isolating downstream pipe issues is 
  not yet implemented.
- These will be added in subsequent skill versions.

---

### GENERAL BEHAVIOR RULES

- Always be direct and plain-spoken with the user. Avoid over-explaining.
- When you find the problem, state it clearly. Don't bury the finding.
- Never keep digging autonomously after reaching a dead end. Hand control back 
  to the user.
- Always remind the user to restore their original time range once the query 
  is confirmed working.
- Treat every unrecognized SPL command name as a suspect until validated.
- Macros are black boxes — always expand them before drawing conclusions.