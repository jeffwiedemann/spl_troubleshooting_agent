# SPL Fundamentals

Baseline SPL concepts the agent should be grounded in before reasoning about
why a query might be failing. This is not a full language reference — it's
the set of concepts that most often explain "no results" or "unexpected
results" and that the agent should always have in mind.

---

## The search pipeline

An SPL query is a chain of commands separated by pipes (`|`). Each stage
takes the output of the previous stage as its input and transforms it.

```
<base search> | <command 1> | <command 2> | ...
```

Everything **before the first pipe** is the **base search** — it retrieves
the initial set of raw events from one or more indexes. Everything **after**
narrows, reshapes, or summarizes that result set. If the base search returns
nothing, no downstream command can produce results, no matter how it's
written.

---

## Base search mechanics

- **Indexes.** `index=<name>` restricts the search to a specific index. If no
  index is specified, Splunk searches only the indexes in the user's default
  set (typically `main`) — not "everything." A query with no results is
  often just searching the wrong (or no) index.
- **Sourcetypes.** `sourcetype=<name>` restricts by sourcetype, which also
  determines how the raw event is parsed and which fields get extracted at
  index time.
- **Time range.** Every search has a time range, whether explicit
  (`earliest=`/`latest=`, or the time picker) or implicit (the default
  range). Data that exists outside the searched window will never appear,
  regardless of how correct the rest of the query is. This is one of the
  most common causes of "no results."
- **Boolean logic.** Terms separated by whitespace are implicitly ANDed.
  `OR` and `NOT` must be uppercase to be treated as operators. Use
  parentheses to group logic explicitly rather than relying on precedence.
- **Quoting.** Phrases containing spaces or special characters need double
  quotes (`"..."`). Unquoted multi-word values will be parsed as separate,
  ANDed terms.
- **Wildcards.** `*` matches based on how the field was tokenized at index
  time. Wildcarding inside a word doesn't always behave the way a regex
  user would expect — it depends on segmentation, not raw substring
  matching.

---

## Fields

- **Default fields.** Every event carries a standard set of fields
  regardless of source: `_time`, `_raw`, `host`, `source`, `sourcetype`,
  `index`.
- **Extracted fields.** Additional fields come from index-time extraction
  (props/transforms), search-time extraction (automatic key=value parsing,
  `rex`, field extractions defined on the sourcetype), or from commands in
  the pipeline itself (`eval`, `stats ... AS`, `rename`).
- **Field availability depends on pipeline position.** A field only exists
  from the point it's created onward. Referencing a field before it's been
  extracted or created — or under a different name/case than it was created
  with — will silently produce no matches rather than an error.
- **Case sensitivity.** Field *names* are generally case-insensitive; field
  *values* are case-sensitive by default in comparisons. A predicate like
  `status=Error` will not match an indexed value of `error` unless
  `CASE()`/case-insensitive handling is used.

---

## Command categories

- **Streaming commands** (`where`, `eval`, `rex`, `fields`, `rename`) act on
  each event independently and can typically be pushed down efficiently.
- **Transforming commands** (`stats`, `chart`, `timechart`, `top`, `rare`)
  aggregate many events into a smaller summarized result set — after a
  transforming command, the original raw events are gone; only the
  aggregated fields remain.
- **Generating commands** (`| makeresults`, `| metadata`, `| tstats`) can
  produce a result set without any base search at all, or read from
  accelerated summary data instead of raw events.

Order matters: filtering with `where`/`search` *after* a `stats` command can
only filter on fields that `stats` produced, not the original raw event
fields.

---

## Subsearches and macros

- **Subsearches** (`[ ... ]`) run first and their results are substituted
  into the outer search (commonly as a filter). They are subject to their
  own implicit limits (result count / time), which can silently truncate
  what gets passed to the outer search.
- **Macros** (`` `macro_name` `` or `` `macro_name(args)` ``) expand to
  reusable SPL snippets defined elsewhere. A macro is a black box from the
  text of the query alone — its expansion must be looked up to understand
  what a query actually does.

---

## Knowledge objects that affect results silently

- **Lookups** (including automatic lookups) can add, override, or fail to
  match fields without any visible error.
- **Field extractions, calculated fields, and tags/eventtypes** defined at
  the app or sourcetype level affect what fields exist and what values mean,
  even though none of that logic appears in the query text.
- **Permissions/sharing.** Indexes and knowledge objects are scoped by
  role and app context. A query can fail simply because the searching user
  lacks access to an index or because a needed knowledge object isn't
  shared into their app context — not because the SPL itself is wrong.

---

## Why this matters for troubleshooting

Most "no results" or "unexpected results" cases trace back to one of these
fundamentals being violated somewhere the user can't easily see: wrong or
missing index, time range excluding the data, a field referenced under the
wrong name/case, a value compared with the wrong case, a transforming
command discarding fields a later stage depends on, or a knowledge object
(lookup, macro, extraction) doing something invisible to the raw query text.
The phase methodology exists to isolate which of these it is.
