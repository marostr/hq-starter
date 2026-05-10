---
tags:
  - knowledge
title: "HQ Vault Design"
company: []
topics:
  - vault
  - schema
  - conventions
created:
---

# HQ Vault Design

The single source of design for the HQ vault. What each scope is, how it works, and the schema and conventions that hold it together. If a folder, file type, or workflow is not described here, document it here before adding it to the vault.

## Purpose

Central operational hub. Two consumers share the data:

- **You** read and write through Obsidian (dashboards, search, graph view).
- **Agents** (Claude Code) read raw markdown and frontmatter directly.

Neither interface is the source of truth — the markdown files are.

## Design Principles

1. **If it's not in HQ, it doesn't exist.** All operational knowledge, tasks, decisions, and strategic context live here.
2. **README is the map.** ~50 lines, navigational, points to indexes. Agent reads it first every session.
3. **Progressive disclosure.** README → index files → individual files. Three layers, never more.
4. **Tags for type, properties for attributes, folders for scope.** Don't mix these. Tag stays with the type even when files move into a sub-scope folder (a `knowledge` file in `knowledge/portfolio/` keeps `tags: [knowledge]`).
5. **Agent maintains indexes.** Every create/update operation includes an index update. Indexes don't rot.
6. **Two interfaces, same data.** You see dashboards via Obsidian Bases. Agent greps frontmatter. Same files underneath.
7. **Knowledge is append-only.** New information lands as a dated update at the bottom — never overwrites prior content. The WHY behind a decision is the most valuable thing to capture.
8. **The vault is self-contained.** Library files store full raw content, not pointers. Agent can generate content from library + knowledge without fetching external URLs.

## Vault Structure

```
hq/
  README.md                              # Map + conventions + "what's active now"
  CLAUDE.md                              # Agent rules (session startup, pre-commit checks)

  _templates/                            # File templates for new entries
    task.md
    initiative.md
    knowledge.md
    library.md
    log-entry.md
    weekly-summary.md

  initiatives/
    index.md                             # All initiatives with status and company
    (flat .md files, one per initiative)

  tasks/
    index.md                             # Active tasks rolled up by initiative
    (flat .md files, one per task)

  knowledge/
    index.md                             # Knowledge articles by topic
    (flat .md files, organic growth)

  library/
    index.md                             # Compiled wiki — synthesis across all items
    (flat .md files, one per signal)

  log/
    index.md                             # Decisions, meeting notes, observations
    (flat .md files, YYYY-MM-DD-slug.md)
    weekly/
      index.md                           # Reverse-chronological weekly summaries
      YYYY-Wnn.md                        # One file per ISO week

  inbox/                                 # Quick capture, triage weekly

  distillery/                            # Content marketing system (see "Distillery" below)
    index.md
    plan.md
    content-dashboard.base
    content-calendar.base
    channels/
      <channel_id>.md
    content/
      <channel_id>/                      # 3-level exception: content grouped by channel
        YYYY-MM-DD-slug.md

  dashboards/
    all-tasks.base                       # All open tasks
    <company>-tasks.base                 # Per-company filtered tasks
    initiatives.base                     # Initiative overview

  .claude/
    commands/                            # Slash commands scoped to this vault
      validate-vault.md
      weekly-summary.md
      add-to-library.md
```

**Nesting rule:** max two levels deep. One built-in exception:
- `distillery/content/<channel_id>/` — content grouped by channel.

If you add an optional pattern below (CRM, conferences in `library/`, sub-scopes in `knowledge/`), document the exception here.

## Folder Reference

### `initiatives/`

Strategic efforts spanning weeks to months. One file per initiative. Each owns a `## Goal`, `## Context`, and `## Key Results`. Tasks link to their parent initiative via the `initiative` property — backlinks surface automatically on the initiative page. Initiatives never store task lists in their body; Bases compute that from frontmatter.

### `tasks/`

Discrete, actionable work items. Flat folder, one file per task, action-first kebab-case filenames (`write-blog-post-on-x.md`). Status and priority live in frontmatter. The `tasks/index.md` is rolled up by initiative for human reading; `dashboards/*.base` files are how you query day-to-day.

### `knowledge/`

Your accumulated thinking. Strategy, domain knowledge, references, synthesis. Append-only — new findings land as dated updates.

### `library/`

Raw external signals: articles, blog posts, social media, conference talks, transcripts, conversations. Each file stores full raw content under `## Raw Content` — never a summary, never a pointer. Synthesis lives in `library/index.md`, not in individual files.

**Three-layer pattern (Karpathy compiled-wiki model):**

```
library/<item>.md       (raw signal)
       │
       ▼
library/index.md         (compiled wiki: synthesis, categories, cross-refs)
       │
       ▼
distillery/content/      (published output)
```

