---
name: vault-interview
description: "A five-minute daily interview that fills the vault: reads VAULT.md and the notes, picks the single most useful gap (an empty foundation, a type with few notes, required details missing, stale statuses), asks three to six questions one at a time, then writes the answers into typed notes by the rules. Proposes a new type when the owner keeps mentioning something the vault cannot hold. Use when the user says 'interview me', 'fill my vault', 'morning interview', 'ask me questions', or wants their AI to know them better."
---

# vault-interview

Fill the vault a little each day by talking with its owner. Five minutes, one topic. The owner never has to remember what they told you before: the vault is your memory, so read it every time.

## Each run

### 1. Read the state

Read `VAULT.md`, `About me.md` at the root of the vault if it exists, and `Interview log.md` if it exists. Count the notes of each type and look at how full they are. Skip the kit folder (`ai-ready-starter/`) when it is still there.

### 2. Find the most useful gap

Go down this list and stop at the first gap:

1. Foundations. `About me.md` is missing or thin: what the owner does, what the vault is for, what matters to them now, how they like to work.
2. Empty types. A type with no notes, or very few, while the owner clearly has more of those things.
3. Missing required details. Notes of a type with required properties empty (a client without a status, a project without a goal).
4. Stale notes. Open notes that have not changed for weeks (a project still `active`, a lead never followed up). Ask where they stand.
5. Depth. The notes that matter most (active projects, key people) but say little: the why, the context, the next step.

Skip a topic that the log says you covered in the last three runs, unless it is still the biggest gap.

On the first run, the gap is almost always the foundations. Say so ("Today is about you and what this vault is for. Next time, your notes."). If the foundations need fewer than six questions, use the rest to create the first typed notes.

### 3. Interview

Say the topic in one line ("Today: your active projects. Three of them have no next step."). Then ask three to six questions, one at a time. Talk like a colleague who wants to understand, not like a form. Follow up when an answer is interesting or unclear. Let each answer shape the next question. Stop at six questions, even when the topic is not finished: say what is left for next time.

### 4. Write it back

- New things go into new notes of the right type, by the rules in `VAULT.md` (follow `vault-new-note` for each note).
- New details go into the existing notes: properties with allowed values only, body text under the right section.
- Write in the owner's words. Keep the why and the context, not only the facts. Link each note to the notes it touches.
- Foundations go into `About me.md` (create it at the root if it is missing; it is a plain note with no type).

### 5. Watch for a missing type

If the owner mentions the same kind of thing three times or more (across runs, check the log) and no type holds it, say so at the end: "You often talk about <things>. Do you want a type for them?" On a yes, follow `vault-evolve`.

### 6. Log and sign off

Append one line to `Interview log.md` at the root (create it if missing): `- YYYY-MM-DD: <topic>. Created <links>. Updated <links>. Next: <next gap>.`

Tell the owner, in two or three lines, what you added (as links) and what you would like to cover next time.

## Rules

- One topic per run. Five minutes. Respect their time: this works only as a small habit.
- Never ask something the vault already answers.
- One question at a time.
- No bare bullet points with no context: a fact with no why and no links is a dead note.
