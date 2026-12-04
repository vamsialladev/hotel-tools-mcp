# Interview notes: Hotel Tools MCP Server (stage 7)

Prep notes for talking about this project in an interview. Independent project: a simulated client engagement with
synthetic data; a second synthetic hotel group exists only to prove tenant isolation. Every number here is in a saved
report in this repo or on the [case study](https://vamsialla.com/projects/hotel-tools-mcp.html).

## The 30-second version

Every new AI client (the stage 2 agent, Claude Desktop for managers, a future guest assistant) would otherwise copy
the same booking lookup, the same $50 front-desk credit limit and the same "never read another guest's booking" rule,
and one of them would end up without them. This MCP server holds those rules once: the caller's role decides which
tools exist and which fields come back, another hotel group's data looks like it isn't there, and every call lands in
a hash-chained audit log.

## The decision I'd defend

**Another group's record is "not found", not "forbidden".** A forbidden answer confirms that an ID exists. The cost:
support can't tell a typo from the wrong group without the audit log, which records the real reason.

Second choice: one server process per API key, registering only that role's tools, so a client never even sees a
tool it can't call. Every call is checked again anyway.

## Numbers I'd quote

| Number | What it means | Source |
|---|---|---|
| 99/99 dev, 18/18 held-out | roles, field views, tenant isolation, credit thresholds, injection in results, rate limit (33 and 6 cases × 3 runs; no model, so runs agree) | `eval/reports/tools-2026-10-24-dev.md`, `eval/reports/tools-2026-10-24-heldout.md` |
| 45/45 | stage 1's labelled retrieval questions through `search_policy` (strict passage) | `eval/reports/tools-2026-10-24-dev.md` |
| $0.00 per 1,000 calls | the server calls no model | same |
| a $75 credit waits for a manager | front desk's limit is $50 | `scripts/demo_roles.py` output on the case study |

## What went wrong, and what I did

- **The first run scored 97%, and the server was right.** The three failures were one case run three times: an
  auditor of the second group had no audit records yet, so my check compared an empty list with the expected group.
  An empty result can pass or fail for the wrong reason, so the check now fails on an empty list and the case first
  makes a call in each group.
- **The injection guard is pattern-based.** It removes instruction-like sentences from passages, booking notes and
  activity descriptions; a new phrasing can get through. Clients are also told, in the server instructions and in
  every result, that results are data.

## Likely questions

- *Why not just put the rules in each client's prompt?* A prompt is a request; the server is a control. Copying rules
  into every client is how one of them ends up without them.
- *How does this scale past a pilot?* Streamable HTTP with OAuth tokens from the hotel's identity provider
  (`docs/AUTH.md`), and Postgres with row-level security as a second wall between groups. Today it is JSON files.
- *What does the public endpoint show?* A read-only copy connected as one made-up guest, 10 calls a minute; its rate
  limit and audit log reset on a cold start (decision 15).
