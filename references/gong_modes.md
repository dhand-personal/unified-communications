# Gong queries through the MCP

Which Gong MCP tools to call for each kind of request. Tool details, access types, and setup are in `references/catalog.md`'s Gong entry. Everything here is based on Gong's published docs and hasn't been tested against a live Gong workspace.

## Rules for every Gong query

- **Always pass an explicit date range.** `search_conversations` and `research_conversations` default to the last 30 days. This skill defaults to 90 days (see `SKILL.md`, "Answering a query" step 1). Say which window was used.
- **Resolve names to IDs first.** Use `search_crm_entities` for accounts and deals and `search_person_entities` for people. If more than one plausible match comes back ("Acme Corp" and "Acme Systems", two people named Jordan), ask which one. Don't pick by recency.
- **Label every item.** `get_transcript` output is a transcript. Anything from `ask_account`, `ask_deal`, `generate_brief`, or `research_conversations` is an AI synthesis, even when it quotes excerpts.
- **Check access.** If only `ask_account`, `ask_deal`, `generate_brief`, and `get_session_context` are present, the connection is shared access: summaries only, no call search, no transcripts. Say so in the answer.
- **More than one workspace?** `get_session_context` lists them. Ask which one if it isn't clear.

## Account

**When:** the person names a company ("what's the latest on Acme").

1. `search_crm_entities` to get the account ID. Ask if there's more than one match.
2. `search_conversations` filtered to that account and the date range. This returns call metadata only.
3. Pick the calls the question needs. For a history or timeline, the metadata plus a synthesis may be enough: `ask_account` or `generate_brief` with `includeSources: true`, labeled as a synthesis. When the question needs what was actually said ("what did they say about pricing," a call to score, a quote), call `get_transcript` for each relevant call and page through to the end.
4. Zero calls: say so plainly, and mention the person may not have access to every call on the account (personal access).

## Deal

**When:** the person names or refers to a deal ("the renewal," "Northwind's POC").

Same as Account, but resolve the deal with `search_crm_entities` and filter `search_conversations` by deal, or use `ask_deal`. If the phrasing doesn't pin down one deal, list the account's deals and ask which.

## Rep (calls a person was on)

**When:** the person names a rep without an account ("Jordan's calls last month").

1. `search_person_entities` to resolve the rep. Ask if there are several matches.
2. `search_conversations` with the rep as a participant and the date range. This catches calls the rep attended, not only ones they hosted; the host is in the results if the person wants hosted calls only.
3. Fetch transcripts only for the calls the question needs.

**Access caveat:** with personal access, a manager sees only the calls their own Gong seat can see. If the list looks short, say that it may be limited by their Gong permissions, not that the rep had fewer calls.

## Topic ("has pricing come up")

**When:** the question is about a subject across calls.

- **Default:** `research_conversations` with the question, the date range, and the account, deal, or person it's about, plus `includeSources: true`. It returns an AI-written answer with excerpts and call IDs. It can take up to 120 seconds. Label it as a synthesis, and say it picks relevant excerpts with AI; it is not a word-for-word search, so it can miss a passing mention.
- **When an exact mention matters** (a specific competitor name, a product code, a quote): narrow with `search_conversations`, then read each call with `get_transcript` and check the text yourself. Tell the person how many calls were read. Keep this to a small set; ask before reading more than about 10 calls.
- Emails: `research_conversations` can include email excerpts. Full email threads aren't returned by Gong's MCP.

## Saving transcripts to files (small batch)

**When:** the person wants transcripts as files rather than read inline.

1. Find the calls with `search_conversations` and show the list (title, date, participants).
2. Confirm the count before fetching. Up to about 10 calls per request. If they want more, say that Gong's MCP returns one transcript at a time, so large exports aren't practical here, and suggest narrowing the window or the filters, or using Gong's own export.
3. For each call, call `get_transcript` and page to the end.
4. Write one plain-text file per call to `./unified-communication-output/gong/`, named `YYYY-MM-DD_<call-title>_<call-id>.txt`. Start each file with the call details from the first page (title, start time in UTC, duration, participants, linked accounts and deals), then the transcript with speaker labels as Gong returns them.
5. Write `manifest.md` in the same folder listing each file, its call ID, and any call that failed or came back empty. Report the folder path and the count.

## When to ask

- "Pull Gong calls" with no account, deal, rep, or window: ask which.
- A name that could be a company or a person: ask.
- Never run a broad pull with no scope. A default window is fine; a default scope is not.
