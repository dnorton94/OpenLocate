# Setting up the daily cron job

Step-by-step instructions for an AI assistant or agent to configure the UK / X missing-person appeal watcher — mirroring a scheduled prompt-based routine (no custom code required).

> An unavailable appeal does not necessarily mean the missing-person case has been resolved.

## Step 1 — Create a local watchlist file

Create a dedicated local JSON file **outside** this public repository (or ensure it is never committed), named for example `missing-person-urls.json`, initialized as an empty list:

```json
{
  "urls": []
}
```

Use the entry schema documented in [`daily-check-template.md`](daily-check-template.md):

- `url`: full appeal URL (for example `https://x.com/<police_account>/status/<post_id>`)
- `added`: ISO date the URL was added (`YYYY-MM-DD`)

Do **not** rely solely on long-term chat memory to store appeal URLs, because long numeric X post IDs can be truncated or redacted by some systems.

## Step 2 — Register the daily cron job

Create a recurring scheduled task/routine in your agent platform:

- **Schedule:** `CRON_TZ=Europe/London 0 9 * * *` (daily around 9:00 AM UK time; a flexible window such as ±15 minutes is fine)
- **Delivery:** the user's preferred chat, Slack channel, or email — send a message when one or more posts are genuinely unavailable, or when one or more stored URLs were skipped because their account is not in `trusted-sources.md`
- **Prompt:** use the watcher prompt template in [`daily-check-template.md`](daily-check-template.md), filling in:
  - `<path-to-monitored-urls-file>` → the absolute path to the local `missing-person-urls.json` created in Step 1
  - `<recipient-or-channel>` → where unavailable-post alerts should go

## Step 3 — Ongoing workflow when the user sends a new appeal URL

1. **Check the account handle first** against [`trusted-sources.md`](trusted-sources.md) (exact handle match, case-insensitive — watch out for lookalikes such as placeholder or unrelated accounts) *before* searching, verifying, or adding the URL.
   - If the handle is listed, proceed to search, look up, and verify the post, then continue with the steps below.
   - If the account is not listed, do **not** search, look up, verify, or add the URL. Tell the user it isn't a trusted source, and ask whether they want that account verified and added to `trusted-sources.md` first.
2. **Avoid duplicates:** if the same URL (or same numeric X status ID) is already in the file, let the user know rather than adding a duplicate.
3. **Append the entry** with `"url"` and today's UTC/local `"added"` date (`YYYY-MM-DD`).
4. **Confirm** the total number of tracked URLs and that the daily check will pick it up at the next scheduled run.

## Step 4 — What each daily run does

1. Reads `missing-person-urls.json`. If `urls` is empty, stops quietly.
2. For each URL, first verifies that its account handle is listed in [`trusted-sources.md`](trusted-sources.md) (exact handle match, case-insensitive) *before* checking, searching, or looking up the post.
   - If the handle is listed, checks the URL:
     - For `x.com` / `twitter.com` status URLs, looks up the post by its numeric status ID via an X API or connector.
     - For other URLs, fetches the page directly.
   - If the handle is not listed, skips the URL without searching, looking up, or verifying it, leaves it unverified in `missing-person-urls.json`, and notes it separately so the user knows it was skipped because the account is not a trusted source.
3. Separates genuine unavailability (404 Not Found, deleted, or unavailable) from temporary errors (timeouts, rate limits, 5xx responses).
4. Removes **only** genuinely unavailable URLs from `missing-person-urls.json`. Do not remove a URL that was skipped because its account is not in `trusted-sources.md`.
5. If any were removed, alerts the user listing each URL, its `added` date, confirmation that it was removed from the watchlist, and the safeguarding note that an unavailable appeal does not necessarily mean the case has been resolved.
6. If any URLs were skipped because their account is not in `trusted-sources.md`, notes those separately so the user knows they were left unverified.
7. If all trusted-source posts are still live (or only temporary errors occurred) and no URLs were skipped, stays quiet — or, if desired, flags persistent temporary failures separately without deleting the URL.

## Privacy reminder

Never commit an active `missing-person-urls.json` or any personal/case details to a public repository, issue, or pull request.
