---
name: wiki-check
description: "Health check of an LLM wiki: properties and names against the wiki rules in VAULT.md, the index against the real files, orphan articles, links to missing articles, contradictions between articles, unsourced or weak claims, maturity values that no longer match, raw sources never ingested, and articles waiting for the owner's review. Fixes the mechanical problems after a yes. Use when the user says 'check the wiki', 'lint the wiki', 'wiki health', 'clean up the wiki', 'is my wiki consistent', or after a large ingest."
---

# wiki-check

A wiki that the AI writes needs a regular check, or small errors pile up. Report first. Fix only after a yes.

## Steps

1. Read the `## Wikis` section of `VAULT.md`. Find the wiki, or check every wiki in turn when the owner says "all".
2. List every note in the wiki folder and the files in `raw/`. Read the index and the log.
3. Run the checks:
   1. Properties: every note has the properties from the rules for its role, with allowed values, the right `wiki` name and both tags. The `sources` of an article holds source summaries only.
   2. Names: every note follows the file name rule. No two articles cover the same topic under different names.
   3. Index: every article and source summary is in the index, with its current maturity and confidence. No index line points to a missing note.
   4. Orphans and one-way links: articles that no other article links to (the fix is a link from the Related section of the nearest article), and articles that link to B while B's Related section does not name them.
   5. Wanted: links to articles that do not exist. Sort them into likely topics to write and likely typos.
   6. Missing links: an article names a topic that has its own article, without a link.
   7. Contradictions: two articles that say different things about the same point. Quote both.
   8. Sourcing: claims with no source, articles with "(no source)" text, articles that rest on one source, `confidence` above what the sources support.
   9. Maturity: compute it for each article and compare with the stored value.
   10. Raw sources: files in `raw/` with no source summary.
   11. Review: articles that are `substantial` or `mature` and still `reviewed: false`. Sort them by the number of other articles that link to them.
   12. Setup: the wiki is listed under "Wikis in this vault" in `VAULT.md`, its `.base` file exists and filters on the right tag, the index embeds it, `Home.md` links to the index when it exists, and `AGENTS.md` names the wiki skills (the lines of `wiki-create` step 1).
4. Report. Start with a count per check and the one problem to fix first: contradictions come before sourcing, sourcing before structure. Then number every finding, with at most ten notes per finding, and say the fix you would make.
5. After a yes, fix the mechanical ones: properties, the index, maturity values, missing links, orphans, the Related sections, the setup. A rename needs its own yes. For a contradiction between sources, apply the disagreement rule of the `## Wikis` section: write which side the evidence supports and why, or keep the point open when it favours no side. For two articles that contradict each other with no source to settle it, quote both and ask. Offer `wiki-ingest` for the raw files and `wiki-grow` for the weak articles.
6. Add a `check` entry to the log, with the counts and what you fixed.

## Rules

- Never delete a note. Propose a merge and wait for a yes.
- Never set `reviewed: true`. List the articles that wait for a review, with the most linked first, so that the owner can read them.
- Check only the wiki folders. The owner's other notes belong to `vault-check`.
