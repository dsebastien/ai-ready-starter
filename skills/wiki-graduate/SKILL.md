---
name: wiki-graduate
description: "Turns what a wiki article taught into the owner's own notes: reads a substantial or mature article that the owner reviewed, proposes atomic notes (one idea each) or notes of the vault's types from VAULT.md, rewrites them in the owner's voice, creates the approved ones by the vault rules, and links them back to the article. Use when the user says 'graduate this article', 'make notes from the wiki', 'extract my takeaways', 'turn this into permanent notes', 'what should I keep from this wiki', or 'move this into my notes'."
---

# wiki-graduate

The wiki is reference material that the AI wrote. The owner's notes are what the owner thinks. Graduation is the bridge between the two: a few ideas from an article become notes that are really theirs.

## Steps

1. Read all of `VAULT.md`: the types and the vault-wide rules, then the `## Wikis` section.
2. Pick the article. With none named, list the articles that are `mature` or `substantial`, `reviewed: true`, and have an empty `graduated` list, with the most linked first.
   - An article that is not `reviewed: true`: the owner has not checked it yet. Ask them to read it first, or to confirm now that they did. Only then set `reviewed: true`, on their word.
   - An article below `substantial`: say what it lacks and offer `wiki-grow`. Do not graduate it.
3. Find the candidates. Look for ideas worth owning, not for a summary of the article:
   - A definition or a distinction the owner will use again.
   - A model, a method or a rule of thumb.
   - A claim that is not obvious, with its evidence.
   - A link between two ideas.
   - A decision or a next step that the article makes possible.
   - A thing of one of the vault's types: a book, a person, a tool, a project. That candidate is a note of that type.
4. Check each candidate against the vault. Search for notes that already hold the idea. When one exists, propose to add to it, not to create a double.
5. Propose the candidates as a numbered list: title, kind (a type from `VAULT.md`, or a plain note), two lines of content, and where it goes. Wait for the owner's answer for each one: yes, change, or skip.
6. Create the approved notes:
   - A typed note: follow `vault-new-note`, so that folder, name, properties and sections match the contract.
   - A plain note: in the folder the vault-wide rules give for untyped notes, unless the owner names another place.
   - Write it in the first person, in the owner's words and language: 100 to 300 words, one idea. Use what they said in step 5. It is not a copy of the article.
   - Say where it comes from: a link to the wiki article, and the original sources that back the idea. A plain note ends with a "Sources" section. A typed note keeps the sections of its type: put the links in the section of the type that fits best (sources, references, notes), or at the end of its last section.
   - Link to the owner's other notes that relate, when they exist.
7. Update the article: add the new notes to `graduated`, and under an "In my notes" section. This does not change `reviewed`. Add a `graduate` entry to the log.
8. Report the notes created, as links, and the next article worth graduating.

## Rules

- Nothing is created without a yes for that candidate.
- One idea per note. Three notes the owner will use beat ten they will not open again.
- Never copy long passages of the article. The note is the owner's take, and the article stays the reference.
- Keep the confidence honest: when the article is unsure, the note says so.
