---
name: wiki-ingest
description: "Adds a source to an LLM wiki: a web page, a PDF or other file, pasted text, or a note of the vault. Keeps a copy of a link or a file in the wiki's raw folder (a note stays where it is, unchanged), writes a source summary, updates every article the source touches, creates articles for new concepts, flags contradictions, and updates the index and the log. Use when the user says 'ingest this', 'add this to the wiki', 'read this for my wiki', 'add this source', drops a file in a wiki's raw folder, or gives a link while a wiki is the topic."
---

# wiki-ingest

Turn one source into knowledge that stays. A source is read once and then lives in the wiki: in its summary, and in every article it changes.

## Steps

1. Read the `## Wikis` section of `VAULT.md`. If it is missing, follow `wiki-create` first. Find the wiki: the one named in the request, or the only one. When several could fit, ask.
2. Read the wiki's index, so that you know what it already covers.
3. Get the source:
   - A file in `raw/`, or a path: read it. Copy an outside file into `raw/` (ask first when it is large).
   - A link: fetch the page if your tool can. Save its text as Markdown in `raw/`, with the link and the date at the top. If your tool returns a summary and not the text, try to get the text another way. If you cannot, say so at the top of the file and do not quote from it. If you cannot fetch the page at all, ask the owner to paste the text or save the page into `raw/`.
   - Pasted text: save it in `raw/` with a title and the date.
   - A note of the vault: read it in place. Do not copy it and do not change it. The source reference is a link to the note. A note with no real content (an empty template) is not a source: say so and ask.
   - With no source named, look in `raw/` for files that have no source summary yet, list them, and ask which ones to ingest.
4. Judge the source in one line: who wrote it, when, primary or second-hand, any interest at play. This sets the confidence of what comes from it.
5. Write the source summary note, by the rules.
6. Update the articles the source touches. For each one: add what is new under the right section, with the link to the source summary. Add the summary to `sources`. Raise or lower `confidence` when the new source confirms or weakens the article. When the source disagrees with the article, keep both claims and name who says what. Then say which claim the evidence supports and why, and set the confidence from that claim. Add the point to Open questions only when the evidence does not favour a side. Set `reviewed: false` on every article whose claims you change, and compute `maturity` again.
7. Create articles for the important concepts, people or tools that the wiki does not have yet. Three good articles beat ten stubs: lesser concepts become links to articles that do not exist yet.
8. Add the links both ways between the new and the changed notes.
9. Update the index (new lines, changed maturity and confidence, the Wanted list) and add an `ingest` entry to the log.
10. Report: the summary, the articles changed and what changed in each (one line), the new articles, any contradiction found, and one or two questions this source raises.

## Several sources

Ingest them one after the other, so that each one sees what the earlier ones added. Update the index and the log once, at the end.

## Rules

- Never edit or delete a file in `raw/`.
- Never write a claim that the source does not make. When you add context from your general knowledge, mark it "(no source)".
- Keep quotes exact, and short.
- A source that is off topic for this wiki: say so, and ask before you ingest it. From a long source that is only partly on topic, use the parts that fit and name them in the summary.
