# Vault contract

This file holds the rules of this vault. Every agent reads it before it creates, edits, moves or checks a note. When a rule here and a habit disagree, the rule wins. When a rule is missing, ask the owner, then add the rule here with `vault-evolve`.

Owner: Dr. Noor
Purpose: Keep what I read, what I learn from it, and the studies I run, so that each claim leads back to its source and each question to its evidence.
Last change: 2026-11-28, contract created

## Vault-wide rules

- Notes without a type go to `Inbox/`. The notes that belong at the root stay there: `VAULT.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `Home.md`, `Start here.md`, `About me.md` and `Interview log.md`.
- Dates use `YYYY-MM-DD`. Date and time use `YYYY-MM-DDTHH:mm`.
- Notes link to each other with wikilinks: `[[Note name]]`. A link property holds a wikilink in quotes: `source: "[[Smith 2021 Sleep and memory]]"`.
- Every typed note has the tag of its type in `tags`, and the properties of its type, in the order below.
- Never delete a note. Notes that are done stay in place, or move to `Archive/<Folder>/` when the type says so.
- Templates live in `Templates/`. Views live in `Views/`.
- Every claim in a literature note names its page or section in the source.
- Quotes are in quotation marks. Everything else is in my own words.

## Types

### Source

A paper, a book, a report or a dataset that I read or plan to read. Create one when I first save it.

```yaml
type: source
folder: Sources/
tag: type/source
template: Templates/Source.md
view: Views/Sources.base
file_name: "<First author> <Year> <Short title>"
properties:
  status:
    kind: text
    required: true
    values: [to read, reading, read]
    default: to read
  kind:
    kind: text
    required: true
    values: [paper, book, report, dataset, other]
  authors:
    kind: text
    required: true
  year:
    kind: number
    required: true
  link:
    kind: text
    required: false
    description: DOI or URL
  priority:
    kind: text
    required: false
    values: [low, medium, high]
done:
  when: status = read
  then: stay
sections:
  - Summary
  - Why it matters
  - Cited by
```

Notes for agents:
- When a source is `read`, make sure at least one literature note links to it.

### Literature note

What one source says about one idea, in my own words, with the page or section of each claim.

```yaml
type: literature-note
folder: Literature/
tag: type/literature-note
template: Templates/Literature note.md
view: Views/Literature.base
file_name: "<Source file name> - <Idea>"
properties:
  source:
    kind: link
    target: source
    required: true
  question:
    kind: link
    target: question
    required: false
  confidence:
    kind: text
    required: false
    values: [low, medium, high]
    description: How far I trust the claim, after looking at the method
  date:
    kind: date
    required: true
    default: today
done:
  when: never
  then: stay
sections:
  - Claim
  - Evidence
  - Method
  - My thoughts
```

Notes for agents:
- Never merge two sources in one literature note. One source, one idea.

### Study

An experiment, a survey or an analysis that I run or plan to run.

```yaml
type: study
folder: Studies/
tag: type/study
template: Templates/Study.md
view: Views/Studies.base
file_name: "<Short study name>"
properties:
  status:
    kind: text
    required: true
    values: [idea, designed, running, analysing, written up, abandoned]
    default: idea
  question:
    kind: link
    target: question
    required: true
  method:
    kind: text
    required: false
    values: [experiment, survey, interview, analysis, review]
  start:
    kind: date
    required: false
  end:
    kind: date
    required: false
done:
  when: status = written up or status = abandoned
  then: archive
sections:
  - Hypothesis
  - Design
  - Data
  - Results
  - Log
```

Notes for agents:
- Never edit the Hypothesis after the status is `running`. Add a dated line in the Log instead.

### Question

An open research question that I want to answer. Create one when a question comes back a second time.

```yaml
type: question
folder: Questions/
tag: type/question
template: Templates/Question.md
view: Views/Questions.base
file_name: "<The question, short>"
properties:
  status:
    kind: text
    required: true
    values: [open, in progress, answered, dropped]
    default: open
  importance:
    kind: text
    required: false
    values: [low, medium, high]
  next_step:
    kind: text
    required: false
    description: The one next action, with a date when there is one
done:
  when: status = answered or status = dropped
  then: stay
sections:
  - Why it matters
  - What I know
  - What I need
```

Notes for agents:
- A question is `answered` only when a study or a literature note holds the evidence. Link it in "What I know".

## Change log

- 2026-11-28: Contract created with Source, Literature note, Study, Question.
