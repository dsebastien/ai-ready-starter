# Vault contract

This file holds the rules of this vault. Every agent reads it before it creates, edits, moves or checks a note. When a rule here and a habit disagree, the rule wins. When a rule is missing, ask the owner, then add the rule here with `vault-evolve`.

Owner: Marie
Purpose: Plan and follow my high-school classes: one note per class, one per lesson, and the resources I reuse.
Last change: 2026-11-28, contract created

## Vault-wide rules

- Notes without a type go to `Inbox/`. The notes that belong at the root stay there: `VAULT.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `Home.md`, `Start here.md`, `About me.md` and `Interview log.md`.
- Dates use `YYYY-MM-DD`. Date and time use `YYYY-MM-DDTHH:mm`.
- Notes link to each other with wikilinks: `[[Note name]]`. A link property holds a wikilink in quotes: `class: "[[10th History 2026-2027]]"`.
- Every typed note has the tag of its type in `tags`, and the properties of its type, in the order below.
- Never delete a note. Notes that are done stay in place, or move to `Archive/<Folder>/` when the type says so.
- Templates live in `Templates/`. Views live in `Views/`.
- Never write personal data about a student in this vault. Use the class, not the name.
- A school year runs from September to June. Write it as `2026-2027`.

## Types

### Class

A group of students that I teach one subject during one school year. Create one at the start of the year, for each group.

```yaml
type: class
folder: Classes/
tag: type/class
template: Templates/Class.md
view: Views/Classes.base
file_name: "<Level> <Subject> <School year>"
properties:
  status:
    kind: text
    required: true
    values: [planned, running, finished]
    default: planned
  subject:
    kind: text
    required: true
  level:
    kind: text
    required: true
    description: The year or grade, for example 10th
  school_year:
    kind: text
    required: true
    description: For example 2026-2027
  room:
    kind: text
    required: false
done:
  when: status = finished
  then: archive
sections:
  - Goals
  - Programme
  - Notes
```

Notes for agents:
- Never add the name of a student to a class note.

### Lesson

One session with one class. Create it when the lesson is planned, not after it.

```yaml
type: lesson
folder: Lessons/
tag: type/lesson
template: Templates/Lesson.md
view: Views/Lessons.base
file_name: "YYYY-MM-DD <Class> <Topic>"
properties:
  status:
    kind: text
    required: true
    values: [idea, planned, ready, taught, reviewed]
    default: idea
  date:
    kind: date
    required: false
  class:
    kind: link
    target: class
    required: true
  topic:
    kind: text
    required: true
done:
  when: status = reviewed
  then: stay
sections:
  - Objectives
  - Plan
  - Resources
  - After the lesson
```

Notes for agents:
- A lesson is `ready` only when its plan and its resources are filled.
- Write what to change next time in "After the lesson", then set the status to `reviewed`.

### Resource

A worksheet, a text, a video, a quiz or a website that I use in lessons and want to find again.

```yaml
type: resource
folder: Resources/
tag: type/resource
template: Templates/Resource.md
view: Views/Resources.base
file_name: "<Resource title>"
properties:
  kind:
    kind: text
    required: true
    values: [worksheet, text, video, quiz, website, other]
  subject:
    kind: text
    required: true
  class:
    kind: link
    target: class
    required: false
  source:
    kind: text
    required: false
    description: The link or the place where the file is kept
  rating:
    kind: number
    required: false
    description: From 1 to 5, set after a lesson that used it
done:
  when: never
  then: stay
sections:
  - What it is
  - How I use it
  - Remarks
```

Notes for agents:
- When a lesson uses a resource, link the resource in the lesson, and fill the `rating` of the resource after the lesson.

## Change log

- 2026-11-28: Contract created with Class, Lesson, Resource.
