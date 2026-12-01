## Wikis

An LLM wiki is a knowledge base on one topic. The owner chooses the sources and asks the questions. The AI reads the sources, writes the articles, links them, and keeps them up to date. Every wiki skill reads this section before it works.

### Layout

Wikis live in `Wikis/`. Each wiki has its own folder:

```
Wikis/
  <Wiki name>/
    <Wiki name> Wiki - Index.md              the catalog: read it first
    <Wiki name> Wiki - Log.md                what happened, newest at the bottom
    <Wiki name> Wiki - <Topic>.md            an article: one concept, person, tool or question
    <Wiki name> Wiki - Source - <Title>.md   the summary of one source
    <Wiki name> Wiki.base                    tables over the wiki (Obsidian Bases)
    raw/                                     the sources themselves
```

- The long file names keep wiki notes apart from the owner's notes with the same topic.
- File names never contain `\ / : * ? " < > | # ^ [ ]`. Replace them with a dash or drop them.
- `raw/` holds the sources: files the owner drops in, and the text of web pages saved as Markdown. The AI reads `raw/` and adds to it. It never edits or deletes a file there.
- The slug of a wiki is its name in lowercase, with dashes for spaces and no other signs: "Machine Learning" gives `machine-learning`.
- Wiki notes and the `.base` file of a wiki stay in `Wikis/`. The vault-wide rules for the inbox and for views, when this file has them, do not apply to them.

### Properties

Every article starts with these properties, in this order:

```yaml
---
wiki: <Wiki name>
wiki_role: article        # article, source, index or log
confidence: medium        # high, medium, low or uncertain
maturity: draft           # stub, draft, substantial or mature. Computed, never chosen
reviewed: false           # only the owner sets it to true
sources: []               # quoted links to source summaries: "[[<Wiki name> Wiki - Source - <Title>]]"
graduated: []             # quoted links to the vault notes made from this article
tags:
  - type/wiki
  - wiki/<slug>
---
```

- Source summaries keep `wiki`, `wiki_role`, `confidence`, `sources` and `tags`. Their `sources` holds where the source is: a quoted link to the file in `raw/` or to the vault note, or the URL.
- Index and log notes keep `wiki`, `wiki_role` and `tags`.

### Confidence

- `high`: two or more good sources that do not copy each other agree, or it comes straight from a primary source.
- `medium`: one reliable source, or a synthesis of several that was not cross-checked.
- `low`: one weak source, or little material.
- `uncertain`: a guess, an extrapolation, or a point where sources disagree and the evidence does not favour a side.

A source that contradicts itself counts for neither side. When the main claims of an article differ in confidence, the article takes the lowest of them, and the text says which points are better supported.

The confidence of an article describes its sourced content. Text that comes from the AI's general knowledge, with no source in the wiki, is never above `low` by itself, and its paragraph ends with "(no source)".

### Maturity

Compute it each time an article is written or changed. Check from the top and take the first level that fits:

| Level | The article has |
| --- | --- |
| `mature` | 600 words or more, 3 sources or more, 5 links to other articles or more, confidence `high`, and no "(no source)" text |
| `substantial` | 400 words or more, 2 sources or more, 3 links to other articles or more, confidence `medium` or `high` |
| `draft` | 150 words or more |
| `stub` | less than that |

Count the words of the prose only: leave out the properties, every wikilink, the headings, the tables, and the Sources and Related sections. The Key points count. Count the entries of `sources`. Count the other articles of the same wiki that the text links to: each article once, without the links of the Related section and without the links to source summaries.

### Articles

```markdown
# <Topic>

<One paragraph that says what this is and why it matters in this wiki.>

## <Sections that fit the topic>

## Key points
- <The takeaways, one line each>

## Open questions
- <What the sources do not answer yet>

## Sources
- [[<Wiki name> Wiki - Source - <Title>]]: <what this source contributed>

## Related
- [[<Wiki name> Wiki - <Other topic>]]
```

- One topic per article. When a section grows past about 400 words on its own subject, it becomes its own article.
- Leave out a section that has nothing in it. Do not write "None yet".
- Every claim that is not common knowledge names its source: a link to the source summary at the end of the sentence or paragraph.
- When two sources disagree, keep both claims and say who says what. Then say which claim the evidence supports and why, and set the confidence from the supported claim. Only when the evidence does not favour a side, add the point to Open questions and use `uncertain`. Never choose one in silence.
- Write in the language of the owner, in plain reference style.

### Source summaries

One note per source: what it is (author, date, link or file in `raw/`), a summary, the key claims, the concepts it covers as links to articles, and one line on how far to trust it and why.

- For a long source that is only partly on topic, say which parts you used.
- For a short note of the owner, three lines are enough.
- When your tool gave you a summary of a web page and not its text, say so at the top of the file in `raw/`, and do not quote from it.

### Links

- Use full wikilinks: `[[<Wiki name> Wiki - <Topic>]]`.
- A link to an article that does not exist yet is welcome: it marks a topic to write later. The index lists these under "Wanted".
- When article A links to B, add A to the Related section of B.
- Link to the owner's own notes only in a section named "In my notes", and only to notes that exist. Never change the owner's notes from a wiki skill, except through `wiki-graduate`.

### Index

The index is the entry point for people and for AI. The AI keeps it up to date after every change:

```markdown
# <Wiki name> Wiki

<What this wiki covers, what it leaves out, and what the owner wants from it.>

![[<Wiki name> Wiki.base]]

## Articles
- [[<Wiki name> Wiki - <Topic>]]: <one line> (<maturity>, <confidence>)

## Sources
- [[<Wiki name> Wiki - Source - <Title>]]: <one line>

## Wanted
- <Topic linked from articles but not written yet> (linked from <count> articles)

## Questions to explore
- <Open questions worth a source or a session, and topics someone asked about that no article links to yet>
```

Keep the four headings of the index, even when a list is still empty. Group the articles under sub-headings when there are more than about 30.

### Log

The log starts with the heading `# <Wiki name> Wiki - Log`. Then one entry per operation, at the end of the log:

```markdown
## YYYY-MM-DD HH:mm <operation>: <title>
<One or two lines: what happened.>
- Created: <links>
- Updated: <links>
```

Operations: `create`, `ingest`, `ask`, `grow`, `check`, `graduate`. Leave out the time when you do not know it.

### Rules

- Only the owner sets `reviewed: true`. A new article is `reviewed: false`. An article goes back to `reviewed: false` when its claims change. It keeps its value when only links, properties, or the Related and "In my notes" sections change.
- Never invent a source, a quote, a number or a link.
- Never delete a wiki note. Merge or rename one only after a yes.
- The vault skills (`vault-check`, `vault-new-note`), when the vault has them, leave `Wikis/` alone. `wiki-check` looks after it.

### Wikis in this vault

- <Wiki name>: <one line on its scope> (created YYYY-MM-DD)
