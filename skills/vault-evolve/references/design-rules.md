# Design rules for note types, templates and views

The setup guide and `vault-evolve` both follow these rules. They live here so that they stay in the vault after the setup.

## When something deserves a type

A good type:

- Has many notes, or will have.
- Has details worth filtering or sorting on (a status, a date, a person, a rating).
- Has a clear life cycle, or none at all (a person note never finishes, a project does).

Do not create a type for something that happens twice a year. A plain note is fine for that.

## What to decide for each type

- Name: singular, in the owner's words: `Client`.
- Slug: lowercase, with dashes: `client`, `reading-note`.
- Folder: `Clients/`.
- Tag: `type/client`. The tag lets Obsidian and any agent find all notes of the type, even when one is in the wrong folder.
- File name rule: for example `<Client name>`, or `YYYY-MM-DD <Topic>` for meetings. File names never contain `\ / : * ? " < > | # ^ [ ]`. Replace them with a dash or drop them.
- Properties: under eight per type. Every property must earn its place: someone fills it or filters on it. For each one:
  - `kind`: `text`, `number`, `date`, `datetime`, `checkbox`, `list` (several values) or `link` (a wikilink to another note).
  - `required`: true or false.
  - `values`: the allowed values, when the list is closed. A `text` property with `values` holds exactly one of them. A `list` property with `values` holds any of them. Values are lowercase and may contain spaces (`on hold`).
  - `default`: optional. `today` means the date of creation, and fits only dates that describe the creation (a meeting logged the same day). A date for something planned (a lesson next week, a due date) has no default.
  - `target`: for a `link`, the slug of the type it points to.
- Status: a `text` property with `values` in order, when the type has a life cycle. Name which values mean "done".
- Done rule: `when` (for example `status = delivered or status = cancelled`, or `never`) and `then`: `stay`, or `archive` (move to `Archive/<Folder>/`).
- Sections: the headings a new note starts with.

## Existing vaults

Fit the vault that is there. Never impose the kit's defaults over the owner's choices.

- Folders: keep the existing folder names. Write them in the contract.
- Templates folder: if `.obsidian/templates.json` already names a folder, use it (for example `_templates/`), write it in the vault-wide rules and in each `template:` path, and leave `templates.json` alone. Leave the existing templates alone too.
- Tags: keep the tags a note already has. Add the type tag next to them. When the vault already tags a type in a consistent way (`client` on every client note), offer to use that tag as the type tag instead of a new one.
- Properties: when an existing key means the same thing as a contract property (`state` for `status`), pick one name with the owner and write it in the contract. `vault-check` then offers to rename the other key.
- `Home.md` and `AGENTS.md`: when they exist, add to them. Never replace them.
- Owner rules: read the existing `AGENTS.md`, `CLAUDE.md` and any rules note. Copy each rule that touches notes into the vault-wide rules of `VAULT.md`, in the owner's words. When a rule of the owner and a rule of the kit disagree, the owner's rule wins.

## Folders

Create once, at the root: `Inbox/`, `Templates/` (or the existing templates folder), `Views/`. For each type, create its folder, and `Archive/<Folder>/` when its done rule is `archive`.

## Templates

One template per type: `Templates/<Type name>.md` (or in the existing templates folder). It holds the properties of the type, in the contract order, then the sections as headings.

```markdown
---
tags:
  - type/meeting
date: "{{date:YYYY-MM-DD}}"
client:
project:
---

## Notes

## Decisions

## Actions
```

- `tags` is always a YAML list.
- Quote every value that holds `{{` or `[[`. Unquoted, it breaks the YAML.
- Use `"{{date:YYYY-MM-DD}}"` only for a property whose default is `today`. Leave other dates empty.
- Use the default value for a property with a default (`status: lead`). Leave the others empty, link properties included.
- Do not put `{{title}}` in a property: it gives the file name, which is rarely the value you want.

The templates work with the Templates core plugin of Obsidian. Its configuration is `.obsidian/templates.json`: `{"folder": "Templates"}` (merge it with the existing file when there is one).

## Views

One view per type: `Views/<Folder>.base`, an Obsidian Bases file (a table over notes, built into Obsidian). It filters on the type's tag, and it leaves out the templates folder: the template of a type carries the type's tag too, so without that line it shows up in the table as a note. Use the name of the vault's templates folder, and keep the quotes around the line. Adapt the columns (`order`) to the properties of the type.

```yaml
filters:
  and:
    - file.hasTag("type/project")
    - '!file.inFolder("Templates")'
views:
  - type: table
    name: All
    order:
      - file.name
      - status
      - client
      - due
  - type: table
    name: Open
    filters:
      and:
        - 'status != "delivered"'
        - 'status != "cancelled"'
    order:
      - file.name
      - status
      - client
      - due
```

Add one `status != "<value>"` line per done value. A type with no status gets the `All` view only.

`Home.md` at the root links to `VAULT.md` and embeds each view: `![[Views/Projects.base]]`, under a heading per type. When `Home.md` exists, add a section at its end.
