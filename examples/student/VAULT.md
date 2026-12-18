# Vault contract

This file holds the rules of this vault. Every agent reads it before it creates, edits, moves or checks a note. When a rule here and a habit disagree, the rule wins. When a rule is missing, ask the owner, then add the rule here with `vault-evolve`.

Owner: Sam
Purpose: Follow my courses, keep my lecture notes, and never miss an assignment or an exam.
Last change: 2026-11-28, contract created

## Vault-wide rules

- Notes without a type go to `Inbox/`. The notes that belong at the root stay there: `VAULT.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `Home.md`, `Start here.md`, `About me.md` and `Interview log.md`.
- Dates use `YYYY-MM-DD`. Date and time use `YYYY-MM-DDTHH:mm`.
- Notes link to each other with wikilinks: `[[Note name]]`. A link property holds a wikilink in quotes: `course: "[[Linear algebra]]"`.
- Every typed note has the tag of its type in `tags`, and the properties of its type, in the order below.
- Never delete a note. Notes that are done stay in place, or move to `Archive/<Folder>/` when the type says so.
- Templates live in `Templates/`. Views live in `Views/`.
- Grades are on a scale of 0 to 20.
- A semester is written `2026 autumn` or `2027 spring`.

## Types

### Course

A subject that I follow during one semester. Create one when I enrol.

```yaml
type: course
folder: Courses/
tag: type/course
template: Templates/Course.md
view: Views/Courses.base
file_name: "<Course name>"
properties:
  status:
    kind: text
    required: true
    values: [planned, running, passed, failed, dropped]
    default: planned
  semester:
    kind: text
    required: true
  teacher:
    kind: text
    required: false
  credits:
    kind: number
    required: false
  grade:
    kind: number
    required: false
    description: The final grade, set when the course ends
done:
  when: status = passed or status = failed or status = dropped
  then: archive
sections:
  - Overview
  - Syllabus
  - Grading rules
```

Notes for agents:
- Never change the status to `passed` before a final grade is known.

### Lecture

One class session of a course, with my notes.

```yaml
type: lecture
folder: Lectures/
tag: type/lecture
template: Templates/Lecture.md
view: Views/Lectures.base
file_name: "YYYY-MM-DD <Course name> <Topic>"
properties:
  date:
    kind: date
    required: true
    default: today
  course:
    kind: link
    target: course
    required: true
  topic:
    kind: text
    required: true
  reviewed:
    kind: checkbox
    required: false
    description: Checked when I have read the notes again and fixed the gaps
done:
  when: reviewed = true
  then: stay
sections:
  - Key points
  - Notes
  - Questions
```

Notes for agents:
- Copy each open question of a lecture to the next lecture of the same course, until it is answered.

### Assignment

A piece of work to hand in: an essay, a problem set, a project or a lab report.

```yaml
type: assignment
folder: Assignments/
tag: type/assignment
template: Templates/Assignment.md
view: Views/Assignments.base
file_name: "<Course name> - <Assignment name>"
properties:
  status:
    kind: text
    required: true
    values: [to do, in progress, handed in, graded]
    default: to do
  course:
    kind: link
    target: course
    required: true
  due:
    kind: date
    required: true
  grade:
    kind: number
    required: false
  weight:
    kind: number
    required: false
    description: Share of the final grade, in percent
done:
  when: status = graded
  then: stay
sections:
  - Brief
  - Plan
  - Work
  - Feedback
```

Notes for agents:
- When the status changes to `handed in`, write the date of the hand-in in the Work section.

### Exam

A test, a midterm or a final exam. Create it as soon as the date is known.

```yaml
type: exam
folder: Exams/
tag: type/exam
template: Templates/Exam.md
view: Views/Exams.base
file_name: "<Course name> - <Exam name>"
properties:
  status:
    kind: text
    required: true
    values: [upcoming, revising, taken, graded]
    default: upcoming
  course:
    kind: link
    target: course
    required: true
  date:
    kind: date
    required: true
  grade:
    kind: number
    required: false
  weight:
    kind: number
    required: false
    description: Share of the final grade, in percent
done:
  when: status = graded
  then: stay
sections:
  - Scope
  - Revision plan
  - Result
```

Notes for agents:
- Fill "Scope" with links to the lectures that the exam covers.

## Change log

- 2026-11-28: Contract created with Course, Lecture, Assignment, Exam.
