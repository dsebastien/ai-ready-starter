---
name: wiki-grow
description: "Grows an LLM wiki: picks the most valuable gaps (wanted articles, stubs, open questions, weak or single-source articles), researches them in the wiki's raw sources, the vault and the web when the tool can browse, then writes new articles and deepens existing ones up the maturity ladder. Use when the user says 'grow the wiki', 'explore X', 'deepen this article', 'research what is missing', 'go deeper on X', 'expand the wiki', or 'what should the wiki cover next'."
---

# wiki-grow

Make the wiki wider (new articles) or deeper (better articles). One run does a small, finished piece of work: a few articles done well.

## Steps

1. Read the `## Wikis` section of `VAULT.md`, then the wiki's index and the last entries of its log.
2. Choose the targets. With a topic or an article named in the request, that is the target. With none, rank the gaps and propose the top three to five:
   1. Wanted topics that many articles link to. With equal counts, the topic nearest to the scope in the index comes first.
   2. Articles that other articles depend on but that are still `stub` or `draft`.
   3. Questions under "Questions to explore" and under Open questions in the articles.
   4. Articles with one source, or with `confidence` `low` or `uncertain`.
   5. What the scope in the index promises and the wiki does not cover yet.
   Show the list with one line of reason each, and wait for the owner's choice.
3. Research each target, in this order:
   1. The wiki itself: source summaries and `raw/` files often hold more than the articles used.
   2. The owner's notes: search the vault for the topic. Read, never change.
   3. The web, if your tool can browse and the owner agrees: prefer primary sources, and two sources that do not copy each other. Every page you use becomes a source of the wiki through `wiki-ingest` (a copy in `raw/`, a source summary), so that nothing rests on a link alone.
   4. Your general knowledge, last: allowed for structure and context, marked "(no source)", never above `low` confidence.
4. Write:
   - A new article: the article shape from the rules, a real first paragraph, links to the articles it relates to.
   - A deeper article: add sections, examples, counter-arguments and limits. Replace "(no source)" text with sourced text. Answer Open questions and remove the answered ones. Split a section that grew into its own article.
   - "In my notes": when the owner's notes hold a view on the topic, add this section with links to those notes and one line on what each says.
5. Update what the change touches: links both ways, `sources`, `confidence`, `maturity` (computed), `reviewed: false` where claims changed, the index, and a `grow` entry in the log.
6. Report: what you wrote or deepened, each article's maturity before and after, what is still missing to reach the next level, and the next best target.

## Rules

- Depth before breadth: do not add a stub when a key article is still a draft.
- To reach `high` confidence, an article needs a primary source, or two good sources that do not copy each other. When a key article lacks one, say which kind of source would settle it, and ask the owner for it or look for it.
- A run that used the web says so, and lists the pages it kept as sources.
- Do not pad. Length that adds no fact, example or argument does not make an article mature.
- When you use helper agents, decide every article title first and give each helper the wiki rules, the exact file path and the list of titles. Update the index and the log yourself, once.
