# Daily check template

Reusable template for setting up a scheduled daily availability check for publicly issued UK missing-person appeals on X (formerly Twitter).

> An unavailable appeal does not necessarily mean the missing-person case has been resolved.

## 1. Suggested schedule

Run once daily in UK time:

```text
CRON_TZ=Europe/London 0 9 * * *
```

Adjust the time and time zone to suit your setup.

## 2. Monitored URL list format

Keep tracked appeal URLs in a dedicated JSON file (for example `missing-person-urls.json`) rather than long-term chat memory, since long numeric X post IDs can be truncated or redacted by some tools.

Use [`trusted-sources.md`](trusted-sources.md) to confirm accounts belong to official police forces before adding appeal URLs.

### Empty starter file

```json
{
  "urls": []
}
```

### Entry format (placeholder example)

```json
{
  "urls": [
    {
      "url": "https://x.com/<police_account>/status/<post_id>",
      "added": "YYYY-MM-DD"
    }
  ]
}
```

## 3. Watcher prompt template

Copy and adapt the prompt below into your scheduled agent or automation routine:

```text
Read the list of monitored missing-person appeal URLs from <path-to-monitored-urls-file>. If no URLs are stored yet, do nothing and stay quiet.

For each stored URL, check whether the post is still live and publicly accessible. For x.com or twitter.com status URLs, look up the post by its numeric status ID using an X API or connector; for other URLs, fetch the page directly.

Distinguish between:
- A genuinely unavailable or removed post (for example, 404 Not Found, deleted, or unavailable).
- A temporary failure (such as a network timeout, 5xx error, or rate-limit block).

Only remove a URL from <path-to-monitored-urls-file> when it is genuinely unavailable or removed. Do not remove URLs on temporary errors.

If any posts are genuinely unavailable, notify <recipient-or-channel>, listing each affected URL along with the date it was added (`added`), confirming it was removed from the monitored list, and noting that an unavailable appeal does not necessarily mean the case has been resolved.

If all monitored posts are still live or no URLs are stored, stay quiet and send nothing.
```

## 4. Adapting this template

- Replace `<path-to-monitored-urls-file>` with the path to your local JSON watchlist file.
- Replace `<recipient-or-channel>` with where alerts should be delivered (for example, a chat thread, Slack channel, or email address).
- Keep an `"added": "YYYY-MM-DD"` field on each JSON entry so unavailable-post alerts can include the date the URL was added.
- Avoid committing active personal or case-specific appeal lists to public repositories or issues.
