Add a new item to the HQ library. The user may provide a URL, a YouTube link, or paste raw text as an argument.

## Step 1: Determine source type and fetch raw content

- **Web URL**: Fetch with your URL-to-markdown tool of choice (e.g., `mcp__crawl4ai__md` if available, otherwise `defuddle`, `WebFetch`, or another extraction tool). Extract clean readable markdown — strip nav, ads, sidebars. If extraction fails (timeout, 403/429, empty content), STOP and tell the user. Do not silently fall back to a degraded source.
- **YouTube URL** (contains youtube.com or youtu.be): Extract video ID, fetch transcript with `youtube-transcript-api` (Python, `pip install youtube-transcript-api`). Usage: `YouTubeTranscriptApi().fetch(video_id, languages=['en'])`, join snippet texts into the full transcript.
- **Pasted text**: Use as-is.

If no argument provided, ask the user for the source.

## Step 2: Create library file

Filename: `library/<kebab-case-title>.md`

Frontmatter:

```yaml
---
tags:
  - library
title: "<descriptive title>"
url: "<source URL, or empty for pasted text>"
company: []
topics: []
created: <today YYYY-MM-DD>
---
```

Ask the user for `company` and `topics` if not obvious from context.

Under `## Raw Content`, paste the FULL fetched or provided text VERBATIM.

**NEVER summarize, edit, condense, or rewrite the raw content. Paste every word.**

If the output is long, that is correct. Raw means raw.

## Step 3: Update library/index.md

Read the current `library/index.md`. Write a synthesis entry under the appropriate category (create a new category if no existing one fits):

- Multi-sentence summary of the item and why it matters
- Cross-references to related library entries
- Connections to your strategy/initiatives where relevant

Synthesis and analysis belong ONLY in `library/index.md` — never in the library file body. The body is raw, the index is the compiled wiki.

## Step 4: Commit and push

Commit both files. Push to origin if you have a remote.
