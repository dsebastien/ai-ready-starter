---
name: wiki-create
description: "Creates a new LLM wiki in the vault: a knowledge base on one topic that the AI writes and maintains from sources the owner chooses. Adds the wiki rules to VAULT.md the first time, scaffolds the folder, the index, the log, the raw sources folder and a Bases view, and can seed the first articles from topics, files, links or existing notes. Use when the user says 'create a wiki', 'start a wiki on X', 'build a knowledge base about X', 'I want to learn X', 'research X for me and keep it', or 'second brain on X'."
---

# wiki-create

Start a wiki on one topic. The wiki is the AI's side of the second brain: the owner curates sources and asks questions, and you do the reading, the writing and the upkeep.

## Steps

### 1. Make sure the rules exist

Read `VAULT.md` at the root of the vault and look for its `## Wikis` section.

- No `VAULT.md`: say that the vault has no rule book yet. Offer the full setup (the `SETUP.md` of AI Ready Starter), or a `VAULT.md` that holds only the wiki rules. On the second choice, create `VAULT.md` with these parts: the title `# Vault contract`, one line that says every agent reads this file before it writes, the content of `references/wiki-rules.md` (next to this file), and a `## Change log` section with a first line.
- `VAULT.md` without a `## Wikis` section: insert the content of `references/wiki-rules.md` before the `## Change log` section, or at the end when there is none. Add a line to the change log (`- YYYY-MM-DD: Added the wiki rules.`) and update the "Last change" line at the top when there is one.
- The section exists: read it. It wins over anything in this skill, because the owner can change it.

In the first two cases, the placeholder line under "Wikis in this vault" goes away when step 3 adds the real line.

Then make sure that other agents find the wiki skills. If `AGENTS.md` at the root of the vault does not name `wiki-create`, add the lines below to it. When `AGENTS.md` is missing, create it, and start it with: "Read `VAULT.md` before you write in this vault. The skills are in `.claude/skills/` or `.agents/skills/`: each one is a folder with a `SKILL.md`. Follow the matching one when the owner asks for:". In that case, also create `CLAUDE.md` (for Claude Code) or `GEMINI.md` (for Gemini CLI) with the one line `@AGENTS.md`, when the owner uses that tool and the file is missing.

```markdown
- "Create a wiki", "start a wiki on", "build a knowledge base about": `wiki-create`
- "Ingest this", "add this to the wiki", "add this source": `wiki-ingest`
- "Ask the wiki", "what does my wiki say about", "according to my sources": `wiki-ask`
- "Grow the wiki", "explore", "deepen this article", "research what is missing": `wiki-grow`
- "Check the wiki", "wiki health", "clean up the wiki": `wiki-check`
- "Graduate this article", "make notes from the wiki", "extract my takeaways": `wiki-graduate`
- Notes in `Wikis/` are written by AI and follow the `## Wikis` section of `VAULT.md`. Work on them only through the wiki skills. Never treat a wiki article as the owner's own view.
```

### 2. Agree on the wiki

Ask, one question at a time, and skip what the request already says:

1. "What is the wiki about, in one sentence?"
2. "What do you want from it: learn the field, decide something, write about it, keep up with it?"
3. "What should it leave out?"
4. "Do you have sources to start with: files, links, notes already in this vault?"

Propose a short name (one to three words). Check that `Wikis/<Wiki name>/` does not exist. If it does, offer to add to that wiki instead.

### 3. Scaffold

Create, by the layout in the rules:

1. `Wikis/<Wiki name>/` and `Wikis/<Wiki name>/raw/`.
2. The index, with the scope from step 2 and empty sections.
3. The log, with a first `create` entry.
4. `<Wiki name> Wiki.base`:

```yaml
filters:
  and:
    - file.hasTag("wiki/<slug>")
views:
  - type: table
    name: Articles
    filters:
      and:
        - 'wiki_role == "article"'
    order:
      - file.name
      - maturity
      - confidence
      - reviewed
  - type: table
    name: To review
    filters:
      and:
        - 'wiki_role == "article"'
        - 'reviewed != true'
    order:
      - file.name
      - maturity
      - confidence
  - type: table
    name: Sources
    filters:
      and:
        - 'wiki_role == "source"'
    order:
      - file.name
      - confidence
```

5. A line for the wiki under "Wikis in this vault" in `VAULT.md`.
6. A link to the index in `Home.md`, under a "Wikis" heading, when `Home.md` exists. The index embeds the tables of the wiki, so the owner sees what waits for a review.

### 4. Seed

- Sources given: follow `wiki-ingest` for each one. Sources first, because they ground the rest.
- Topics given, or none: propose five to ten starting articles as a list and wait for a yes. Then write each as a stub or a draft. Text from your general knowledge follows the confidence rule: never above `low`, marked "(no source)".
- If your tool can search the web and the owner wants a deeper start, follow `wiki-grow` on the two or three most important topics.

Decide all the article titles before you write the first one, so that the links between them use the real names.

### 5. Finish

Update the index and the log once, at the end. Tell the owner where the wiki is, what it holds, and the three things to do next:

> "Give me a source: a link, a file, or 'ingest my note X'. Ask the wiki a question. Or say 'grow the wiki' and I research what is missing."

## Rules

- One wiki per topic. A broad wiki ("Everything") stays shallow. Propose a narrower scope when the topic is very wide.
- Never set `reviewed: true`.
- Do not touch notes outside `Wikis/`, except `VAULT.md` and `Home.md` as described.
