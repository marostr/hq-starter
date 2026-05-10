Run a full validation of the HQ vault. Check every test and report results as PASS/FAIL with specifics.

If you have the Obsidian CLI (`obsidian` command) available, use it where indicated. Strip stderr noise from CLI output before processing. If the CLI is not installed, fall back to file reads + grep.

## Test 1: Structure Integrity
- Does every expected directory exist? (initiatives, tasks, knowledge, library, log, inbox, dashboards, _templates)
- Does README.md exist and serve as a navigational map?
- Does CLAUDE.md exist?
- Does knowledge/hq-vault-design.md exist as the authoritative spec?

## Test 2: Frontmatter Consistency
- If Obsidian CLI is available: `obsidian properties counts` for a high-level overview of property usage
- Read every .md file in initiatives/, tasks/, knowledge/, log/
- Does every file have valid YAML frontmatter?
- Do task files have required fields: tags, title, status, priority, company, created?
- Do task files have an `initiative` field? (may be empty for admin/orphan tasks per spec)
- Do initiative files have required fields: tags, title, company, status, owner, started?
- Do knowledge files have required fields: tags, title, company, topics, created?
- Are status values valid enums? (tasks: backlog|todo|in-progress|blocked|done|cancelled, initiatives: active|paused|completed|abandoned)
- Are priority values valid? (1, 2, or 3)
- Are company values valid against your defined company slugs?

## Test 3: Link Integrity
- If Obsidian CLI is available: `obsidian unresolved` for broken wikilinks; `obsidian orphans` for files with no incoming links (informational — templates, CLAUDE.md, dashboards, distillery files are expected orphans); `obsidian deadends` for files with no outgoing links (informational)
- Otherwise: grep for `[[wikilinks]]` and verify each target file exists

## Test 4: Index Accuracy
- Does initiatives/index.md list ALL initiative files that exist in initiatives/?
- Does tasks/index.md list ALL task files that exist in tasks/?
- Does knowledge/index.md list ALL knowledge files that exist in knowledge/?
- Does log/index.md list ALL log files that exist in log/?
- Does library/index.md list and synthesize ALL library files?

## Test 5: Dashboard Consistency
- Read each .base file in dashboards/
- Do all task bases have the `file.ext == "md"` guard filter?
- Do all bases exclude the _templates folder?
- Are filters logically consistent with their stated purpose?

## Test 6: Template vs Schema Match
- Read knowledge/hq-vault-design.md
- Do templates in _templates/ match the schemas defined in the spec?

## Test 7: README Accuracy
- Does "What's Active Right Now" list every initiative with `status: active`?
- Does the conventions section match the current spec?
- Can every content file be reached within 2 hops from README via indexes?

## Test 8: Agent Usability
- If Obsidian CLI: use `obsidian eval` to query frontmatter via the metadata API (avoid `obsidian search` for frontmatter fields like `status:` and `company:` — those are interpreted as search operators)
- Find all todo tasks: `obsidian eval 'code=app.vault.getMarkdownFiles().filter(f=>app.metadataCache.getFileCache(f)?.frontmatter?.status==="todo").map(f=>f.path).join("\n")'`
- Find all blocked tasks: same pattern with `==="blocked"`
- Use `obsidian tags counts` to verify tag taxonomy is consistent

## Test 9: Vault Health (Obsidian CLI, optional)
- `obsidian vault` — vault stats (files, folders, size)
- `obsidian unresolved` — MUST return zero unresolved links
- `obsidian orphans` — informational
- `obsidian deadends` — informational
- `obsidian tasks todo` — open task checkboxes for awareness

## Report
Summarize results as a table: Test | PASS/FAIL | Issues. Then list specific fixes needed. Include a "Vault Health" section with stats from the CLI: total files, folders, unresolved links, orphans, dead-ends, open tasks.
