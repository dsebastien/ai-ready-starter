# Vault contract

This file holds the rules of this vault. Every agent reads it before it creates, edits, moves or checks a note. When a rule here and a habit disagree, the rule wins. When a rule is missing, ask the owner, then add the rule here with `vault-evolve`.

Owner: Jo
Purpose: Carry my books and articles from idea to publication: the projects, the ideas that feed them, the characters and topics they hold, and each draft with its stage.
Last change: 2026-11-28, contract created

## Vault-wide rules

- Notes without a type go to `Inbox/`. The notes that belong at the root stay there: `VAULT.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `Home.md`, `Start here.md`, `About me.md` and `Interview log.md`.
- Dates use `YYYY-MM-DD`. Date and time use `YYYY-MM-DDTHH:mm`.
- Notes link to each other with wikilinks: `[[Note name]]`. A link property holds a wikilink in quotes: `project: "[[The lighthouse novel]]"`.
- Every typed note has the tag of its type in `tags`, and the properties of its type, in the order below.
- Never delete a note. Notes that are done stay in place, or move to `Archive/<Folder>/` when the type says so.
- Templates live in `Templates/`. Views live in `Views/`.
- Word counts are whole numbers. They count words, not pages.
- Agents never rewrite my prose in a draft. They propose changes in a separate note or in the chat.

## Types

### Project

One book, article, story or series that I write. Create one when I decide to work on it.

```yaml
type: project
folder: Projects/
tag: type/project
template: Templates/Project.md
view: Views/Projects.base
file_name: "<Project title>"
properties:
  status:
    kind: text
    required: true
    values: [idea, outlining, writing, revising, submitted, published, shelved]
    default: idea
  kind:
    kind: text
    required: true
    values: [book, article, story, essay, other]
  target_words:
    kind: number
    required: false
  deadline:
    kind: date
    required: false
  venue:
    kind: text
    required: false
    description: The publisher, the magazine or the site
done:
  when: status = published or status = shelved
  then: archive
sections:
  - Premise
  - Audience
  - Outline
  - Log
```

Notes for agents:
- When a draft of a project reaches the stage `final`, offer to set the project to `submitted`.

### Idea

A thought that may become a scene, an argument, a title or a whole project. Capture it fast, sort it later.

```yaml
type: idea
folder: Ideas/
tag: type/idea
template: Templates/Idea.md
view: Views/Ideas.base
file_name: "<Idea in a few words>"
properties:
  status:
    kind: text
    required: true
    values: [new, developing, used, parked]
    default: new
  project:
    kind: link
    target: project
    required: false
  captured:
    kind: date
    required: true
    default: today
done:
  when: status = used or status = parked
  then: stay
sections:
  - The idea
  - Where it could go
```

Notes for agents:
- An idea without a project stays in `Ideas/`. Never create a project for it without asking.

### Element

A character, a place or a topic that a project keeps coming back to. It holds the facts, so that the text stays consistent.

```yaml
type: element
folder: Elements/
tag: type/element
template: Templates/Element.md
view: Views/Elements.base
file_name: "<Name>"
properties:
  kind:
    kind: text
    required: true
    values: [character, place, topic, object]
  project:
    kind: link
    target: project
    required: true
  role:
    kind: text
    required: false
    description: Its part in the project, in one line
done:
  when: never
  then: stay
sections:
  - Description
  - Facts
  - Appearances
```

Notes for agents:
- When a fact in a draft disagrees with the Facts section of an element, tell me. Never pick one silently.

### Draft

One version of a text, or of one part of a text, at one stage.

```yaml
type: draft
folder: Drafts/
tag: type/draft
template: Templates/Draft.md
view: Views/Drafts.base
file_name: "<Project title> - <Part> v<number>"
properties:
  stage:
    kind: text
    required: true
    values: [outline, first draft, revision, polish, final]
    default: outline
  project:
    kind: link
    target: project
    required: true
  words:
    kind: number
    required: false
  updated:
    kind: date
    required: false
    description: The date of the last real edit
done:
  when: stage = final
  then: stay
sections:
  - Intent
  - Text
  - Feedback
```

Notes for agents:
- A new version is a new note with the next number. Never overwrite an earlier draft.

## Change log

- 2026-11-28: Contract created with Project, Idea, Element, Draft.