`library/index.md` is the intermediate "understanding" layer. The agent updates it incrementally every time a library item is added or changed: multi-sentence summaries, category-level patterns, cross-references between items.

Add new items via `/add-to-library`.

### `log/`

Append-only decision and event record. One file per entry, `YYYY-MM-DD-slug.md`, frontmatter `type: decision | meeting | review | observation`. Weekly summaries live in `log/weekly/` with their own index.

Generate weekly summaries with `/weekly-summary` — pulls git history, task changes, initiative changes, and recent log entries into a stakeholder-ready report.

### `distillery/`

Content marketing system. Compiles knowledge + library into publishable content. The full pipeline:

```
knowledge/  (company context)
       \
        \           ┌────────────────────┐
library/ ──▶ Agent ▶│  distillery/       │
                    │   channels/        │ (channel rules: voice, format, ring)
                    │   content/         │ (drafts → published)
                    │   plan.md          │ (cadence tracking)
                    └────────────────────┘
                              │
                              ▼
                          You → Publish
```

- **`distillery/channels/`** — one file per channel with voice rules, format constraints, anti-patterns, ring reviewers, and analytics-ingest process. Defines `channel_id` (e.g., `example-linkedin`) used by content frontmatter.
- **`distillery/content/<channel_id>/`** — one file per draft or published piece, filename `YYYY-MM-DD-slug.md`. Cross-posts get prefixed with channel shorthand when the same topic appears on multiple channels.
- **`distillery/plan.md`** — agent-maintained. This-week / last-week slots, cadence gaps, pillar coverage.
- **`distillery/content-dashboard.base` and `content-calendar.base`** — analytics and cadence views.

**The Ring.** After drafting any content, the agent runs the draft through "the ring" — a panel of fresh-perspective reviewers defined in the channel file. Each grades 0–10 with notes. Iterate until you approve. Different channels carry different ring composition to match audience.

**Writing discipline.** Every Distillery write or edit applies Strunk-style discipline (or invokes `elements-of-style:writing-clearly-and-concisely` if installed). Active voice, positive form, omit needless words.

**Pillars.** Content rotates across the pillars you define in `distillery/index.md` — declared in content frontmatter, summarized in `plan.md`.

### `inbox/`

Quick capture without structure. Triage weekly: read each item, assign a type tag, move to the right folder, add frontmatter. Items older than 30 days without triage get reviewed for deletion. The folder ideally stays empty — when triage is current.

### `dashboards/`

Cross-cutting Obsidian Bases queries: `all-tasks.base`, per-company `<company>-tasks.base`, `initiatives.base`. Each .base filters frontmatter, computes formulas (days-in-pipeline, age, overdue), and renders as tables grouped by status. Domain-specific Bases live in their own folder (`distillery/*.base`, etc.).

### `_templates/`

Frontmatter templates for new files. One per type. Schema changes update templates *after* updating this design doc (see "When changing the schema" in `CLAUDE.md`).

## Optional Folder Patterns

These folders aren't scaffolded by the template, but follow the same conventions if you grow into them. Document any you add in the Vault Structure section above.

### `crm/`

Pipeline data: companies, contacts, interactions, grades. Useful when sales motion outgrows ad-hoc spreadsheets.

```
crm/
  index.md                    # Pipeline overview + grading criteria + warm leads
  pipeline.base               # Pipeline view (filtered by stage and grade)
  companies/                  # *-crm.md files (one per prospect company)
  contacts/                   # *-crm.md or <person>.md (people, linked to companies)
```

Use `tags: [crm, company]` and `tags: [crm, contact]`. Suffix filenames with `-crm.md` to disambiguate from portfolio files (a prospect that signs becomes a portfolio entry; both can coexist). Contacts link to companies via `company: "[[name-crm]]"` in frontmatter.

If you run multiple parallel pipelines, nest them as `crm/<motion>/` (a documented 3-level exception).

### `competitive/`

Market research, competitor profiles, positioning intelligence. Distinct from `knowledge/` because it's *intelligence about others*, not your own synthesis. Files use the Knowledge schema.

### `learning/`

External frameworks and courses you're absorbing — books, courses, coaching transcripts. Distinct from `knowledge/` because the source is someone else's thinking that you're still digesting. Files use `tags: [learning]`.

### `sales/`

Playbooks for your sales motion — channel-specific operational guides on how you run prospecting, outreach, and conversations. The *how*. Pairs with `crm/` (the *data*).

### `brand/`

Operational brand assets and rules — logos, name meaning, tone of voice, visual identity. Reference material. Subfolder per company if you operate multiple brands.

### `archive/`

Concluded or abandoned initiatives plus their related knowledge and tasks. The reasoning behind dead directions is often as valuable as live ones — preserve, don't delete. Wikilinks to archived files use the explicit `[[archive/foo]]` form.

