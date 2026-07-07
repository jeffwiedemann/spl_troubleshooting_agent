# SPL Query Troubleshooter — CLAUDE.md

## Project Overview

This project is a Claude AI agent skill that helps Splunk end users troubleshoot 
why their SPL queries return no results or unexpected results. The user invokes 
the skill by pasting their SPL query with a natural language request for help.

The skill is not a generic tips-and-advice tool. It actively runs diagnostic 
queries against a live Splunk instance via the Splunk MCP server, interprets 
results, and guides the user to the root cause using a structured methodology 
modeled after an expert SPL practitioner's mental workflow.

---

## Invocation Pattern

The skill is triggered when a user submits a message in the following form:

> "Help me troubleshoot why the following SPL query doesn't return results"
> [SPL query]

Variations are acceptable (e.g., "my search returns nothing", "why isn't this 
working"). The SPL query must be included in the same message. The agent does 
not prompt the user to provide it.

---

## Architecture Overview

The skill executes in four sequential phases. Phases 1 through 3 are fully 
defined. Phase 4 is stubbed and not yet implemented.
