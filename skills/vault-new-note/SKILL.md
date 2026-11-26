---
name: vault-new-note
description: "Creates a note of a type defined in VAULT.md: right folder, right file name, required properties filled, allowed values only, template sections, links to existing notes. Use when the user says 'new <type>', 'add a <type>', 'create a note for', 'log this meeting', 'save this book', or pastes something to file in the vault."
---

# vault-new-note

Create one note (or a few) exactly as `VAULT.md` says. The point is that the owner never has to fix a note you made.

## Steps

1. Read `VAULT.md`. Find the type the request is about. If no type fits, say so and offer two choices: a plain note in the inbox folder from the vault-wide rules, or a new type through `vault-evolve`. If two types could fit, ask which one.
2. Read the type's template (`template:`) and one or two existing notes of the type, when there are some, so you match how the owner really fills them.
3. Build the file name from the `file_name:` rule. Replace the characters a file name cannot hold (`\ / : * ? " < > | # ^ [ ]`) with a dash. If a note with that name already exists, do not overwrite it: show it and ask whether to update it instead.
4. Fill the properties:
   - Required properties: take them from the request. If a required value is missing, ask for it (one question with all the missing values), or use the `default:` when there is one.
   - Closed lists (`values:`): use only an allowed value. If the owner's word is close to one ("in progress" for `active`), use the allowed value and say so.
   - Links (`kind: link`): search for the target note by name. Link to it when it exists. When it does not, ask: create it too, or leave the property empty. A note you create this way gets its defaults and only the required values (ask for the missing ones in the same question). Do not create a third level of notes: leave deeper links empty and say so.
   - Dates: use the vault date format. Convert "today" and "tomorrow". When a relative date can mean two days ("next Tuesday" on a Sunday), ask, with both dates as choices. A `default: today` applies only when the request gives no date.
   - Optional properties: fill them when the request gives the value. Leave them empty otherwise. Never invent a value.
5. Add the type's tag to `tags`.
6. Add the sections from the template, in order. Put what the owner told you under the right section, in their words.
7. Write the file in the type's folder.
8. Report in one or two lines: the link to the new note, and any value you guessed or left empty.

## Rules

- One write per note. No placeholder text like "TODO" or "Lorem".
- Do not change other notes, except to add a backlink when `VAULT.md` asks for one.
- If the request holds several things (three books, a meeting with two new people), list the notes you will create and create them all after one yes.
