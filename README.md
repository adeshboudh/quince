# quince

Six skills for planned work. You use the first three; the manager hands the last three to workers:

- `clarify` asks what is missing, names what is new, and restates the task until you say yes.
- `plan` turns the agreed design into checkpoints and, after your yes, tickets.
- `manager` runs the plan one checkpoint at a time. It is user-only: you start it yourself (in forge, `/skill manager`), and where the harness honours `disable-model-invocation` the model cannot load it on its own.
- `test` writes the failing test for one checkpoint, red for the plan's reason.
- `build` is for a worker with no shell: make the test pass with the smallest change, touch only the listed files.
- `review` is for a read-only reviewer: read the change and report real problems, one per line.

The skills refer to each other by these plain names, so a reference such as "the `plan` skill" resolves in any harness that installs them under their own names. In forge a plugin's skills are shown as `quince:<name>`, and forge also accepts the plain name when only one plugin has it.

Files go under `docs/work/<name>/` in your project.

## Install

### Any harness (Claude Code, OpenCode, Pi and others), with the `skills` CLI

    npx skills add adeshboudh/quince --skill '*'

One command installs all six. `--skill '*'` means every skill in the repository; without it you are asked to pick. Add `-a claude-code opencode pi` to name the harnesses, `-g` to install for every project instead of this one, and `-y` to skip the prompts. `npx skills add adeshboudh/quince --list` shows what is inside and installs nothing. I ran the command above into a scratch project: the six skills landed in `.agents/skills/` (which OpenCode and Pi read) with links for Claude Code. I did not run the skills inside each harness.

### In forge

Open `/plugins`, press `i`, and type:

    https://github.com/adeshboudh/quince

Forge clones it, shows you the skills it would add, and copies nothing until you press Enter a second time. Or press `m` and give the same address: this repository is also a one-plugin marketplace (`.claude-plugin/marketplace.json`).

By hand:

    git clone https://github.com/adeshboudh/quince ~/.forge-agent/plugins/quince

The folder name is the plugin's name, so keep it `quince`. Forge never installs into a project; plugins live in your own `~/.forge-agent/plugins/`.

## What it needs

`manager` starts workers with a subagent tool: `subagent` in forge, or the harness's own (Claude Code's Agent tool, OpenCode's task tool). It needs a worker that may edit and one that is read-only.

- **forge** enforces the scope: the call carries `files` (what the worker may change) and `locked` (the test), and forge refuses any other write. Add the two profiles below.
- **Other harnesses** do not enforce it, so the manager puts the same lists in the brief and checks `git diff --name-only` afterwards. The worker has no `ask_manager` tool there and ends its report with its question instead. Define the writer and reviewer agents in your harness from `profiles/writer.md` and `profiles/reviewer.md`; their `tools:` line uses forge's tool names, so change it to your harness's.

Hooks, commands and MCP servers are not part of this plugin.

## Profiles

`profiles/writer.md` and `profiles/reviewer.md` are the two subagent profiles `manager` uses. Neither forge plugins nor `npx skills` install a profile (a profile chooses which tools a worker has, so only you may add one). In forge, copy them yourself:

```
cp ~/.forge-agent/plugins/quince/profiles/*.md ~/.forge-agent/agents/
```

The writer may read and edit files but has no shell: the manager runs the test and sends the first failing line back. The reviewer cannot edit.
