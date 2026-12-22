# AGENTS.md

Instructions for AI assistants and agents pointed at **OpenLocate**.

## Purpose

OpenLocate tracks publicly issued missing-person appeals through region- and platform-specific monitoring setups. Currently available:

- **UK / X (formerly Twitter):** [`watch/uk/x/`](watch/uk/x/)

## Quick setup (UK / X daily watcher)

When a user clones this repository and asks you to set up the UK / X missing-person appeal watcher, follow [`watch/uk/x/cron-job.md`](watch/uk/x/cron-job.md) step by step using:

- [`watch/uk/x/trusted-sources.md`](watch/uk/x/trusted-sources.md) — verified official UK police force X accounts (currently London).
- [`watch/uk/x/daily-check-template.md`](watch/uk/x/daily-check-template.md) — suggested schedule, JSON watchlist schema, and reusable watcher prompt.

## Safeguarding and privacy rules

- **Never commit active watchlists or case information.** Keep the user's `missing-person-urls.json` (or equivalent watchlist) local and outside public repositories, issues, and pull requests.
- **Verify source accounts.** Check X handles against [`watch/uk/x/trusted-sources.md`](watch/uk/x/trusted-sources.md) (watching out for lookalike or placeholder handles) before adding appeals.
- **Never equate removal with resolution.** Always state that an unavailable appeal does not necessarily mean the missing-person case has been resolved.
- **Be careful with temporary failures.** Never remove a tracked URL on a timeout, rate-limit block, or 5xx error — only on a confirmed deletion, 404 Not Found, or genuinely unavailable post.
- **Avoid storing long X post IDs only in chat memory.** Some assistant memory systems redact or truncate long numeric IDs; keep tracked URLs in a dedicated local JSON file.
