# content-assets

Swipe file of what works in top creators' posts: the **written hook + second line** and the **visual hook** (main image), captured together so we can study the combination.

Two collectors write here, one per platform:

| Folder | Collector | Source |
|---|---|---|
| `linkedin/` | Hook Vault · LinkedIn | Lara Acosta's top-performing LinkedIn posts |
| `x/` | Hook Vault · X | Irina's trusted X handles (`irivelez/the-feed` → `config/sources.json`, read live) plus Lara Acosta |

## Layout

```
<platform>/
  index.csv                      # one row per post, append-only
  <author-handle>/
    <YYYY-MM-DD>_<post-id>/
      screenshot.png             # visual hook + written hook in one frame (as seen in the feed/post page)
      post.md                    # hook, second line, full text, metrics, URL
```

## index.csv columns

`collected_at, platform, author, handle, post_date, post_url, hook, second_line, format, likes, comments, reposts, impressions, has_visual, screenshot_path, notes`

- **hook** = first line exactly as published. **second_line** = the line right after it (what makes people click "more").
- Metrics are as shown at capture time. Blank means not visible. Never estimated.
- Only real captures. Nothing is invented or paraphrased.
