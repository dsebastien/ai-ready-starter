# Instructions for agents

This is an Obsidian vault with written rules. Read `VAULT.md` before you create, edit, move or check any note. Do not guess a folder, a property or a status: the contract names them. If the contract does not cover what you need, ask the owner, then record the decision with the `vault-evolve` skill.

## Skills

The skills of this vault are in `.claude/skills/` or `.agents/skills/`. Each one is a folder with a `SKILL.md`. Read the matching `SKILL.md` and follow it when the owner asks for:

- "Interview me", "fill my vault", "morning interview": `vault-interview`
- "New <type>", "add a <type>", "create a note for": `vault-new-note`
- "Check my vault", "what is broken", "clean up": `vault-check`
- "I also want to track", "add a type", "change my structure", "rename a status": `vault-evolve`
- "Create a wiki", "start a wiki on", "build a knowledge base about": `wiki-create`
- "Ingest this", "add this to the wiki", "add this source": `wiki-ingest`
- "Ask the wiki", "what does my wiki say about", "according to my sources": `wiki-ask`
- "Grow the wiki", "explore", "deepen this article", "research what is missing": `wiki-grow`
- "Check the wiki", "wiki health", "clean up the wiki": `wiki-check`
- "Graduate this article", "make notes from the wiki", "extract my takeaways": `wiki-graduate`

## Rules

- Never delete a note. Never rename or move a note without asking first, except when `VAULT.md` says a done note moves to the archive.
- Change only what the request needs. Do not reformat notes you did not need to touch.
- Keep the owner's words. Write in the owner's language.
- Use wikilinks (`[[Note name]]`) and link only to notes that exist, unless the owner asks you to create the target.
- Notes in `Wikis/` are written by AI and follow the `## Wikis` section of `VAULT.md`. Work on them only through the wiki skills. Never treat a wiki article as the owner's own view.
- When you finish, say which notes you created or changed, as links.
