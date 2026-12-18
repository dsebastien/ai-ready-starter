# AI Ready Starter: setup guide

Your AI is only as good as what it knows about your notes. Point it at a folder of loose notes and it guesses: what kind of note is this, which fields matter, where does a new one go, is that project finished or not? Sometimes it guesses right. Often it does not, and you clean up after it.

This kit removes the guessing. Your AI interviews you, then writes down the rules of your vault in one file, `VAULT.md`: the kinds of notes you keep, the details each one holds, the values those details allow, where each note goes and when it counts as done. From then on, your AI reads the rules before it writes anything. A set of small skills keeps it that way. A second set lets your AI build wikis for you: knowledge bases that it writes and maintains from the sources you choose.

How to use it:

1. Unzip the kit into the folder of your Obsidian vault, or into an empty folder for a new vault. You get an `ai-ready-starter` folder.
2. Open your AI tool (Claude Code, Codex, OpenCode, Cursor, or any AI tool that can read and write files) in the vault folder.
3. Say: "Read ai-ready-starter/SETUP.md and set up my AI-ready vault." Then answer its questions.

Or skip the download. Open your AI tool in the vault folder and paste this sentence. Your AI downloads the kit and unzips it into an `ai-ready-starter` folder itself:

```text
Download https://github.com/dsebastien/ai-ready-starter/releases/latest/download/ai-ready-starter.zip, unzip it in this folder, then read ai-ready-starter/SETUP.md and set up my AI-ready vault.
```

This needs an AI tool that can download files and run commands. The steps above work for the others.

---

## Instructions for the agent

Everything below is for you, the agent. You will set up an AI-ready Obsidian vault with your human: a vault whose rules are written down in `VAULT.md`, so that you (and any other agent) can work in it without guessing.

The kit folder is the folder that holds this file, usually `ai-ready-starter/` inside the vault. You copy files from it into the vault. Never treat the kit folder as part of the vault: do not read its files as notes and do not check them. If you cannot find `templates/` and `skills/` next to this file, ask your human where they unzipped the kit. The download link is https://github.com/dsebastien/ai-ready-starter/releases/latest/download/ai-ready-starter.zip.

When you download the kit yourself, save the file as `ai-ready-starter.zip` in the current folder and unzip it there. On Windows, when `unzip` is missing, use PowerShell's `Expand-Archive`, or run `tar -xf ai-ready-starter.zip` in PowerShell: the `tar` of Git Bash does not read zip files. If an `ai-ready-starter` folder already exists, ask your human before you replace it. If the download fails, tell your human to download the zip in a browser from the same link and to unzip it in this folder.

There are three parts:

1. Now: understand what the vault is for, design the note types with your human, write `VAULT.md`, and create the folders, templates and one view per type.
2. Now: install the skills of this kit and run one of them once.
3. Later: your human runs the skills. `vault-interview` fills the vault a little each day, `vault-new-note` creates notes by the rules, `vault-check` finds notes that break the rules, and `vault-evolve` changes the rules when needs change. The `wiki-*` skills build and maintain LLM wikis: knowledge bases on one topic, written by the AI from sources that your human chooses.

Ground rules for the whole setup:

- One question at a time. Offer choices when you can, always with an "other" option.
- Use your human's words for everything you create: type names, folder names, statuses.
- Say "kind of note" before you say "note type". Say "list" or "table" before you say "view". Say "details" before you say "properties". No jargon they did not use first.
- When you create something whose reason is not obvious, say why in one sentence. For example: "I make one note per class, so that each lesson can link to its class."
- Never delete, move or rename an existing note during setup. You only add.
- Show the full plan and wait for a clear yes before you create anything.

## Step 1: Find the vault

Ask:

> "Do you already have an Obsidian vault you want to use, or do we start a fresh one?"

- Existing vault: work in its folder. Read its top-level folders, a sample of notes (about 20, spread across folders), `.obsidian/templates.json`, and `AGENTS.md` or `CLAUDE.md` when they exist. Note the folders, tags and properties (the block of details at the top of a note) that appear often, and the owner's own rules. The "Existing vaults" section of the design rules says how to reuse them instead of inventing new ones.
- Fresh vault: work in the current folder, or ask for a path. Create a `.obsidian/` folder only if it does not exist. Obsidian fills it when the person opens the folder as a vault.

