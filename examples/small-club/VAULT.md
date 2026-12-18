# Vault contract

This file holds the rules of this vault. Every agent reads it before it creates, edits, moves or checks a note. When a rule here and a habit disagree, the rule wins. When a rule is missing, ask the owner, then add the rule here with `vault-evolve`.

Owner: Lena
Purpose: Run a local hobby club with volunteers: who the members are, which events we hold, and who does which task.
Last change: 2026-11-28, contract created

## Vault-wide rules

- Notes without a type go to `Inbox/`. The notes that belong at the root stay there: `VAULT.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `Home.md`, `Start here.md`, `About me.md` and `Interview log.md`.
- Dates use `YYYY-MM-DD`. Date and time use `YYYY-MM-DDTHH:mm`.
- Notes link to each other with wikilinks: `[[Note name]]`. A link property holds a wikilink in quotes: `event: "[[2027-03-12 Spring tournament]]"`.
- Every typed note has the tag of its type in `tags`, and the properties of its type, in the order below.
- Never delete a note. Notes that are done stay in place, or move to `Archive/<Folder>/` when the type says so.
- Templates live in `Templates/`. Views live in `Views/`.
- Money amounts are in euros, without the currency sign.
- Keep member data to the minimum: a name, a way to reach the person, and the membership. Never write health data, ages of children or home addresses.

## Types

### Member

A person who belongs to the club, or who used to. Create one when a person joins.

```yaml
type: member
folder: Members/
tag: type/member
template: Templates/Member.md
view: Views/Members.base
file_name: "<First name> <Last name>"
properties:
  status:
    kind: text
    required: true
    values: [trial, active, inactive, left]
    default: trial
  joined:
    kind: date
    required: false
  contact:
    kind: text
    required: false
    description: Email or phone number
  fee_paid_until:
    kind: date
    required: false
  volunteer:
    kind: checkbox
    required: false
    description: Checked when the person helps with events or tasks
done:
  when: status = left
  then: archive
sections:
  - About
  - Interests
  - History
```

Notes for agents:
- Never delete a member who left. The note moves to the archive, so the history stays.

### Event

A training, a tournament, a meeting, a trip or a party that the club holds.

```yaml
type: event
folder: Events/
tag: type/event
template: Templates/Event.md
view: Views/Events.base
file_name: "YYYY-MM-DD <Event name>"
properties:
  status:
    kind: text
    required: true
    values: [idea, planned, confirmed, held, cancelled]
    default: idea
  kind:
    kind: text
    required: true
    values: [training, tournament, meeting, trip, party, other]
  date:
    kind: date
    required: false
  place:
    kind: text
    required: false
  budget:
    kind: number
    required: false
done:
  when: status = held or status = cancelled
  then: archive
sections:
  - Plan
  - Who comes
  - Budget
  - After the event
```

Notes for agents:
- An event is `confirmed` only when it has a date, a place and an owner for every open task.
- Write what went well and what to change in "After the event".

### Task

One job that a volunteer does, often for an event. A task has one owner.

```yaml
type: task
folder: Tasks/
tag: type/task
template: Templates/Task.md
view: Views/Tasks.base
file_name: "<Task in a few words>"
properties:
  status:
    kind: text
    required: true
    values: [to do, in progress, blocked, done]
    default: to do
  owner:
    kind: link
    target: member
    required: false
  event:
    kind: link
    target: event
    required: false
  due:
    kind: date
    required: false
done:
  when: status = done
  then: archive
sections:
  - What to do
  - Notes
```

Notes for agents:
- A task with no owner is a problem. Remind me of it once, with the list of volunteers.
- Set an owner only to a member whose `volunteer` is checked, unless I say otherwise.

## Change log

- 2026-11-28: Contract created with Member, Event, Task.