### `knowledge/team/` and `knowledge/portfolio/`

Sub-scopes inside `knowledge/`:
- **`knowledge/team/`** — team roster, profiles. Used by Distillery to write in your voice.
- **`knowledge/portfolio/`** — active clients and own projects. Source material for case studies and credibility.

Files in sub-scopes still carry `tags: [knowledge]` — folder is scope, tag is type.

## Frontmatter Schemas

Schemas listed in order of fundamentality (Index → core types → specialized types). Every schema body has at least frontmatter; required body sections are noted.

### Index

```yaml
---
tags: [index]                           # add scope tag if useful: [index, sales]
title: "<Folder Name>"
---
```

One per folder. Lists files in that folder with one-line descriptions, plus a short "what this folder is" prose intro. Agent maintains.

### Initiative

```yaml
---
tags: [initiative]
title: "Content Marketing"
company:                                # your company slug (list multiple if shared)
status: active                          # active | paused | completed | abandoned
owner:
started: 2026-03-01
target_date:                            # YYYY-MM-DD, optional soft deadline
---
```

Required body sections: `## Goal`, `## Context`, `## Key Results`.

### Task

```yaml
---
tags: [task]
title: "Write blog post on X"
status: backlog                         # backlog | todo | in-progress | blocked | done | cancelled
priority: 2                             # 1=high, 2=medium, 3=low
company:                                # your company slug (list multiple if shared)
initiative:                             # wikilink, optional (empty for admin/orphan tasks)
due:                                    # YYYY-MM-DD, optional
created: 2026-03-23
completed:                              # YYYY-MM-DD, filled when status → done
---
```

Required body sections: `## Context`, `## Done When`.

### Knowledge

```yaml
---
tags: [knowledge]
title: "Article Title"
company:                                # your company slug (list multiple if shared)
topics: []                              # e.g. [strategy, positioning]
source: ""                              # URL, optional
created: 2026-03-23
---
```

Minimal schema. Body does the work. Append-only — new findings land as dated updates at the bottom.

### Library

```yaml
---
tags: [library]
title: "Resource Title"
url: ""                                 # external URL, empty for transcripts/pasted text
company: []                             # list
topics: []                              # e.g. [ai, architecture]
created: 2026-03-24
---
```

Required body section: `## Raw Content` (full text, transcript, or key quotes — never summarized, never edited). Synthesis belongs only in `library/index.md`.

### Log Entry

```yaml
---
tags: [log]
title: "Decision: target market segment X"
date: 2026-03-23
type: decision                          # decision | meeting | review | observation
---
```

Required body sections: `## Summary`, `## Details`, `## Outcome`. Filename `YYYY-MM-DD-slug.md`.

### Weekly Summary

```yaml
---
tags: [log, weekly]
title: "Week 13 — March 23–29"
week: 2026-W13
date_start: 2026-03-23                  # Monday
date_end: 2026-03-29                    # Sunday
---
```

Lives in `log/weekly/`, filename `YYYY-Wnn.md`. Required body sections: `## TL;DR`, `## The Big Picture`, `## Weather Report`, `## By Initiative`, `## Decisions`, `## Next Week`, `## Blockers`. Generated by `/weekly-summary`.

### Channel (Distillery)

```yaml
---
tags: [channel]
title: "Channel Name"
channel_id: example-linkedin            # matches content file `channel` values
company: []
cadence: "3/week"
created: 2026-04-08
---
```

Lives in `distillery/channels/`. Body contains channel instructions: voice, format, audience, tactical rules, ring reviewer panel, analytics-ingest process.

### Content (Distillery)

```yaml
---
tags: [content]
title: "Post title"
channel: example-linkedin               # must match a channel_id in distillery/channels/
pillar:                                 # one of your defined pillars
status: published                       # idea | draft | review | ready | published
author:
created: 2026-01-27
published_date: 2026-01-27
url: ""
cross_posted_from: ""                   # wikilink to source content file, optional
impressions:                            # from analytics ingest
engagements:
metrics_updated:                        # YYYY-MM-DD when metrics last refreshed
---
```

Lives in `distillery/content/<channel_id>/`. Body is the full post text. Filenames must be unique across the vault — prefix with channel shorthand when the same topic appears on multiple channels.

### Plan (Distillery)

```yaml
---
tags: [plan]
title: "Content Plan"
---
```

Singleton at `distillery/plan.md`. Agent-maintained. Tracks weekly slots vs target cadence per channel, pillar coverage, and gap analysis.

## Conventions

### File naming