Make sure that you can read and write files there before you go on. If you cannot, stop and tell your human what access you need.

If the person does not have Obsidian yet, tell them to install it from https://obsidian.md, then to open this folder with "Open folder as vault". The kit uses only features that ship with Obsidian (Properties, Templates, Bases). No community plugin is needed. Bases needs Obsidian 1.9 or later: if the version is older (Settings > General), ask your human to update it.

## Step 2: Start from the goal, not from note types

Ask, one at a time, and adapt to the answers:

1. "What do you want this vault to help you with? What do you want to track, decide or produce?"
2. "Walk me through a normal week. Where does information come from, and what do you do with it?"
3. "What do you lose track of today, or have to look for too often?"
4. "Is there anything you already keep in a list, a spreadsheet or another app that should live here?"

Stop after about six questions. Infer the rest. Your plan carries your assumptions, clearly marked, for your human to correct.

## Step 3: Design the note types

Read `skills/vault-evolve/references/design-rules.md` in the kit folder. Follow it to turn the answers into note types: the kinds of things your human deals with again and again (clients, projects, meetings, books, lessons, sources). For each type, decide what the design rules list: name, slug, folder, tag, file name rule, properties, status, done rule, sections and links to other types. Then decide the vault-wide rules: the inbox folder, the date format, how notes link to each other, and any rule your human gave you.

## Step 4: Show the plan

Show the whole design in one message, in plain words, as a short list per type. Mark each assumption with "(my guess)". End with:

> "Should I build this? You can change anything first: names, folders, details, statuses."

Wait for a clear yes. A change request means: update the plan, show it again, wait again.

## Step 5: Write the rules

1. Copy `templates/VAULT.md` from the kit to the root of the vault. If a `VAULT.md` exists with only a `## Wikis` section (made by `wiki-create`), keep that section: put it in the new file, before the change log. Fill it in with the approved design: one type block per type, the vault-wide rules, the owner, the purpose and the date. Delete the comment line and every line that still holds a `<placeholder>`. Keep the YAML block under each type exactly in the shape of the template: the skills read it. `examples/freelancer/VAULT.md` in the kit shows a filled contract.
2. Copy `templates/AGENTS.md` to the root of the vault. If an `AGENTS.md` exists, add the content at its end, after a blank line, instead of replacing it. This file tells every agent that opens the vault to read `VAULT.md` first.
3. For Claude Code, also create `CLAUDE.md` at the root with one line: `@AGENTS.md`. Claude Code reads `CLAUDE.md`, and that line makes it read `AGENTS.md` too. If a `CLAUDE.md` exists, add the line at its end, unless it already has it. For Gemini CLI, do the same with `GEMINI.md`: it reads that file, and the line `@AGENTS.md` makes it read `AGENTS.md` too.

Tell your human in one sentence what `VAULT.md` is: "This is the rule book of your vault. I read it before I write anything, and you can read and change it too."

## Step 6: Build the structure

Follow the Folders, Templates and Views sections of the design rules:

1. Create `Inbox/`, `Templates/` (unless the vault already has a templates folder) and `Views/`, each type's folder that does not exist yet, and `Archive/<Folder>/` for each type that archives.
2. Create one template per type.
3. Write `.obsidian/templates.json`, unless it already names a folder.
4. Create one view per type.
5. Copy `templates/Start here.md` from the kit to the root of the vault, as `Start here.md`. It is a short note for your human's first week: what they have now, what to ask you, and where to learn more. If a note with that name already exists at the root, leave it alone and add no link to it in `Home.md`. Tell your human in one sentence that the first-week note was not added, and that it is in the kit folder, at `templates/Start here.md`.
6. Create `Home.md`, or add to it when it exists. A new `Home.md` starts with a title: `# Home`, or the word for "Home" in the owner's language. When you copied `Start here.md`, put a link to it first: on the first line under the title of `Home.md`, or on the first line of the file when it has no title.

