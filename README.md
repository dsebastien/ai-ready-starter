# AI Ready Starter

Give your AI the rules of your Obsidian vault, so it guesses far less.

Point an AI at a folder of loose notes and it guesses. What kind of note is this? Which fields matter? Where does a new one go, and is that project finished or not? Sometimes it guesses right. Often it doesn't, and you clean up after it.

AI Ready Starter writes the answers down. Your AI interviews you about what you want your vault to help you with, designs your kinds of notes with you, and writes the rules in one file, `VAULT.md`: the folder of each kind of note, the details it holds, the values those details allow, its statuses and when it counts as done. From then on, your AI reads that file before it writes anything.

Then it goes one step further: an AI-driven second brain, out of the box. Your notes, with written rules, on one side. On the other, LLM wikis: knowledge bases that your AI writes and maintains from the sources you choose. When a wiki article is solid and you've read it, your AI helps you turn the best of it into your own notes.

Free and open source (MIT). It works on a new vault or on the one you already have.

New here? Read the [user guide](USER-GUIDE.md).

## What you get

- **`SETUP.md`**: the guide your AI follows. A short interview (goal first), a design of your note types with you, a plan you approve, and only then the build.
- **`VAULT.md`, your vault contract**: the rules of your vault, in plain Markdown, in a shape both you and your AI can read. Plus an `AGENTS.md` that tells every agent to read it first, and a `CLAUDE.md` and a `GEMINI.md` that point Claude Code and Gemini CLI to it.
- **The structure, built for you**: one folder, one template and one Bases view per note type, and a `Home` note that links them. Plus a `Start here` note for your first week, which you can delete when you're done with it.
- **The vault skills**, for your own notes:
  - `vault-interview`: five minutes a day, one topic. Your AI asks a few questions and fills your vault with what you tell it. When you keep mentioning something your vault can't hold, it proposes a new note type.
  - `vault-new-note`: creates a note by the rules. Right folder, right name, allowed values only.
  - `vault-check`: finds the notes that break the rules and offers fixes in numbered batches. Nothing changes without your yes.
  - `vault-evolve`: changes the rules with you, then brings your notes in line.
- **The wiki skills**, for the knowledge your AI writes from your sources:
  - `wiki-create`: starts a wiki on one topic, and adds the wiki rules to `VAULT.md` the first time. It also works in a vault without the setup.
  - `wiki-ingest`: reads a source (a link, a file, a note), keeps a copy, summarizes it and updates every article it touches.
  - `wiki-ask`: answers your questions from the wiki, with links to the articles it used, and says what the wiki doesn't know.
  - `wiki-grow`: finds the gaps and fills them, from your sources, your notes, and the web when your tool can browse and you agree.
  - `wiki-check`: finds broken links, contradictions, claims without a source and articles waiting for your review.
  - `wiki-graduate`: turns a reviewed article into a few notes of your own, in your words. Nothing is created without your yes.
- **[The user guide](USER-GUIDE.md)**: how to use all of it, with sentences you can copy.
- **Example contracts** in `examples/`: a one-person design studio, a teacher, a researcher, a student, a writer, a consultant and a small club.

No community plugin. Only features that ship with Obsidian: Properties, Templates and Bases. As many note types as you need.

## Quick start

The short way: open your AI tool in your vault folder (or in an empty folder, for a new vault) and paste this sentence. Your AI gets the kit itself.

```text
Download https://github.com/dsebastien/ai-ready-starter/releases/latest/download/ai-ready-starter.zip, unzip it in this folder, then read ai-ready-starter/SETUP.md and set up my AI-ready vault.
```

This needs an AI tool that can download files and run commands. If yours can't, the other way works with any tool:

1. **Download** [the latest release](https://github.com/dsebastien/ai-ready-starter/releases/latest/download/ai-ready-starter.zip) and unzip it into your vault folder (or into an empty folder, for a new vault).
2. **Open your AI tool in that folder**: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, or any AI tool that can read and write files there.
3. **Say**: `Read ai-ready-starter/SETUP.md and set up my AI-ready vault.`

Either way, answer its questions. It shows you the full plan and builds nothing before you say yes.

After that, talk to your AI in plain words:

- For your notes: "Interview me", "New client: Acme" (or any of your types), "Check my vault", "I also want to track X".
- For your wikis: "Create a wiki on X", "Ingest this: <link>", "Ask the wiki: ...", "Grow the wiki", "Check the wiki", "Graduate this article".

## LLM wikis

An LLM wiki is a knowledge base on one topic that your AI writes and maintains. You choose the sources and ask the questions. Your AI reads the sources, writes linked articles, keeps an index and a log, and updates everything when a new source arrives. The pattern was described by Andrej Karpathy.

Each wiki is a folder in `Wikis/`: the articles, a summary of each source, the index, the log, a Bases file with three tables (Articles, To review, Sources), and `raw/` for the sources themselves. No plugin, no Dataview. The index of each wiki shows its tables, so you see what waits for your review.

Every article shows how far to trust it: a confidence level (high, medium, low, uncertain), a maturity computed from its content (stub, draft, substantial, mature), and `reviewed`, which only you can set. Text with no source says so. When two sources disagree, the article shows both claims and says which one the evidence supports.

The details, with a worked example from the first source to your own notes, are in the [user guide](USER-GUIDE.md#llm-wikis).

## What's next

This starter writes the rules in a Markdown file, and your AI follows them because it reads them. For many vaults, that's enough.

The wiki skills are a light version of the LLM wiki skills that are part of the [Obsidian Starter Kit](https://store.dsebastien.net/product/obsidian-starter-kit), and it has much more: my own Obsidian vault, ready to use. A knowledge system for your whole life, with a full AI assistant system.

If you want the rules held and enforced by a plugin, [AI Kit for Obsidian](https://store.dsebastien.net/product/ai-kit-for-obsidian) is the full version of the same idea: the Obsidian Starter Kit plugin stores your note types as structured data, your AI asks it through a command line tool and an MCP server, automations do the bookkeeping, hooks guard your files while the AI works, and a builder designs and extends your system with you.

For tips on Obsidian, knowledge management and AI, join [my newsletter](https://www.dsebastien.net/newsletter/).

## What is in the repository

| Path | What it is |
| --- | --- |
| `USER-GUIDE.md` | The user guide. For you. |
| `SETUP.md` | The setup guide. Your AI follows it. |
| `templates/VAULT.md` | The vault contract template. |
| `templates/AGENTS.md` | Instructions that tell every agent to read `VAULT.md` first. |
| `templates/Start here.md` | The note for your first week, copied to the root of your vault. |
| `skills/vault-interview/` | The daily interview. |
| `skills/vault-new-note/` | Creates notes by the rules. |
| `skills/vault-check/` | Finds notes that break the rules. |
| `skills/vault-evolve/` | Changes the rules. Its `references/design-rules.md` holds the design rules for types, templates and views. |
| `skills/wiki-create/` | Starts a wiki. Its `references/wiki-rules.md` holds the wiki rules it adds to `VAULT.md`. |
| `skills/wiki-ingest/` | Adds a source to a wiki. |
| `skills/wiki-ask/` | Answers questions from a wiki. |
| `skills/wiki-grow/` | Fills the gaps of a wiki. |
| `skills/wiki-check/` | Health check of a wiki. |
| `skills/wiki-graduate/` | Turns a reviewed article into your own notes. |
| `examples/` | Example contracts. |

## Requirements

- Obsidian 1.9 or later (for Bases).
- An AI tool that can read and write files in your vault folder.

## Contributing

Issues and pull requests are welcome. New example contracts in `examples/` are especially useful: one folder per profession or use case, with its `VAULT.md`.

## License

MIT. See [LICENSE](LICENSE).

Made by [Sébastien Dubois](https://www.dsebastien.net).