- **lowercase-kebab-case** always.
- **Tasks:** action-first (`write-blog-post-on-x.md`).
- **Log entries:** `YYYY-MM-DD-slug.md`.
- **Weekly summaries:** `YYYY-Wnn.md`.
- **Distillery content:** `YYYY-MM-DD-slug.md`. Cross-posts prefix with channel shorthand.
- **No status in filenames.** Status lives in frontmatter.
- **No empty placeholder notes.** If there isn't enough context for a sentence, the file shouldn't exist.

### Dates

YYYY-MM-DD always. Use the explicit `created` property — never rely on `file.ctime`.

### Links

- **`[[wikilinks]]`** for internal vault connections. Display alias when the basename is ugly (`[[lago-crm|Lago]]`).
- **Standard markdown links** for external URLs.
- **Property links** in frontmatter use the same syntax: `company: "[[stormont-crm]]"`.

### Status enums

Small, documented sets. Never free-text. See per-schema definitions above.

### Priority

Numbers (1/2/3), not text. Bases formulas render labels.

### Companies

Always a list-capable field. Single value or list both work: `company: company-a` or `company: [company-a, company-b]`.

### Append-only knowledge

Knowledge files are append-only by default. New information lands as a dated update at the bottom — never overwrites existing content. Previous findings are valuable context even when conclusions change. Always capture the WHY: the reasoning behind decisions is the most valuable thing in the vault. Only overwrite when explicitly intended.

### Nesting

Two levels deep, with documented exceptions in "Vault Structure" above. Folders carry scope; properties carry filtering attributes.

## Linking Strategy

1. **Tasks → initiatives** via the `initiative` property using a wikilink. Creates automatic backlinks on the initiative page.
2. **Knowledge cross-references** in body text, not frontmatter.
3. **Content cross-posts** via `cross_posted_from: "[[wikilink]]"` in frontmatter.
4. **Never duplicate what Bases can compute.** Don't maintain task lists inside initiative notes.

## Workflows

### Knowledge updates (append-only with WHY)

When a decision is made, a direction changes, or something is learned during a session, append a dated update to the relevant knowledge file *before* the session ends. Document the WHY, not just the WHAT. Code and files show what happened; only these notes preserve why.

### Distillery content pipeline

1. Add raw signals to `library/` via `/add-to-library` (web URL, YouTube, or pasted text).
2. Agent updates `library/index.md` synthesis incrementally.
3. To draft new content: read knowledge + library context, read the channel file for voice rules, draft.
4. **Run the ring.** Each reviewer in the channel file grades 0–10 with notes. Iterate until score ≥ 8 and you approve.
5. Apply Strunk-style writing discipline throughout (`elements-of-style:writing-clearly-and-concisely` if installed).
6. Save to `distillery/content/<channel_id>/YYYY-MM-DD-slug.md` with `status: ready` or `published`.
7. Update `distillery/plan.md` slot status.
8. Periodically ingest analytics (e.g., LinkedIn XLSX export — process documented per channel).

### Weekly summaries

Run `/weekly-summary` at end of week. It pulls git history, task changes, initiative changes, and recent log entries; writes to `log/weekly/YYYY-Wnn.md` following the template; updates indexes; commits.

### Inbox triage

Weekly: read each inbox item, assign a type tag, move to the right folder, add frontmatter. Items older than 30 days without triage get reviewed for deletion.

### Archival

When an initiative is concluded or abandoned, move its file to `archive/` (root of archive, not nested). Move related knowledge and task files alongside. Update the originating index to remove the active link and add a footer pointer (e.g., `Archived: [[archive/<slug>]]`). Wikilinks to archived files use the explicit `[[archive/<slug>]]` form.

### Validation

Run `/validate-vault` to check vault health: structure, frontmatter, links, indexes, dashboards, schema/template alignment, README accuracy, agent usability. Returns a PASS/FAIL table per test plus a fix list. Run before any non-trivial commit.

## Slash Commands

Project-scoped commands live in `.claude/commands/`.

- **`/validate-vault`** — full vault health check (see Validation above).
- **`/weekly-summary`** — generate or update this week's `log/weekly/YYYY-Wnn.md`.
- **`/add-to-library`** — fetch a URL / YouTube transcript / paste, create the library file with full raw content, update `library/index.md` synthesis.

## Index Maintenance

The agent maintains every `index.md` as part of create/update operations. Specifically:

- `initiatives/index.md` — when initiatives are added or status changes
- `tasks/index.md` — when tasks are added or status changes
- `knowledge/index.md` — when knowledge files are added
- `library/index.md` — every time a library item is added or modified (compiled-wiki update)
- `log/index.md`, `log/weekly/index.md` — when log entries or weekly summaries are added
- `distillery/index.md` — for design decisions; routine content tracking happens in `distillery/plan.md` and the dashboards
- `README.md` "What's Active Right Now" — when an initiative becomes active or stops being active
