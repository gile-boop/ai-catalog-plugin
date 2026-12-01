# Reading a link

| Link contains | Type | Also do |
|---|---|---|
| `figma.com` | `figma` | Read the file name through the Figma connector to suggest `name` |
| `bo.wix.com/stash` | `tool` | `access` = `everyone at Wix` (Stash pages open for all of Wix), even if the page doesn't open for you |
| `github.com` | `tool` | Put the repo in `source`. Ask for a "try it" link (Stash page, site or install steps) for `link`. If there's none: `link` = the repo and `access` = `needs GitHub seat`. You can't read the repo, so ask what it is ("Add, context") |
| `claude.ai/project` | `claude-project` | Projects open only inside the workspace that made them. Ask "Which workspace is it in: Wix Enterprise or WixHarmony?" and set `access` to `Wix Enterprise only` or `WixHarmony only`. If they name another workspace or a personal account, use `ask owner` and put the workspace name in `notes`. You can't see a Project from another chat, so ask "Add, context" |
| `claude.ai/artifact` | `tool`, or `research` for a doc of findings | Say it only opens inside the workspace that made it. For a tool, suggest publishing it to Stash (bo.wix.com/stash). If they keep the link, ask "Which workspace is it in: Wix Enterprise or WixHarmony?" and set `access` to `Wix Enterprise only` or `WixHarmony only`. If they name another workspace, use `ask owner` and put the workspace name in `notes` |
| `docs.google.com/document` | `prompt` or `research` | Ask "Is it a prompt to reuse, or research and findings?" unless the name or chat makes it clear |
| `docs.google.com/presentation` | `research` | Unless the name or chat says it's a template; then `tool` |
| `mcp-s-connect.wewix.net` | `mcp` | — |
| `gemini.google.com/gem` | `gem` | — |
| `bo.wix.com/wixchat` | `chat` | — |
| `n8n` | `flow` | — |
| Anything else | Ask which type it is | — |
