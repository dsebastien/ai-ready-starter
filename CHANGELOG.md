# Changelog

## 1.0.1

- README and user guide: `wiki-ingest` keeps a copy of a link or a file in `raw/`, and reads a note of the vault in place without changing it.
- User guide, "How to undo": `Start here.md` is on the list of added files only when the setup created it.
- `VAULT.md` template and example contracts: the inbox rule says that the notes that belong at the root stay there, so an agent that reads only the contract leaves them alone.
- `vault-interview` skips the kit folder when it counts and reads the notes, like `vault-check`.
- Setup guide (`SETUP.md`): the setup runs its first skill even when the AI tool loads new skills only after a restart; exact unzip commands for Windows; a new `Home.md` starts with a title; the question about deleting the kit folder now comes last, after the closing words and the offer of a first wiki.

## 1.0.0

- Setup guide (`SETUP.md`): goal-first interview, note type design, plan approval, `VAULT.md` contract, folders, templates, one Bases view per type, `Home.md`.
- Templates: `VAULT.md` (the vault contract) and `AGENTS.md`.
- Skills: `vault-interview`, `vault-new-note`, `vault-check`, `vault-evolve`.
- Example contract: `examples/freelancer/VAULT.md`.
- Example contracts: `examples/teacher`, `examples/researcher`, `examples/student`, `examples/writer`, `examples/consultant` and `examples/small-club`, with an `examples/README.md`.
- LLM wiki skills: `wiki-create`, `wiki-ingest`, `wiki-ask`, `wiki-grow`, `wiki-check` and `wiki-graduate`. The wiki rules live in a `## Wikis` section of `VAULT.md`, added with the first wiki.
- User guide: `USER-GUIDE.md`.
- The setup offers a first wiki, `AGENTS.md` maps the wiki requests to their skills, and `vault-check` leaves `Wikis/` alone.
- `Start here.md`: the setup copies it to the root of the vault and links it from `Home.md`. One screen with a first week of requests, where to learn knowledge management, and where the kit comes from. `vault-check` leaves it alone.
- A start with no download: one sentence pasted into an AI tool that can download files and run commands gets the kit and starts the setup. The download steps stay for the other tools.
