# Vault contract

This file holds the rules of this vault. Every agent reads it before it creates, edits, moves or checks a note. When a rule here and a habit disagree, the rule wins. When a rule is missing, ask the owner, then add the rule here with `vault-evolve`.

Owner: Alex
Purpose: Run a one-person design studio: clients, their projects, and what was said in each meeting.
Last change: 2026-11-26, contract created

## Vault-wide rules

- Notes without a type go to `Inbox/`. The notes that belong at the root stay there: `VAULT.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `Home.md`, `Start here.md`, `About me.md` and `Interview log.md`.
- Dates use `YYYY-MM-DD`. Date and time use `YYYY-MM-DDTHH:mm`.
- Notes link to each other with wikilinks: `[[Note name]]`. A link property holds a wikilink in quotes: `client: "[[Acme]]"`.
- Every typed note has the tag of its type in `tags`, and the properties of its type, in the order below.
- Never delete a note. Notes that are done stay in place, or move to `Archive/<Folder>/` when the type says so.
- Templates live in `Templates/`. Views live in `Views/`.
- Money amounts are in euros, without the currency sign.

## Types

### Client

A company or a person Alex works for, or could work for. Create one at the first real contact.

```yaml
type: client
folder: Clients/
tag: type/client
template: Templates/Client.md
view: Views/Clients.base
file_name: "<Client name>"
properties:
  status:
    kind: text
    required: true
    values: [lead, active, paused, ended]
    default: lead
  contact:
    kind: text
    required: false
    description: Name and email of the main contact
  source:
    kind: text
    required: false
    values: [referral, website, social, returning]
  next_step:
    kind: text
    required: false
    description: The one next action, with a date when there is one
done:
  when: status = ended
  then: stay
sections:
  - Context
  - What they need
  - History
```

Notes for agents:
- A client is never deleted, even when it ends: past clients come back.

### Project

One paid piece of work for one client, with a start and an end.

```yaml
type: project
folder: Projects/
tag: type/project
template: Templates/Project.md
view: Views/Projects.base
file_name: "<Client name> - <Project name>"
properties:
  status:
    kind: text
    required: true
    values: [proposal, active, review, delivered, cancelled]
    default: proposal
  client:
    kind: link
    target: client
    required: true
  budget:
    kind: number
    required: false
  due:
    kind: date
    required: false
done:
  when: status = delivered or status = cancelled
  then: archive
sections:
  - Goal
  - Scope
  - Decisions
  - Log
```

Notes for agents:
- When a project moves to `active`, set the client's status to `active` too.

### Meeting

What was said with a client, and what was decided.

```yaml
type: meeting
folder: Meetings/
tag: type/meeting
template: Templates/Meeting.md
view: Views/Meetings.base
file_name: "YYYY-MM-DD <Client name> <topic>"
properties:
  date:
    kind: date
    required: true
    default: today
  client:
    kind: link
    target: client
    required: true
  project:
    kind: link
    target: project
    required: false
done:
  when: never
  then: stay
sections:
  - Notes
  - Decisions
  - Actions
```

Notes for agents:
- Copy each action from a meeting to the `next_step` of the client when it is the next thing to do.

## Change log

- 2026-11-26: Contract created with Client, Project, Meeting.
