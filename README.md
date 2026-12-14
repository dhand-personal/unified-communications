# Unified Communication

A [Claude Skill](https://docs.claude.com) that consolidates a person's sales and business communications, email, call and meeting transcripts, CRM activity, and pasted notes, into one queryable history by account, person, or topic, instead of checking five tools separately.

Ask it things like:

- "What's the history on the Acme account?"
- "Has pricing come up with Jane Doe in the last quarter?"
- "Pull the discovery calls for the Northwind deal."

It pulls from whatever you actually have connected, Gmail, Gong, HubSpot, Salesforce, Zoom, OneNote, Nooks, or anything else you name, and is explicit about which sources it actually queried versus which ones aren't set up yet. It also hands the same history to other Claude Skills that need account or contact context, without you having to ask for it directly.

## Why this exists

Two rules drive everything else in this skill:

1. **Prefer full transcripts over summaries wherever the source allows it.** An AI-generated summary is someone else's compression of what was said, and it can miss the detail you actually need.
2. **Never claim a source is active when it isn't.** This skill is meant to be shared, and whoever runs it may have a completely different set of tools connected than you do. It only reports what's actually confirmed live in that session, not what's merely possible.

Gong works through Gong's official MCP connector only. There is no Gong API path and no API keys to set up. The connector can return verbatim transcripts (`get_transcript`, one call at a time) as well as AI summaries, and the skill labels which is which. A few things to know:

- **A Gong admin enables it once, then each person signs in.** Per Gong's docs, you need a paid Gong seat and a Claude Pro, Max, Team, or Enterprise plan.
- **You see only what your own Gong seat can see.** A manager sees only the calls their Gong permissions allow, not every call on the team.
- **Shared access gives summaries only.** If your admin set up shared access instead of personal access, transcripts and call search aren't available.
- **Topic questions use Gong's AI.** "Has pricing come up" is answered with AI-picked excerpts, not a word-for-word search. When an exact mention matters, the skill reads the transcripts of a small set of calls.
- **Saving transcripts to files is small-batch.** Up to about 10 calls at a time. Large exports aren't practical through the MCP.

## Setup

The first time you use it, the skill runs a short interview: it asks which tools you actually use for work communication, checks what's genuinely connected in your session, and records the result. Nothing more happens automatically after that; you can always say "add Zoom" or "what's connected right now" later without repeating the whole interview.

If you choose a source that needs its own API key (for example Microsoft 365 or OneNote through Microsoft Graph), the skill walks you through setting the credential yourself as an environment variable on your own machine, for both Mac/Linux and Windows. It never asks you to paste a raw API key, secret, or token into the chat, and it never types one into a command on your behalf.

## What's inside

```
SKILL.md                              the skill's instructions
references/
  catalog.md                          every supported source: what it gives you, MCP vs API, setup notes
  schema.md                           the common record format every source's results get normalized into
  gong_modes.md                       which Gong MCP tools to call for account, deal, rep, and topic queries, and small-batch transcript saves
scripts/
  manage_config.py                    reads/writes the per-user connector config
```

## Known limitations, and where I'd appreciate feedback

I built and stress-tested this skill's logic through a wide range of simulated setups, mocking API responses and running the actual scripts against synthetic data to check the mode-routing, config, and error-handling logic. What I have **not** done yet is run it against live Gong, Salesforce, Zoom, OneNote, or Nooks connections, so I can't personally vouch for how it behaves against those real accounts.

**Gong in particular has not been tested live.** The Gong instructions were written from Gong's published MCP documentation ([tools](https://help.gong.io/docs/gong-mcp-server-tools), [overview](https://help.gong.io/docs/about-gong-mcp-server), [setup](https://help.gong.io/docs/enable-supported-ai-tools-for-gong)), checked December 2026, not from calls against a real Gong workspace.

Specific things worth testing if you try this against your own tools:

- Gong's MCP tools against a real Gong connection: finding calls by account, deal, and participant, paging through `get_transcript`, and what a manager actually sees for a rep's calls.
- Gong with shared access, where only the summary tools should appear.
- Any CRM auto-logging setup (Einstein Activity Capture, HubSpot's sales email tracking) where the same email or call might get counted twice.

If you run this against a live setup and something breaks or reads wrong, I'd genuinely appreciate an issue or a note, either works.

## License

MIT. See [LICENSE](LICENSE).
