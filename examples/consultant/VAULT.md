# Vault contract

This file holds the rules of this vault. Every agent reads it before it creates, edits, moves or checks a note. When a rule here and a habit disagree, the rule wins. When a rule is missing, ask the owner, then add the rule here with `vault-evolve`.

Owner: Ravi
Purpose: Run my consulting work: the clients, what I deliver for each engagement, what is said in meetings, and what I owe.
Last change: 2026-11-28, contract created

## Vault-wide rules

- Notes without a type go to `Inbox/`. The notes that belong at the root stay there: `VAULT.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `Home.md`, `Start here.md`, `About me.md` and `Interview log.md`.
- Dates use `YYYY-MM-DD`. Date and time use `YYYY-MM-DDTHH:mm`.
- Notes link to each other with wikilinks: `[[Note name]]`. A link property holds a wikilink in quotes: `client: "[[Northwind]]"`.
- Every typed note has the tag of its type in `tags`, and the properties of its type, in the order below.
- Never delete a note. Notes that are done stay in place, or move to `Archive/<Folder>/` when the type says so.
- Templates live in `Templates/`. Views live in `Views/`.
- Money amounts are in dollars, without the currency sign.
- Client information is confidential. Never copy it to a note about another client.

## Types

### Client

An organisation that I work for, or could work for. Create one at the first real contact.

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
    values: [prospect, active, dormant, ended]
    default: prospect
  sector:
    kind: text
    required: false
  contact:
    kind: text
    required: false
    description: Name and email of the main contact
  next_step:
    kind: text
    required: false
    description: The one next action, with a date when there is one
done:
  when: status = ended
  then: stay
sections:
  - Context
  - People
  - History
```

Notes for agents:
- A client is never deleted, even when it ends.

### Engagement

One contract with one client, with a scope, a fee and an end.

```yaml
type: engagement
folder: Engagements/
tag: type/engagement
template: Templates/Engagement.md
view: Views/Engagements.base
file_name: "<Client name> - <Engagement name>"
properties:
  status:
    kind: text
    required: true
    values: [proposal, active, on hold, completed, lost]
    default: proposal
  client:
    kind: link
    target: client
    required: true
  fee:
    kind: number
    required: false
    description: The total fee, or the daily rate when the fee is per day
  start:
    kind: date
    required: false
  end:
    kind: date
    required: false
done:
  when: status = completed or status = lost
  then: archive
sections:
  - Objectives
  - Scope
  - Terms
  - Log
```

Notes for agents:
- When an engagement moves to `active`, set the client to `active` too.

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
  engagement:
    kind: link
    target: engagement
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
- Copy each action that I owe to the matching deliverable, or to the `next_step` of the client.

### Deliverable

A report, a workshop, a model or any output that I owe to a client inside an engagement.

```yaml
type: deliverable
folder: Deliverables/
tag: type/deliverable
template: Templates/Deliverable.md
view: Views/Deliverables.base
file_name: "<Client name> - <Deliverable name>"
properties:
  status:
    kind: text
    required: true
    values: [planned, in progress, in review, delivered, accepted]
    default: planned
  engagement:
    kind: link
    target: engagement
    required: true
  due:
    kind: date
    required: false
  delivered_on:
    kind: date
    required: false
done:
  when: status = accepted
  then: stay
sections:
  - What was promised
  - Content
  - Feedback
```

Notes for agents:
- When the status changes to `delivered`, ask for the date and fill `delivered_on`.

## Change log

- 2026-11-28: Contract created with Client, Engagement, Meeting, Deliverable.
