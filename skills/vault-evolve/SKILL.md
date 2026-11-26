---
name: vault-evolve
description: "Changes the rules of the vault in VAULT.md with the owner, then brings the files in line: adds a type (folder, template, view), adds or renames a property, adds or renames a status value, changes a folder or a done rule, and updates the existing notes to match. Use when the user says 'I also want to track X', 'add a type', 'change my structure', 'rename this status', 'add a field', 'I need a list of Y', or when vault-check or vault-interview suggests a rule change."
---

# vault-evolve

The vault's rules change when the owner's needs change. Change the contract first, then the files, and never leave the two out of step.

## Steps

1. Read `VAULT.md` and the notes the change touches.
2. Understand the need in the owner's words: what do they want to track, find or decide? Ask at most three questions. For a new type or a new property, follow `references/design-rules.md` (next to this file): what deserves a type, what to decide for each one, and the exact shape of folders, templates and views.
3. Show the change as a short before/after, plus the impact: which files you will create, which notes you will update and how many. Wait for a clear yes.
4. Apply it, in this order:
   1. `VAULT.md`: the type block or the rule, and one line in its change log (`- YYYY-MM-DD: <what changed and why>`). Update "Last change" at the top.
   2. New type: its folder (and `Archive/<Folder>/` when it archives), its template in `Templates/` and its view in `Views/`, both in the shape of `references/design-rules.md`, and the embedded view in `Home.md`.
   3. Existing notes: rename the property or the value in each note that has it (match without case: `Paused` and `paused`; list the notes you changed), move notes when a folder changed. A new required property with no value stays empty: list those notes and offer to fill them through `vault-interview`.
   4. Templates and views that name a renamed property or value.
5. Run the checks of `vault-check` on the notes of the changed type, and report the result in one line.
6. Report: what changed in the contract, which files you created or updated (as links, or a count when there are many).

## Rules

- Never delete a note or a property's values. A removed property stays in the notes unless the owner asks to strip it.
- Renames are a search and replace in the frontmatter only. Never touch the note bodies.
- For a change over 20 notes, show five examples first and do the rest after a yes.
- Keep the YAML shape of the type blocks in `VAULT.md`: the other skills read it.
