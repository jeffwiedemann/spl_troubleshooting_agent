# User Preferences

Preferences the user has set for how this agent should behave. When a
preference below is undecided, ask about it once; once set, follow it
without re-asking. The user can change any of these at any time just by
saying so — update the value here when they do.

## Show SPL before execution

**Current value: Yes — always show the query text before running it.**

Before executing any Splunk MCP tool call that runs a query (`run_query`,
`mcatalog`, etc.), display the actual SPL/search text being executed in a
code block in the response, not just as a tool-call parameter. The user
shouldn't have to open/inspect the tool call to know what's being run
against their Splunk instance.
