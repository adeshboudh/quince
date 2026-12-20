# workflow

Six skills for planned work. You use the first three; the manager hands the last three to workers:

- `workflow:clarify` asks what is missing, names what is new, and restates the task until you say yes.
- `workflow:plan` turns the agreed design into checkpoints and, after your yes, tickets.
- `workflow:manager` runs the plan one checkpoint at a time. It is user-only: start it with `/skill workflow:manager`, the model cannot load it on its own.
- `workflow:test` writes the failing test for one checkpoint, red for the plan's reason.
- `workflow:build` is for a worker with no shell: make the test pass with the smallest change, touch only the listed files.
- `workflow:review` is for a read-only reviewer: read the change and report real problems, one per line.

Files go under `docs/work/<name>/` in your project.

## Install

In forge, open `/plugins`, press `i`, and type:

    https://github.com/adeshboudh/workflow

Forge clones it, shows you the skills it would add, and copies nothing until you press Enter a second time. Or press `m` and give the same address: this repository is also a one-plugin marketplace (`.claude-plugin/marketplace.json`).

By hand:

    git clone https://github.com/adeshboudh/workflow ~/.forge-agent/plugins/workflow

The folder name is the plugin's name, so keep it `workflow`: the skills refer to each other as `workflow:plan`. Forge never installs into a project; plugins live in your own `~/.forge-agent/plugins/`.

## What it needs

`manager` starts workers with `spawn_subagent`, so it needs two profiles in `~/.forge-agent/agents/`: one that may edit (the writer) and one that is read-only (the reviewer). A plugin cannot ship profiles yet; `manager` tells you which to add if they are missing.

Hooks, commands and MCP servers are not part of this plugin, and forge would not load them from one.

## Profiles

`profiles/writer.md` and `profiles/reviewer.md` are the two sub-agent profiles the `manager` skill uses. A plugin cannot install a profile (a profile chooses which tools a worker has, so only you may add one). Copy them yourself:

```
cp ~/.forge-agent/plugins/workflow/profiles/*.md ~/.forge-agent/agents/
```

The writer may read and edit files but has no shell: the manager runs the test and sends the first failing line back. The reviewer cannot edit.
