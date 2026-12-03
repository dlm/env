---
name: wiki
description: File, update or look up knowledge in the personal wiki at ~/repos/dlm/wiki (people, orgs, notes and pages grouped by area). Use when asked to "file this in the wiki", record a conversation or event, add a career story, or recall what's known about a person or organization.
---

# Working with the personal wiki

The wiki is `~/repos/dlm/wiki`. Its `README.md` has the rules (layout, page
shape, upkeep); read it first if you haven't this session. This skill adds
only what the README doesn't cover.

## Filing

1. Follow the README's upkeep steps: read the folder READMEs, search for an
   existing page, update rather than duplicate.
2. Show the user what you'll write and where (pages, log lines, any new
   note) before writing it, unless they already said exactly what to file.
3. Follow-ups are tasks, not wiki content. Propose each one for the tracker
   the org's `CLAUDE.md` names, and create it only once the user says yes.
   Link it from the page's `## Tasks`, and link the page from the task with
   its GitHub URL: `https://github.com/dlm/wiki/blob/main/<path>`.
4. Commit as the README says. Don't push unless the user asks.
5. Report in one line: pages changed, and tasks proposed or created.

## Lookups

For "what do we know about X": grep the wiki, read the matching page, follow
its links one hop if needed, and answer briefly. Fetch the current status of
linked tasks from their tracker rather than trusting the page.
