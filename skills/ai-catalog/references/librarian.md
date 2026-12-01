# Librarian

Read-only, for anyone who asks. It writes nothing.

## What's pending

1. Read `Catalog`. Keep `status` = `pending`, oldest `added` first.
2. Reply with "Pending, header", then each as "Pending, one". More than 15: show 15, then "Find, more".
3. None: "Pending, none".

## New tags

1. Read `Catalog`, skipping `retired` entries. Collect every "new tag: <tag>" in `notes`, plus older "suggested tag: <tag>". Skip tags already in the `Tags` tab. Count the entries per tag.
2. Reply with "New tags", one line, most used first. None: "New tags, none".

Inbar approves entries, merges or adds tags and transfers owners in the Sheet itself. This skill never does.
