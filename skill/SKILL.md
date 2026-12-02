...--
name: youtube-top-tips-videos
description: "Find popular YouTube tips-and-tricks videos for a topic."
version: 0.1.0
author: Hermes
metadata:
  hermes:
    tags: [YouTube, Research, Videos, Tips, Discovery]
---

# YouTube Top Tips-and-Tricks Finder

Finds the most popular YouTube videos that teach tips and tricks about a
given topic (a game, tool, technique), ranks them by view count, and reports
the top few with title, channel, views, age, and URL. Stdlib only — it scrapes
the public search-results page and parses the embedded JSON, so no `yt-dlp`,
API key, or browser is required. It does not download or transcribe video
content.

## When to Use

- "Find the most popular YouTube videos about X tips and tricks"
- "What are the top beginner tips videos for <game> on YouTube?"
- "Show me popular YouTube guides/tricks for <topic>, ranked by views"
- "I want to learn <topic> — find the best tips videos to watch"

## Prerequisites

- `python3` (stdlib only: `re`, `json`, `urllib`)
- Network access to `youtube.com` (no auth, no API key)

## How to Run

Invoke through the `terminal` tool:
bash
python3 <SKILL_DIR>/scripts/find_top_videos.py "Lethal Company tips and tricks" --top 3
`SKILL_DIR` is the directory containing this SKILL.md file. Flags:
`--top N` (default 3), `--sort views|recent` (default views),
`--json` (machine-readable output), `--lang` (Accept-Language header).

## Quick Reference
python3 SKILL_DIR/scripts/find_top_videos.py "<query>" --top 3
python3 SKILL_DIR/scripts/find_top_videos.py "<query>" --top 5 --sort recent
python3 SKILL_DIR/scripts/find_top_videos.py "<query>" --json
python3 SKILL_DIR/scripts/find_top_videos.py "Lethal Company pro tips" --top 3
## Procedure

1. Craft a search query that reflects the topic plus "tips and tricks" (e.g.
   `"Lethal Company tips and tricks"`). Add qualifiers like `beginner`,
   `pro`, or `solo` to steer the audience.
2. Run the script through the `terminal` tool with `--top 3` to get the three
   most-viewed matches. Use `--json` if the results feed another step.
3. Review the ranked list: for each entry note title, channel, view count,
   age, and the `https://www.youtube.com/watch?v=<id>` URL.
4. Optional: deepen the pick by fetching the transcript of a chosen video with
   the `youtube-content` skill (`fetch_transcript.py`), or confirm live view
   counts by opening the watch URL in `browser_navigate` (if a browser is
   installed).
5. Present the top videos to the user in a table with clickable URLs.

## Pitfalls

- `youtube.com` may serve a consent/region interstitial in some regions; the
  script sends an English `Accept-Language` header to reduce this. If parsing
  returns zero results, retry with a slightly different query or add `--lang en-US`.
- View counts are rounded by YouTube (e.g. "606,045 views"); treat them as
  approximate and as of fetch time, not exact.
- "Most popular" is proxied by search-ranking + view count, not by an official
  popularity metric. Highly-viewed compilations or long series episodes can
  outrank pure tips videos — filter by title relevance when needed.
- Results change over time; re-run for current data rather than trusting a
  cached list.

## Verification

The script prints a non-empty ranked table. Confirm it worked by checking that
each row has a numeric view count and a `watch?v=` URL, e.g.:
bash
python3 SKILL_DIR/scripts/find_top_videos.py "Lethal Company tips and tricks" --top 3
Example of a valid top row:
`606,045 views | 11:10 | 2y ago | Psycho | https://youtu.be/m5mImwBYxvs | 20 PRO Tips After 100 HOURS in Lethal Company`
...---


Brennan's Bot, [Dec 2, 2026 at 5:22:07 PM]:
Output:
1. Advanced Terminal Guide (fancy tips and tricks everywhere!) - Lethal Company
   channel: Wurps
   views: 880,982 views
   published: 2y ago  length: 21:07
   url: https://www.youtube.com/watch?v=tkabFueSUOQ
2. 20 PRO Tips After 100 HOURS in Lethal Company
   channel: Psycho
   views: 606,213 views
   published: 2y ago  length: 11:10
   url: https://www.youtube.com/watch?v=m5mImwBYxvs
3. 100 USEFUL Lethal Company Tips And Tricks
   channel: TheEagleSpy
   views: 544,682 views
   published: 2y ago  length: 31:53
   url: https://www.youtube.com/watch?v=veKGB9T1RkI
...---

The skill is complete and working. The directory structure:
/opt/data/skills/media/youtube-top-tips-videos/
├── SKILL.md
└── scripts/
    └── find_top_videos.py