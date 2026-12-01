---
name: wiki-ask
description: "Answers a question from an LLM wiki: reads the index, then the relevant articles and source summaries, and writes an answer with links to the articles it used, its confidence, the contradictions and the gaps. Saves a good answer back into the wiki as a new article, so that questions make the wiki grow. Use when the user says 'ask the wiki', 'what does my wiki say about X', 'according to my sources', 'compare X and Y from the wiki', or asks a question on the topic of an existing wiki."
---

# wiki-ask

Answer from the wiki, not from memory. The value of the wiki is that every answer can be traced to a source the owner chose.

## Steps

1. Read the `## Wikis` section of `VAULT.md` and find the wiki. When the question could belong to several wikis, ask, or answer from each and say which said what.
2. Read the index. Pick the articles and source summaries that bear on the question.
3. Read them in full. Follow their links one step further when they matter. Search the wiki folder for the key terms of the question, in case the index missed a note. For a hard question, split it into smaller questions and answer each one first.
4. Write the answer:
   - The answer first, in a few sentences.
   - Then the evidence, each point with a link to the article or the source summary it comes from.
   - Then what the wiki is unsure about: low confidence, sources that disagree.
   - Then what the wiki does not cover. Say plainly "the wiki has nothing on this" when that is the case. You can add what you know from general knowledge, in a separate paragraph that starts with "Outside the wiki:".
   - Use a table for a comparison, and a dated list for a timeline.
5. Save it back when the answer is new knowledge: a synthesis, a comparison, or a conclusion that no single article holds. Ask first, unless the owner said to always save. The new article follows the rules: its `sources` are the source summaries behind the answer, the articles it draws on go under Related, `reviewed: false`, maturity computed. Link it from the articles it draws on.
6. Turn the gaps into work in the index. A missing topic that an article links to goes under "Wanted". A missing topic that no article links to, and every open point, goes under "Questions to explore".
7. Add an `ask` entry to the log: the question, the notes used, and the link to the saved answer when there is one.

## Rules

- Never present general knowledge as wiki knowledge.
- Never smooth over a contradiction between sources: show it.
- If the wiki cannot answer, the right next step is a source. Offer `wiki-ingest` (the owner has one) or `wiki-grow` (you look for one).
