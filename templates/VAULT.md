# Vault contract

This file holds the rules of this vault. Every agent reads it before it creates, edits, moves or checks a note. When a rule here and a habit disagree, the rule wins. When a rule is missing, ask the owner, then add the rule here with `vault-evolve`.

Owner: <name>
Purpose: <one sentence: what this vault helps the owner do>
Last change: <YYYY-MM-DD>, <what changed>

## Vault-wide rules

- Notes without a type go to `Inbox/`. The notes that belong at the root stay there: `VAULT.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `Home.md`, `Start here.md`, `About me.md` and `Interview log.md`.
- Dates use `YYYY-MM-DD`. Date and time use `YYYY-MM-DDTHH:mm`.
- Notes link to each other with wikilinks: `[[Note name]]`. A link property holds a wikilink in quotes: `client: "[[Acme]]"`.
- Every typed note has the tag of its type in `tags`, and the properties of its type, in the order below.
- Never delete a note. Notes that are done stay in place, or move to `Archive/<Folder>/` when the type says so.
- Templates live in `Templates/`. Views live in `Views/`.
- <other rules from the interview>

## Types

<!-- Copy this block once per type. Keep the YAML keys: the skills read them. Rules for each key: skills/vault-evolve/references/design-rules.md. Delete this comment. -->

### <Type name>

<One or two sentences: what a note of this type is, and when to create one.>

```yaml
type: <type-slug>            # lowercase, dashes: client, reading-note
folder: <Folder>/
tag: type/<type-slug>
template: Templates/<Type name>.md
view: Views/<Folder>.base
file_name: "<rule, for example: <Client name> or YYYY-MM-DD <Topic>>"
properties:
  status:
    kind: text               # text, number, date, datetime, checkbox, list, link
    required: true
    values: [<first>, <second>, <done value>]   # a text property with values holds exactly one of them
    default: <first>         # optional. "today" = the creation date
  <property>:
    kind: <kind>
    required: false
    description: <what goes in it, when it is filled>
  <link property>:
    kind: link
    target: <other-type-slug>   # the type the link points to
    required: false
done:
  when: status = <done value>
  then: stay                 # stay, or archive (move to Archive/<Folder>/)
sections:
  - <Heading 1>
  - <Heading 2>
```

Notes for agents:
- <anything an agent needs to know about this type: who fills what, what to never change>

## Change log

- <YYYY-MM-DD>: Contract created with <types>.
