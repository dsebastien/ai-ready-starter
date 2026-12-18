# AI Ready Starter: user guide

This guide is for you, the person who owns the vault. `SETUP.md` is for your AI. You don't need to read that one.

If you deleted the kit folder after the setup, this guide is also online: https://github.com/dsebastien/ai-ready-starter/blob/main/USER-GUIDE.md

## Contents

- [What AI Ready Starter is](#what-ai-ready-starter-is)
- [What you need](#what-you-need)
- [Install and first run](#install-and-first-run)
- [Your vault after the setup](#your-vault-after-the-setup)
- [Everyday use of your vault](#everyday-use-of-your-vault)
- [LLM wikis](#llm-wikis)
- [Habits that make it work](#habits-that-make-it-work)
- [Existing vaults, several AI tools, and privacy](#existing-vaults-several-ai-tools-and-privacy)
- [Troubleshooting](#troubleshooting)
- [Going further](#going-further)

## What AI Ready Starter is

Point an AI at a folder of loose notes and it guesses. What kind of note is this? Where does a new one go? Is that project finished? Sometimes it guesses right. Often it doesn't, and you clean up after it.

AI Ready Starter writes the answers down. Your AI interviews you, designs your kinds of notes with you, and writes the rules of your vault in one file: `VAULT.md`. From then on, your AI reads that file before it writes anything. It's free and open source, and it works on a new vault or on the one you already have.

The goal is an **AI-driven second brain** that works out of the box. Here, that means two sides:

- **The vault side: your notes, with written rules.** Your clients, projects, lessons, books; whatever you deal with again and again. You own these notes. They hold what YOU think. The vault skills help your AI fill them, create them and keep them clean, by the rules.
- **The wiki side: knowledge your AI writes from your sources.** You pick a topic and give sources (links, files, notes). Your AI reads them, writes linked articles, records where every claim comes from, and keeps the whole thing up to date. That's an LLM wiki.
- **Graduation: the bridge between the two.** When a wiki article is solid and you've read it, your AI helps you turn the few ideas worth keeping into your own notes, in your own words.

The two sides stay apart on purpose. Research written by an AI should never pass for your own thinking. Graduation is the only way across, and it always goes through you.

## What you need

- **Obsidian 1.9 or later.** The kit uses Bases (tables over your notes), which arrived in 1.9. You can see your version in Settings > General.
- **An AI tool that can read and write files in your vault folder.** For example Claude Code, Codex, OpenCode or Cursor. A chat in a browser tab can't do this: the AI must work on the files themselves.
- **A backup, if you start from an existing vault.** The setup never deletes, moves or renames your notes; it only adds. Still, make a copy of the vault folder (or check that your sync tool keeps file history) before the first run.

No community plugin. The kit only uses features that ship with Obsidian: Properties, Templates and Bases.

## Install and first run

### The short way: paste one sentence

Open your AI tool in your vault folder (for a new vault, in an empty folder) and paste this:

```text
Download https://github.com/dsebastien/ai-ready-starter/releases/latest/download/ai-ready-starter.zip, unzip it in this folder, then read ai-ready-starter/SETUP.md and set up my AI-ready vault.
```

Your AI downloads the kit, unzips it into an `ai-ready-starter` folder and starts the setup. This needs an AI tool that can download files and run commands. If yours can't, follow the three steps below: they work with any tool.

### 1. Unzip the kit

Download [the latest release](https://github.com/dsebastien/ai-ready-starter/releases/latest/download/ai-ready-starter.zip) and unzip it into your vault folder. For a new vault, unzip it into an empty folder. You get an `ai-ready-starter` folder.

### 2. Open your AI tool in the vault folder

Start your AI tool in the vault folder itself (the one that holds `ai-ready-starter`), so it can read and write the files there.

### 3. Say this

```text
Read ai-ready-starter/SETUP.md and set up my AI-ready vault.
```

### What the setup asks

Your AI asks one question at a time. It starts from your goal, not from folders:

- Do you already have a vault, or do we start a fresh one?
- What do you want this vault to help you with?
- What does a normal week look like? Where does information come from?
- What do you lose track of today?
- Do you keep anything in a list, a spreadsheet or another app that should live here?

About six questions, then it stops and fills in the rest itself. On an existing vault, it also reads your folders, a sample of your notes and your existing AI rules (`AGENTS.md`, `CLAUDE.md`), so it builds on what you have.

### The plan you approve

Next, your AI shows you the whole design in one message: your kinds of notes, their folders, the details each one holds, their statuses, and when a note counts as done. Every assumption is marked "(my guess)".

Nothing gets built before you say yes. Want another name, another folder, one more status? Say so. It updates the plan and shows it again.

After your yes, it writes `VAULT.md`, creates the folders, templates and tables, installs the skills, and runs one skill once: a check on an existing vault, or a first interview on a new one. At the end, it offers to start a first wiki. Say no if you're not ready; you can start one any time.

### The three things you do in Obsidian yourself

Your AI can't click in Obsidian for you, so this part is yours:

1. Open Settings (the gear icon, bottom left).
2. Open "Core plugins" and turn on **Templates** and **Bases**.
3. Back in your vault, open `Start here.md` first: one request a day for your first week. Then open `Home.md`. It lists every kind of note with its table.

To create a note from a template later, open the command palette (Ctrl+P, or Cmd+P on a Mac), type "Insert template" and pick the kind of note. Or simply ask your AI.

Once the setup is done, your AI asks whether to delete the `ai-ready-starter` folder (and the zip file, when it downloaded the kit itself). Your vault no longer needs it: the skills carry everything they use, and this guide is online.

## Your vault after the setup

| What | What it is |
| --- | --- |
| `VAULT.md` | The rule book of your vault: your kinds of notes, their folders, their details and allowed values, their statuses, when they count as done, and the rules for the whole vault. Your AI reads it before it writes anything. You can read it and change it too. |
| `AGENTS.md` | A short note for AI tools: "read `VAULT.md` first", plus which skill to use for which request. If you had one already, the kit added to it. |
| `CLAUDE.md` and `GEMINI.md` | One line each, `@AGENTS.md`, so that Claude Code and Gemini CLI read `AGENTS.md` too. |
| `Templates/` | One template per kind of note, for the Templates core plugin. On an existing vault, your own templates folder is used instead. |
| `Views/` | One Bases file per kind of note: a table of all those notes, with an "Open" table for kinds that have a status. |
| `Home.md` | Your start page: a link to `VAULT.md` and every table, one heading per kind of note. Wikis appear here too. |
| `Start here.md` | One screen for your first week: what you have now, one request a day to try, and where to learn more about knowledge management. It's yours: change it or delete it. |
| `Inbox/` | Where notes without a kind go. |
| One folder per kind of note | `Clients/`, `Lessons/`, `Books/`... named in your words. Plus `Archive/<Folder>/` for kinds whose done notes move away. |
| `About me.md` | What the interview learned about you and what this vault is for. Your AI reads it at every interview. |
| `Interview log.md` | One line per interview: the topic, the notes created and updated, what comes next. That's how your AI never asks the same thing twice. |
| `.claude/skills/` or `.agents/skills/` | The skills, one folder each. This folder is hidden: Obsidian doesn't show it, and that's normal. |
| `Wikis/` | Your LLM wikis, once you create the first one. |

## Everyday use of your vault

You don't need to remember any skill name. Say what you want in plain words, and your AI picks the right skill from `AGENTS.md`.

### Interview me

```text
Interview me.
```

Five minutes, one topic. Your AI reads your vault, picks the most useful gap (the foundations first, then empty kinds of notes, missing details, notes that haven't moved for weeks), asks three to six questions one at a time, and writes your answers into the right notes.

Example: "Today: your active projects. Three of them have no next step." After a few questions, those three projects have a next step, a status, and a link to their client.

When you keep mentioning something your vault can't hold (three times or more), it asks whether you want a new kind of note for it.

### Create a note

```text
New client: Acme.
```

Use your own kinds of notes: "New lesson: fractions, for my 10th grade class next Tuesday", "Save this book: ...", "Log this meeting: ...". Your AI creates the note in the right folder, with the right file name, the required details filled and only allowed values. A required detail is missing? It asks. Not sure which day "next Tuesday" is? It asks too, with both dates as choices. And if the client named in a project doesn't exist yet, it offers to create it.

### Check your vault

```text
Check my vault.
```

Your AI compares your notes with `VAULT.md` and reports what breaks the rules: a missing status, a value that isn't allowed, a note in the wrong folder, a link to a note that doesn't exist. It starts with the one fix that clears the most problems, then numbers every problem, so you can answer "fix 1 and 3".

Nothing changes without your yes. It never deletes a note and never touches the text of your notes, only their details, tags and place. It leaves your wikis, your templates and views, and the notes that belong at the root (`VAULT.md`, `AGENTS.md`, `Home.md`, `Start here.md`, `About me.md` and the like) alone. Run it after a big import, or once a week.

### Change the structure

```text
I also want to track my suppliers.
```

Or "add a priority to my projects", "rename the status 'waiting' to 'on hold'". Your AI asks a few questions, shows you the change as a before and after with its impact (which files, how many notes), and waits for your yes. Then it updates `VAULT.md` first, then the folders, templates, tables and existing notes, so the rules and the notes never drift apart.

### Read and change VAULT.md yourself

`VAULT.md` is plain Markdown. Open it in Obsidian like any note. Each kind of note has a short description, then a block of details in a fixed shape (YAML, the same format as the details at the top of a note). Keep that shape: the skills read it.

- **Small edits are fine.** Add a rule under "Vault-wide rules" in your own words ("Never write a student's name in this vault"). Fix a typo in a description. Add a line to the change log at the bottom.
- **Structural changes go through your AI.** When you rename a status or a folder by hand, your notes, templates and tables still use the old name. Ask for the change instead ("rename the status 'waiting' to 'on hold'"), and your AI updates everything at once.
- **Edited it by hand anyway?** Say "Check my vault" right after. It shows what no longer matches.

## LLM wikis

### What a wiki is, and why

An LLM wiki is a knowledge base on one topic that your AI writes and maintains. You choose the sources and ask the questions. Your AI reads the sources, writes the articles, links them to each other, keeps an index and a log, and updates everything when a new source arrives.

Why bother? Because the boring part of a knowledge base is the upkeep: summaries, links between articles, an index that stays current, noticing when two sources disagree. That's the part a busy person skips. An AI does it every time, without getting bored.

And every answer stays traceable. Your AI answers from the sources YOU picked, with links you can check, instead of from whatever it remembers.

The pattern (raw sources, a wiki the AI writes and maintains, an index and a log) was described by Andrej Karpathy. These skills follow it.

### The loop

Create comes first. After that, use the other moves in any order, as often as you like. The first wiki adds a `## Wikis` section to `VAULT.md`: the rules every wiki follows. Like the rest of `VAULT.md`, you can read them and change them. It also adds the wiki requests to `AGENTS.md` when they're missing, so every AI tool finds the wiki skills.

| You say | What happens |
| --- | --- |
| `Create a wiki on composting.` | Your AI asks what the wiki is about, what you want from it, what to leave out, and whether you have sources. Then it creates the folder, the index, the log and the tables, and can write the first articles. |
| `Ingest this: <a link, a file, or "my note X">` | Your AI keeps a copy of a link or a file in `raw/` (your note stays where it is, unchanged), writes a summary of the source, updates every article it touches, creates articles for important new topics, and flags any contradiction. |
| `Ask the wiki: what can't I put in a cold compost bin?` | An answer from the wiki only, with links to the articles it used, what the wiki is unsure about, and what it doesn't cover. A good answer can be saved as a new article. |
| `Grow the wiki.` | Your AI ranks the gaps (topics many articles link to, thin articles, open questions, articles with one source), proposes a few, and works on the ones you pick. It can search the web only if your tool can browse and you agree; every page it uses is kept as a source. |
| `Check the wiki.` | A health check: broken links, articles nothing links to, contradictions, claims without a source, an index that no longer matches, sources never ingested, articles waiting for your review, and the setup of the wiki (its line in `VAULT.md`, its tables, the link from `Home.md`). Mechanical fixes after your yes. |
| `Graduate this article.` | Your AI proposes a few ideas from a reviewed article as your own notes. You say yes, change or skip for each one. More on this below. |

Other ways to say it work too: "start a wiki on X", "add this source", "what does my wiki say about X", "deepen this article", "wiki health", "extract my takeaways".

### What is in a wiki folder

Each wiki gets its own folder in `Wikis/`:

| File | What it is |
| --- | --- |
| `Composting Wiki - Index.md` | The catalog: the scope, the tables of the wiki, every article with its maturity and confidence, the sources, the "Wanted" topics (linked but not written yet) and the questions to explore. Start here. |
| `Composting Wiki - Log.md` | What happened and when: every create, ingest, ask, grow, check and graduate. |
| `Composting Wiki - <Topic>.md` | An article: one concept, tool, person or question. |
| `Composting Wiki - Source - <Title>.md` | The summary of one source: who wrote it, when, the key claims, and how far to trust it. |
| `Composting Wiki.base` | Three tables: Articles, To review, Sources. The index shows them, so you see what waits for your review as soon as you open it. |
| `raw/` | The sources themselves: files you drop in, and web pages saved as text. Your AI reads them and adds to them. It never edits or deletes them. |

The long file names keep wiki articles apart from your own notes on the same topic. No plugin, no Dataview: just notes and a Bases file.

### Confidence, maturity and "reviewed"

Every article carries three markers. They tell you how much to trust it and how much work it still needs.

**Confidence** says how well the sources back the article:

- `high`: two or more good sources that don't copy each other agree, or it comes straight from a primary source.
- `medium`: one reliable source, or several that weren't cross-checked.
- `low`: one weak source, or little material.
- `uncertain`: a guess, or sources that disagree when the evidence doesn't favour either side.

Text your AI wrote from its general knowledge, with no source in the wiki, ends with "(no source)" and is never above `low`. When two sources disagree, the article keeps both claims and says who says what. Then it says which claim the evidence supports and why, and sets the confidence from that claim. Only when the evidence doesn't favour a side does the point go under "Open questions", as `uncertain`. Nothing gets smoothed over.

**Maturity** says how developed the article is. Your AI computes it from the article itself every time it changes; nobody picks it. Words count the prose only (not the properties, the link text, or the Sources and Related sections), and links count only links to other articles, not to source summaries:

| Level | The article has |
| --- | --- |
| `stub` | Fewer than 150 words |
| `draft` | 150 words or more |
| `substantial` | 400 words or more, 2 sources or more, 3 links to other articles or more, medium or high confidence |
| `mature` | 600 words or more, 3 sources or more, 5 links to other articles or more, high confidence, and no "(no source)" text |

**Reviewed** says that YOU read the article and are fine with it. A new article starts at `false`, and only you set it to `true`: your AI does it only on your word. When the AI changes what the article claims, it goes back to `false`. New links, properties, or changes to the Related and "In my notes" sections keep your review, and so does graduation. That's the point. An AI can write a convincing article that is wrong. The "To review" table lists what waits for you, and graduation needs a reviewed article.

To mark an article as reviewed, open it in Obsidian and tick `reviewed` in its properties. Or tell your AI "I read the article on hot composting, mark it reviewed".

### Graduation

The wiki is reference material your AI wrote. Your notes are what you think. Graduation moves a few ideas across, and turns them into yours.

```text
Graduate the article on hot composting.
```

Your AI checks that the article is at least `substantial` and reviewed. If you have not ticked `reviewed` yet, it asks you to read the article first, or to confirm that you did. Then it looks for ideas worth owning (a definition you'll reuse, a method, a claim that surprised you, with its evidence, a decision it makes possible), and checks whether one of your notes already holds them. It proposes a numbered list: title, kind of note, two lines of content, where it goes. You answer each one: yes, change, or skip.

The approved notes are written in the first person, in your words and your language, one idea each, 100 to 300 words. A thing that fits one of your kinds of notes (a book, a tool, a project) becomes a note of that kind, by the rules of `VAULT.md`. Everything else becomes a plain note. Each one links back to the article and the original sources: a plain note ends with a "Sources" section, and a typed note keeps the sections of its kind and puts the links in the one that fits.

Keep it small: one idea per note, and only the ideas you'll really use. The article stays in the wiki as the reference.

### A worked example, from start to graduation

Say you want to start composting at home and have no idea where to begin.

1. **Create.** `Create a wiki on composting.` Your AI asks what you want from it ("set up a compost bin in a small garden and keep it working"), what to leave out ("industrial composting"), and whether you have sources. It creates `Wikis/Composting/` and proposes starting articles: Cold composting, Hot composting, Greens and browns, Worm composting, Common problems. You say yes. They start as stubs or short drafts, marked "(no source)", at low confidence.
2. **Ingest.** You drop your city's composting guide (a PDF) into `Wikis/Composting/raw/` and say `Ingest the new file in the composting wiki.` Then you add a link to a gardening article: `Ingest this: <link>`. Your AI writes a summary of each, updates the articles they touch, and tells you that the two sources disagree on whether to add citrus peels. Both claims stay in the article, with who says what. Neither source gives evidence for its view, so the point lands under "Open questions", as `uncertain`.
3. **Ask.** `Ask the wiki: how often should I turn a cold compost heap?` The answer comes with links to the articles it used and says what the wiki doesn't know yet. You save it as a new article.
4. **Grow.** `Grow the wiki.` Your AI proposes three gaps; "Greens and browns" is linked from four articles but still a stub. You pick it. Your tool can browse, so you let it search the web. It saves two pages as sources and deepens the article from `stub` to `substantial`.
5. **Check.** `Check the wiki.` It finds one article nothing links to, a stale line in the index, and three articles waiting for your review (the "To review" table in the index shows them too). You say "fix the mechanical ones".
6. **Review.** You read "Hot composting" in Obsidian. It matches what you understood from the sources, so you tick `reviewed`.
7. **Graduate.** `Graduate the article on hot composting.` Your AI proposes two notes: "My compost routine" and "Why my heap needs more browns". You say yes to the first, change the title of the second, and get two short notes in your own words, each linking back to the wiki.

## Habits that make it work

- **Sources first.** A wiki built from the AI's general knowledge stays at low confidence. A couple of good sources do more than ten "grow" runs.
- **Review before you graduate.** The "To review" table is your reading list. Read the article, then tick `reviewed`. Never graduate something you haven't read.
- **Small daily interviews.** Five minutes a day fills your vault faster than one long session a month. The interview picks the topic; you just answer.
- **One wiki per topic.** "Composting" works. "Everything I'm curious about" stays shallow forever. Start narrow; you can create another wiki later.
- **Check now and then.** "Check my vault" and "Check the wiki" once a week catch small slips before they pile up.
- **Ask for changes, don't patch by hand.** When your needs change, say "I also want to track X". The rules and the notes then move together.

## Existing vaults, several AI tools, and privacy

**Existing vaults.** The setup fits what's there. It keeps your folder names, your templates folder, your tags and your property names (when you already have `state` instead of `status`, you pick one name together). It adds to your `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` and `Home.md` instead of replacing them, and copies your own AI rules into `VAULT.md`, in your words. When a rule of yours and a rule of the kit disagree, yours wins. It never deletes, moves or renames a note during the setup. The first check afterwards shows where your notes and the new rules differ; you fix them in batches, at your pace.

**Only the wikis.** You can use the wiki skills without the setup. Copy the `wiki-*` skill folders where your tool looks for skills and say `Create a wiki on X`. Your AI then offers the full setup, or a small `VAULT.md` that holds only the wiki rules, plus an `AGENTS.md` that lists the wiki requests.

**Several AI tools on one vault.** The rules live in plain files, so every tool reads the same ones: `VAULT.md` for the rules and `AGENTS.md` for the instructions, with `CLAUDE.md` and `GEMINI.md` pointing Claude Code and Gemini CLI to `AGENTS.md`. The skills sit in `.claude/skills/` for Claude Code and in `.agents/skills/` for Codex and most other tools. Tell the setup which tools you use, and it installs the skills in the folder of each one. Added a tool later? Ask it: `Copy the skills from .claude/skills to .agents/skills.`

**Privacy.** The kit itself is a set of text files: it sends nothing anywhere, collects nothing and needs no account. Your AI tool is another story. Whatever it reads (your notes, `VAULT.md`, the sources you ingest) goes to the provider of the AI model it uses, unless that model runs on your own computer. So check what your provider does with your data before you open a vault full of private notes. Keep notes your AI must never see in another vault. And when `wiki-grow` searches the web, it only does so with your yes.

## Troubleshooting

**The AI doesn't follow the rules.** Make sure you opened your AI tool in the vault folder, where `AGENTS.md` sits. Claude Code reads `CLAUDE.md` and Gemini CLI reads `GEMINI.md`: check that the file exists and holds the line `@AGENTS.md`. Another tool may read a rules file with another name: check its documentation, or start your session with `Read AGENTS.md and VAULT.md first.` In a long session, the AI can lose track; start a new one. When it keeps getting one thing wrong, the rule may be unclear: ask `Make this rule clearer in VAULT.md: ...`.

**The skills are not found.** They live in a hidden folder, so you won't see them in Obsidian. Ask your AI `Which skills do you see in this vault?`. Claude Code reads `.claude/skills/`; Codex and most other tools read `.agents/skills/`. Start a new session after you install or move skills. If your tool still doesn't pick them up, name the file: `Read .agents/skills/vault-interview/SKILL.md and follow it.`

**A table is empty.** Check that Bases is on (Settings > Core plugins), and that your Obsidian is 1.9 or later. A table lists notes by their tag (`type/client`, or `wiki/composting` for a wiki), so notes without the tag don't show up. Say `Check my vault` (or `Check the wiki`) and it lists the notes with a missing tag. A brand-new kind of note with no notes yet has an empty table, and that's normal.

**The "Insert template" command is missing.** Turn on Templates in Settings > Core plugins. If the list of templates is empty, open the Templates settings and set the template folder to `Templates` (or your own templates folder).

**How to undo.** The setup only adds files, so undoing it means removing what it added: `VAULT.md`, the `Templates/`, `Views/` and type folders it created, `Home.md` (when it created it), `Start here.md` (when it created it), `About me.md`, `Interview log.md`, the skills folder, and the lines it added at the end of your `AGENTS.md`, `CLAUDE.md` and `GEMINI.md`. Or restore your backup. For a single change, ask your AI: `Undo the last change you made` works best right after the change, in the same session. Every change to the rules also gets a dated line in the change log at the bottom of `VAULT.md`, so you can see what changed and when.

## Going further

**The Obsidian Starter Kit.** These wiki skills are a light version of the LLM wiki skills that are part of the [Obsidian Starter Kit](https://store.dsebastien.net/product/obsidian-starter-kit). There, the wikis go further: separate skills to explore a topic and to deepen one article, a two-way bridge that shows what your own notes say inside the wiki articles, activity reports, a list of all your wikis, a canvas map, an interactive graph, a static website you can publish, a Wiki Curator agent, and review panels that look at an article from several angles before it becomes your notes. And that's just the tip of the iceberg: the Obsidian Starter Kit is my own Obsidian vault, ready to use. A knowledge system for your whole life, with journaling, goals, projects and tasks, learning, people, health, media, content creation and a full AI assistant system.

**AI Kit for Obsidian.** This starter writes the rules in a Markdown file, and your AI follows them because it reads them. For many vaults, that's enough. AI Kit for Obsidian will add a plugin that holds the rules and enforces them. It's coming, and my newsletter subscribers hear about it first.

**My newsletter.** Tips on Obsidian, knowledge management and AI: [subscribe here](https://www.dsebastien.net/newsletter/).

**Questions, bugs, ideas.** Open an issue on [GitHub](https://github.com/dsebastien/ai-ready-starter/issues). New example contracts for `examples/` are especially welcome.

**License.** MIT. Use it, change it, share it. See [LICENSE](LICENSE).
