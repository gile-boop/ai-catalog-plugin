# Update, Refresh, Retire

1. **Find the entry** by project, name or link. If several match, list them (one line each) and let them pick.
2. **Check whose it is**, for each entry you'd change (each part, for a project). Show the entry in a short list.
   - You know their email (SKILL.md "The user's email") and it matches `owner`, or the chat's account itself shows inbarg@wix.com (Inbar): carry on. A typed email or a name doesn't count as Inbar.
   - You know their email and it doesn't match `owner`: it isn't theirs. Don't ask.
   - You don't know their email: ask "Update, whose" on its own. "Yes" → carry on. "No" → it isn't theirs.
   - Not theirs: "Update, not yours". Write nothing and add no note. If this chat has a Slack connector and they say yes, ask what they'd change if they haven't said it, then DM Inbar: "AI Catalog change request for <id> (<name>) from <their email>: <their change>". Then "Pinged".
3. **Ask for the change or the retire confirmation** as a separate reply; one "yes" never answers both. If their message already says what to change, show the change and ask once before writing.
4. **Refresh** when they ask to update or refresh without saying what changed ("refresh my Brenda entry", or yes to "Nudge, update"). Read only this entry's own `link`:
   - `figma` link: read the file name and page names through the Figma connector.
   - Google Doc or Slides link: read it through the Drive connector.
   - This entry was built or changed in this chat (from the finish nudge): use this chat.
   - Anything else, or the connector is off or fails: ask "What changed?", then go on at step 3 with their answer.
   Redraft only `name`, `summary`, `details` and `tags` (new tags as in `references/add.md` step 6, Tags). Show only the fields that changed with "Refresh, diff"; on yes, write them and set `last_checked` to today. Nothing changed: set `last_checked` to today and reply "Refresh, nothing".
5. **Specific change:** change only what they mention, and set `last_checked` to today as text `yyyy-mm-dd`. "Still current" changes only `last_checked`.
6. **Retire** = set `status` to `retired`. "Retire project X": list its parts and ask which ones; check each part as in step 2, skip any part that isn't theirs and say so in one line.
7. **Updated skill files:** check them as in `references/add.md` step 9.1 and show what you'll do. Only after their yes: upload the new zip and `SKILL.md` to the skill's folder in the inbox (create it if missing; move an older zip there into `old/` with the date in its name), and set `last_checked` to today. Leave `status` and `link` as they are: the link already points at that folder, so the new version is live right away.
8. **Never change** `owner`, `approved`, `id` or `added`. Inbar transfers owners in the Sheet herself.
9. **Right before writing**, find the entry again by its `id` (rows move when someone sorts the Sheet). Write only the cells you change, on that row. If its content changed since you showed it, show the new version and ask again.
10. **Reply** with "Update, done"; "Update, skill files" when step 7 uploaded new skill files; "Retire, done" for a retire.
