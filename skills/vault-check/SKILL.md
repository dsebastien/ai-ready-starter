---
name: vault-check
description: "Checks the notes of the vault against the rules in VAULT.md and reports what breaks them: missing required properties, values that are not allowed, notes in the wrong folder, missing type tags, broken link properties, done notes not archived, notes that look typed but are not. Offers fixes in small batches. Use when the user says 'check my vault', 'what is broken', 'clean up my notes', 'audit my vault', or after a big import."
---

# vault-check

Compare the vault with its contract and tell the owner where they differ. Report first. Fix only after a yes.

## Steps

1. Read `VAULT.md`. For each type, note its folder, tag, properties (required, kind, allowed values, link targets) and done rule.
2. For each type, collect its notes: every note in its folder, plus every note anywhere with its tag. Skip hidden folders (`.obsidian`, `.claude`, `.agents`), the kit folder (`ai-ready-starter/`) when it is still there, the wikis folder (`Wikis/`, which `wiki-check` looks after), and the templates and views folders: a template carries the tag of its type but is not a note of the type. On a large vault, use a file search (`grep`, `rg`) on the tag and on the frontmatter instead of reading every file.
3. Check each note:
   - Tag: the note has the type's tag.
   - Folder: the note is in the type's folder (or in `Archive/<Folder>/` when the type archives).
   - Required properties: present and not empty. A missing key and an empty value are both "missing". An optional property that is empty is fine.
   - Allowed values: a property with `values:` holds one of them (compare exactly, but report case or spacing slips as "easy fix"). For any other value, propose the closest allowed value. When two allowed values could fit ("done" for `taught` or `reviewed`), list both and let the owner pick.
   - Kinds: a `date` holds a date in the vault format, a `number` a number, a `checkbox` true or false, a `link` a wikilink.
   - Links: each link property points to a note that exists, and of the `target:` type when one is set.
   - Done rule: a note whose status is the done value is archived when `then: archive`.
   - Other names: a key that means the same as a contract property (`state` for `status`), or a value that means the same as an allowed value (`ongoing` for `active`). Propose the rename.
   - File name: the name follows the type's `file_name:` rule. Report it. A rename always needs its own yes.
4. Look for untyped notes: a note in a type's folder without its tag, or a note anywhere whose title or properties match a type, is "probably a <type>". Any other note outside the inbox and the type folders breaks the inbox rule: propose to move it to the inbox (a move needs a yes). This does not apply to the folders that step 2 skips, or to the notes that belong at the root: `VAULT.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `Home.md`, `Start here.md`, `About me.md` and `Interview log.md`.
5. Report, grouped by type. Start with the counts and the one fix that clears the most problems. Then list at most ten notes per problem (say how many more). Number every problem so the owner can answer "fix 1 and 3". For each problem, say the fix you would make.
6. Fix only what the owner approves, one numbered problem at a time. After each batch, say what you changed, as links.

## How to fill a missing value

- Take it from the note itself when it is clear: a date in the file name, a client named in the title, a status written in the body. Mark it as a guess in the report.
- When the source can be read two ways (`12-11-2026`: 12 November or 11 December), ask.
- When there is no signal, propose the `default:` and mark it as a guess. With no default, ask, or leave it and list the note.
- A note with no properties block gets one, at the very top, between `---` lines. That is not a change to the body.
- A link written as plain text (`client: Acme`) becomes a quoted wikilink (`client: "[[Acme]]"`) when the note exists. That fix is safe.

## Rules

- Never delete a note. Never change the body of a note, only its properties, its tag, or its place.
- Keep the tags a note already has. Add the type tag next to them.
- The owner's rules in `VAULT.md` come first: when one asks you to ask before you edit some notes, ask.
- A move or a rename needs a yes for that batch, even when the contract asks for it.
- If many notes break the same rule in the same way, the rule may be wrong, not the notes. Say so, and offer `vault-evolve` to change the rule instead.
- End with one line: the single fix that clears the most problems.
