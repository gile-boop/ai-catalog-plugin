# My shelf

1. You need the user's email. If you don't know it, ask "What's your Wix email?"
2. Read `Catalog`, and `Searches` if it has a `matched` column. Their entries = rows whose `owner` is their email (ignore upper/lower case), any status.
3. No entries: "Shelf, empty". On yes, run Share sweep (`references/sweep.md`).
4. Entries with `approved` in the last 14 days, today included: one "Shelf, live" line naming up to 2 of them, newest first, above the list. Once per chat: if a live line already showed in this chat, skip it.
5. "Shelf, header", then their entries, newest `added` first, max 10, each as "Shelf, one entry". More than 10 (and step 6 doesn't apply): "Find, more"; on yes, show the rest the same way.
   - `<found line>`: k = the number of `Searches` rows whose `date` is in the last 30 days (today included) and whose `matched` list has this exact id.
6. Their `in use` or `pending` entries with `last_checked` more than 90 days before today, or empty: end with "Shelf, still current", naming up to 3. This is the reply's one question, so it replaces "Find, more"; offer the rest of the list after. Yes → set `last_checked` to today as text `yyyy-mm-dd` on exactly those entries (find each by its `id` right before writing; change only that cell), then "Update, done" listing their ids. "No, <name> changed" → Update that one (`references/update.md`).
7. The "New version" status extra goes last if it applies and step 4 showed no live line (one extra per reply). Never the "Live" status extra: step 4 covers it.
8. Never append to `Searches` from My shelf.
