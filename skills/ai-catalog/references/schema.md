# Catalog columns

| Column | What goes in | Rules |
|---|---|---|
| `id` | AC-001, AC-002… | Highest existing number + 1, 3 digits |
| `project` | The bigger project this entry is one part of (e.g. `Brenda`) | Copy the exact spelling from the project's other entries. Empty for a stand-alone asset |
| `name` | Short name people would search for | For a part of a project, the part's own name without the project name |
| `type` | One type from the list below | Exact value |
| `summary` | What it is, one line: for a tool, what it does; for research, what it looked into | — |
| `use_when` | When to use it, one line starting with "when" | — |
| `details` | 2–4 sentences: what's in it and what someone should know before using or building on it. Research: the question, main findings, how far it got. Tool or prompt: inputs, outputs, limits | From what the user said or this chat shows, never guessed. Empty on older entries |
| `tags` | 1–3 tags, comma-separated, lowercase | Prefer tags from the `Tags` tab. A new tag is allowed after the near-match check, and is flagged "new tag: <tag>" in `notes` |
| `team` | Owner's team | — |
| `owner` | Owner's email: the person who can change the entry | Set on Add (usually whoever added it). After that, only the librarian changes it |
| `link` | The "try it" or "read it" link: opens, runs or shows the asset | — |
| `source` | Where the code lives, if different from `link` (usually GitHub) | Empty otherwise |
| `access` | `everyone at Wix`, `Wix Enterprise only`, `WixHarmony only`, `needs GitHub seat` or `ask owner` | Exact value. Read an old `Enterprise workspace only` as `Wix Enterprise only` |
| `status` | `in use` or `retired` | New entries are `in use` right away (no review). Older entries may say `pending`: read them as `in use` |
| `approved` | Date it went on the shelf | Text `yyyy-mm-dd`. Add sets it to today. Never changed after that. Empty on older entries |
| `added` | Date created | Text `yyyy-mm-dd`, e.g. `2026-11-19`. Never a date number |
| `last_checked` | Date someone last confirmed it's current | Text `yyyy-mm-dd`. Never a date number |
| `notes` | Anything else: "start: …", "added by …", "new tag: …", "thin entry: …". Several joined with "; " | Older entries may hold "suggested tag: …": read those as tags when matching, and "Inbar may ask you to sharpen this" or "update waiting for review: …": ignore those |

**Projects:** one entry per link someone opens. Entries that belong together share the same `project`. Each part keeps its own `type`, `link`, `summary` and `access`. A repo behind a "try it" link still goes in `source`, not in its own entry. If `Catalog` has no `project` column, skip everything about projects.

**Missing columns:** if `Catalog` has no `details` or `approved` column yet, skip them in drafts, matching and status extras.

# Types

| Type | Covers |
|---|---|
| `claude-project` | Claude Project. Older entries may say `project`: read them as `claude-project` |
| `prompt` | A reusable prompt, usually in a Google Doc or Claude Doc |
| `skill` | A Claude skill |
| `tool` | An artifact, app, site, Stash page or GitHub tool |
| `figma` | A Figma file, plugin or Make |
| `flow` | An n8n or Workspace Studio automation |
| `gem` | A Gemini gem |
| `chat` | A Wix Chat custom chat |
| `mcp` | A pointer to an MCP server's MCP-S page |
| `research` | Research, an evaluation, a study or a findings doc others can learn from |

# Tags tab

One tag per row, lowercase. The skill never changes it. Gil and Inbar add, merge and remove tags now and then.

# Searches tab

`date` (text `yyyy-mm-dd`), `query` (a few words, no names), `results_count` (number shown), `matched` (ids shown, in order, joined with ", "; empty when none).

# About tab

Row 1: `latest_version`. Row 2: the newest released version (e.g. `2.3`). Gil updates it on each release; the skill only reads it. Ignore any other column (the old `download` column is no longer used).
