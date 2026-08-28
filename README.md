# rpgmaker-mz-event-engineer

An Agent Skill that makes an AI coding agent an expert RPG Maker **event designer** — able to
take a description of desired game behaviour and turn it into a clean, readable, performant
event system, then implement it directly in the project's `data/*.json`.

Primary engine: **RPG Maker MZ**. Secondary: **RPG Maker MV**, with every divergence documented
and MZ treated as the reference implementation.

This is not a button reference for the Event Editor. It is an architecture-and-implementation
skill: page/state modelling, Self Switch vs Switch vs Variable, state machines, Common Events as
functions, the Parallel/Autorun cost model, move-route choreography, cutscene staging, quest and
puzzle patterns, spatial logic, performance, debugging, and safe direct editing of event JSON.

## Install

```bash
# personal
cp -r skills/rpgmaker-mz-event-engineer ~/.claude/skills/

# or per-project
mkdir -p .claude/skills && cp -r skills/rpgmaker-mz-event-engineer .claude/skills/
```

The skill activates when a request involves RPG Maker events, event pages, switches, self
switches, variables, common events, move routes, cutscenes, NPC behaviour, quest logic or event
lag — or when the working directory is an RPG Maker MZ/MV project.

## Layout

```
skills/rpgmaker-mz-event-engineer/
  SKILL.md                    purpose, workflow, hard rules, reference map
  references/                 23 topic files, loaded on demand
  recipes/                    ~35 buildable patterns, each explaining WHY it works
  scripts/                    working Python tools (stdlib only)
```

### Tools

```bash
python3 scripts/inspect_project.py <project>              # engine, IDs, plugins, event census
python3 scripts/inspect_project.py <project> --free-ids   # unused switch/variable IDs
python3 scripts/inspect_project.py <project> --map 12     # dump a map as readable pseudo-code
python3 scripts/inspect_project.py <project> --grep QUEST # search every command list

python3 scripts/validate_events.py <project>              # static analysis; exit 1 on ERROR
python3 scripts/validate_events.py <project> --level error

python3 scripts/build_event.py --demo                     # correct-by-construction builders
```

`validate_events.py` catches structural corruption (block terminators, `indent`, missing `505`
mirror lines), dangling references (undeclared switch/variable IDs, missing common events and
event IDs, MV plugin commands in MZ), and freeze risks (Autorun with no exit, waitless loops,
stalling move routes, Common Event recursion) — separated into ERROR / WARN / INFO so style
suggestions are never confused with defects.

`build_event.py` emits event JSON that matches real editor output exactly, including the
per-block `code 0` markers and the mirror `505` lines that hand-written JSON usually omits.

### Reference files

**Engine core** — `event-fundamentals` · `event-commands-mz` · `event-json-format` ·
`mv-mz-differences`
**Architecture** — `event-architecture` · `event-state-machines` · `common-events` ·
`parallel-and-autorun` · `style-guide`
**Craft** — `movement-routes` · `cutscenes` · `event-presentation` · `dialogue-eventing`
**Systems** — `npc-patterns` · `quest-patterns` · `puzzle-patterns` ·
`environment-interactions` · `spatial-eventing`
**Advanced & maintenance** — `advanced-tricks` · `script-calls-mz` · `plugins-and-eventing` ·
`performance` · `debugging` · `event-linting` · `source-index`

## RPG Asset Studio (GUI)

`app/` holds a companion desktop tool — a PyQt6 interface and CLI that extracts assets from
RPG Maker MV/MZ/VX Ace, WOLF RPG and Unity games: encryption-key discovery, bulk decryption,
archive unpacking and translatable-text export.

```bash
cd app
python -m pip install -r requirements_unity.txt
python rpg_maker_gui.py
```

Two run modes: extract assets — writing either the game's own folder tree or one flat folder
per asset kind ("keep folder structure" in the window, `--flat` on the CLI) — or rebuild a
deployed MV/MZ game as a project folder the editor can open, with `www/` flattened up, assets
decrypted and the encryption flags cleared (`python rpg_maker_tool.py project <game>`).
See `app/README.md`.

## How it was built

Technical claims are verified against primary sources rather than repeated from tutorials:

- **MZ corescript** at v1.1.0, v1.6.0 and v1.8.0, read directly and diffed — which is how the
  version-dependent Jump-to-Label frame cost, the addition of command 109 in MZ 1.5.0, and the
  timer-precision change were established.
- **MV corescript** (`rpgtkoolmv/corescript`), diffed against MZ to produce the MV/MZ reference
  — including the confirmation that `Game_Event` is functionally identical, so page, trigger and
  condition behaviour transfers between engines.
- **Real MZ project data** from published sample projects, which is how the file-format rules
  (the `code 0` block markers, the `505` route mirrors, the `657` plugin-argument lines, omitted
  trailing parameters) were confirmed by observation rather than inference.

Community sources were treated as hypotheses and confirmed against corescript before being
written down; several widely-repeated claims are documented as myths in `performance.md`.
`references/source-index.md` records every source, the discrepancies found, and how to
re-verify any claim against the corescript in front of you.

The tools are tested against real published RPG Maker MZ projects (no false positives) and
against a synthetic project seeded with each defect class (every detector fires).
