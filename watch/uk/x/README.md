# OpenLocate Watch — UK / X

Scheduled monitoring of publicly issued UK missing-person appeals on X (formerly Twitter), checking whether previously recorded appeal URLs remain available.

An unavailable appeal does not necessarily mean the missing-person case has been resolved.

## Files

- [`trusted-sources.md`](trusted-sources.md) — verified official UK police force X accounts (starting with London)
- [`daily-check-template.md`](daily-check-template.md) — schedule example, JSON watchlist format, and reusable watcher prompt template
- [`cron-job.md`](cron-job.md) — step-by-step instructions for an AI assistant or agent to set up and run the daily watcher (also linked from the root [`AGENTS.md`](../../../AGENTS.md))