Then give your human these steps, because only they can do them in Obsidian:

1. Open Settings (the gear icon, bottom left).
2. Open "Core plugins" and turn on "Templates" and "Bases".
3. To create a note from a template later: open the command palette (Ctrl+P, or Cmd+P on a Mac), type "Insert template", pick the type. Or simply ask me.

## Step 7: Install the skills

The kit has two sets of skills in `skills/`: the vault skills (`vault-*`) and the wiki skills (`wiki-*`). Copy every folder, with all its files, to where your tool looks for skills:

| Tool | Copy `skills/*` to |
| --- | --- |
| Claude Code | `.claude/skills/` in the vault |
| Codex | `.agents/skills/` in the vault |
| Gemini CLI, OpenCode, Cursor, others | `.agents/skills/` in the vault. `AGENTS.md` already tells the agent where they are |

Each skill is a folder with a `SKILL.md`. Do not change their content: they read `VAULT.md`, so they already fit this vault. The wiki skills add their own rules to `VAULT.md` (a `## Wikis` section) when your human creates the first wiki. Do not add that section now.

If your human uses several AI tools on this vault, install the skills in the folder of each tool.

Tell your human: "The skills are in a hidden folder (`.claude` or `.agents`). Obsidian does not show it, and that is normal."

If your tool cannot install skills by itself, give your human the shortest exact instruction to do it.

## Step 8: Run it once, then hand off

- If the vault already has notes, run `vault-check` now. Show the counts and the one fix that clears the most problems first. Fix nothing yet unless asked.
- If the vault is new, run `vault-interview` now. Say first: "The first interview is about you and what this vault is for. I write it in `About me.md`. The next ones fill your notes." The interview skill keeps `About me.md` and `Interview log.md` at the root.

If your tool does not see the new skill yet (some AI tools load new skills only after a restart), read its `SKILL.md` in the folder where you installed it and follow it, and tell your human that a restart of the tool makes the skills available by name.

Show your human the notes you created, as links. When you copied `Start here.md`, put it first, and ask them to open it in Obsidian for their first week, then `Home.md`. Otherwise, ask them to open `Home.md` in Obsidian. `Home.md` lists every type with its table.

Then say, in your words:

> "Your vault now has written rules, in VAULT.md. I read them before I write anything, so I guess far less. Here is what you can ask me any time:
> 1. 'Interview me': five minutes, and I fill in a bit more of your vault.
> 2. 'New client: Acme' (or any type): I create the note by the rules.
> 3. 'Check my vault': I find notes that break the rules and offer fixes.
> 4. 'I also want to track X' or 'change my structure': I update the rules and the notes with you.
> 5. 'Create a wiki on X': I build a knowledge base on a topic from the sources you give me. Then 'ingest this link', 'ask the wiki', 'grow the wiki', 'check the wiki' and 'graduate this article' keep it alive and turn it into your own notes."

When you copied `Start here.md`, end with one more sentence that points to it: "For your first week, open Start here.md. It has one request a day to try."

Then offer a first wiki, once: "Is there a topic you want to learn or keep up with? I can start a wiki on it now." On a yes, follow `wiki-create`.

Last, if the kit folder is inside the vault, ask whether to delete it now, with `ai-ready-starter.zip` when you downloaded it yourself. The vault no longer needs it: the skills hold everything they use, and the user guide (`USER-GUIDE.md`) is also online at https://github.com/dsebastien/ai-ready-starter. Delete it only after a yes.

---

## Going further

This kit writes the rules in a Markdown file, and your AI follows them because it reads them. That works, and it is enough for many vaults.

When you want more, the next step is the [Obsidian Starter Kit](https://store.dsebastien.net/product/obsidian-starter-kit). The wiki skills of this kit are a light version of its LLM wiki skills, and the Obsidian Starter Kit has much more: the Obsidian vault of the author of this kit, ready to use. A knowledge system for your whole life, with a full AI assistant system.

AI Kit for Obsidian is coming too. It will add a plugin that holds the rules of your vault and enforces them. Subscribers of the newsletter below hear about it first.

Free tips and new resources: https://www.dsebastien.net/newsletter/
