# TrialDiff

TrialDiff shows which ClinicalTrials.gov fields changed on a study, with the exact before and after values, and emails you one daily digest when a trial, sponsor, drug or condition you watch changes.

## What [TrialDiff](https://trialdiff.com) does

- TrialDiff checks every study ClinicalTrials.gov updates each day, in every phase and from every sponsor (about 1,000 a day), and stores the exact before and after values.
- It emails one daily digest the night a watched trial, sponsor, drug or condition changes, showing each field's before and after value: completion dates with the day count, recruitment status and reason stopped, enrollment, results posted, primary outcomes and intervention arms added or removed, and newly registered trials.
- It covers every registered study (over 615,000), and lookup by NCT ID, drug or sponsor puts the sponsor's own trials first.
- Free: 3 watches. Pro $29/mo: 50 watches, JSON webhooks, full change history per trial, MCP access for Claude, ChatGPT and Gemini. Team $99/mo: 500 watches, bulk CSV lookup of up to 500 NCT IDs, watchlist and change exports, sponsor contact exports.
- Monthly billing in USD, no annual contract, cancel in one click in the Stripe portal.

## Connect TrialDiff to Claude, ChatGPT, or Gemini via MCP

Pro includes MCP access for Claude, ChatGPT and Gemini: the assistant signs in over OAuth and can look up a trial and the changes recorded for it.

- **MCP Endpoint:** `https://trialdiff.com/mcp`
- **Agent Setup Guide:** [https://trialdiff.com/agents](https://trialdiff.com/agents)
- **Live Web App:** [https://trialdiff.com](https://trialdiff.com)

## Why we built it this way

ClinicalTrials.gov updates about 1,000 studies a day. TrialDiff stores a snapshot of every registered study (over 615,000) and compares each update against it, so a completion date that moved, a status change or an outcome that was removed shows up with its before and after values. Watch 3 items free at [trialdiff.com](https://trialdiff.com).
