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

For each stored URL:
1. Before making any X API/connector lookup or web fetch, check the account handle against trusted-sources.md (case-insensitive exact match).
2. Only if the handle is listed in trusted-sources.md, check whether the post is still live and publicly accessible. For x.com or twitter.com status URLs, look up the post by its numeric status ID using an X API or connector; for other URLs, fetch the page directly.
3. If the handle is not listed in trusted-sources.md, do NOT search, look up, or verify the post. Skip it, leave it in the watchlist, and note it separately as not a trusted source. Do not remove it as unavailable.

Distinguish between:
- A genuinely unavailable or removed post (for example, 404 Not Found, deleted, or unavailable).
- A temporary failure (such as a network timeout, 5xx error, or rate-limit block).

Only remove a URL from <path-to-monitored-urls-file> when it is genuinely unavailable or removed. Do not remove URLs on temporary errors. Do not remove URLs that were skipped because their account is not in trusted-sources.md.

If any posts are genuinely unavailable, notify <recipient-or-channel>, listing each affected URL along with the date it was added (`added`), confirming it was removed from the monitored list, and noting that an unavailable appeal does not necessarily mean the case has been resolved.

If any stored URLs were skipped because their account is not in trusted-sources.md, note those separately in the alert or report as not a trusted source, without removing them as unavailable.

If no URLs are stored, or if all trusted-source posts are still live and no URLs were skipped, stay quiet and send nothing.
```

## 4. Adapting this template

- Replace `<path-to-monitored-urls-file>` with the path to your local JSON watchlist file.
- Replace `<recipient-or-channel>` with where alerts should be delivered (for example, a chat thread, Slack channel, or email address).
- Keep an `"added": "YYYY-MM-DD"` field on each JSON entry so unavailable-post alerts can include the date the URL was added.
- Avoid committing active personal or case-specific appeal lists to public repositories or issues.
