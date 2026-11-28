# AI Ready Starter

Give your AI the rules of your Obsidian vault, so it guesses far less.

Point an AI at a folder of loose notes and it guesses. What kind of note is this? Which fields matter? Where does a new one go, and is that project finished or not? Sometimes it guesses right. Often it doesn't, and you clean up after it.

AI Ready Starter writes the answers down. Your AI interviews you about what you want your vault to help you with, designs your kinds of notes with you, and writes the rules in one file, `VAULT.md`: the folder of each kind of note, the details it holds, the values those details allow, its statuses and when it counts as done. From then on, your AI reads that file before it writes anything.

Free and open source (MIT). It works on a new vault or on the one you already have.

## What you get

- **`SETUP.md`**: the guide your AI follows. A short interview (goal first), a design of your note types with you, a plan you approve, and only then the build.
- **`VAULT.md`, your vault contract**: the rules of your vault, in plain Markdown, in a shape both you and your AI can read. Plus an `AGENTS.md` (and a `CLAUDE.md` for Claude Code) that tells every agent to read it first.
- **The structure, built for you**: one folder, one template and one Bases view per note type, and a `Home` note that links them.
- **Four skills**:
  - `vault-interview`: five minutes a day, one topic. Your AI asks a few questions and fills your vault with what you tell it. When you keep mentioning something your vault can't hold, it proposes a new note type.
  - `vault-new-note`: creates a note by the rules. Right folder, right name, allowed values only.
  - `vault-check`: finds the notes that break the rules and offers fixes in numbered batches. Nothing changes without your yes.
  - `vault-evolve`: changes the rules with you, then brings your notes in line.
- **Example contracts** in `examples/`: a one-person design studio, a teacher, a researcher, a student, a writer, a consultant and a small club.

No community plugin. Only features that ship with Obsidian: Properties, Templates and Bases. As many note types as you need.

## Quick start

1. **Download** [the latest release](https://github.com/dsebastien/ai-ready-starter/releases/latest/download/ai-ready-starter.zip) and unzip it into your vault folder (or into an empty folder, for a new vault).
2. **Open your AI tool in that folder**: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, or any AI tool that can read and write files there.
3. **Say**: `Read ai-ready-starter/SETUP.md and set up my AI-ready vault.` Then answer its questions. It shows you the full plan and builds nothing before you say yes.

After that, four sentences are enough: "Interview me", "New client: Acme" (or any of your types), "Check my vault", and "I also want to track X".

## What's next

This starter writes the rules in a Markdown file, and your AI follows them because it reads them. For many vaults, that's enough.

If you want the rules held and enforced by a plugin, [AI Kit for Obsidian](https://store.dsebastien.net/product/ai-kit-for-obsidian) is the full version of the same idea: the Obsidian Starter Kit plugin stores your note types as structured data, your AI asks it through a command line tool and an MCP server, automations do the bookkeeping, hooks guard your files while the AI works, and a builder designs and extends your system with you.

For tips on Obsidian, knowledge management and AI, join [my newsletter](https://www.dsebastien.net/newsletter/).

## What is in the repository

| Path | What it is |
| --- | --- |
| `SETUP.md` | The setup guide. Your AI follows it. |
| `templates/VAULT.md` | The vault contract template. |
| `templates/AGENTS.md` | Instructions that tell every agent to read `VAULT.md` first. |
| `skills/vault-interview/` | The daily interview. |
| `skills/vault-new-note/` | Creates notes by the rules. |
| `skills/vault-check/` | Finds notes that break the rules. |
| `skills/vault-evolve/` | Changes the rules. Its `references/design-rules.md` holds the design rules for types, templates and views. |
| `examples/` | Example contracts. |

## Requirements

- Obsidian 1.9 or later (for Bases).
- An AI tool that can read and write files in your vault folder.

## Contributing

Issues and pull requests are welcome. New example contracts in `examples/` are especially useful: one folder per profession or use case, with its `VAULT.md`.

## License

MIT. See [LICENSE](LICENSE).

Made by [Sébastien Dubois](https://www.dsebastien.net).
