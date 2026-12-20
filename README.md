# tmuxorch

Launch and steer teams of [Claude Code](https://claude.com/claude-code) agents in tmux.

Press one key to start a team: a lead that delegates, a writer and a reviewer, parallel
workers on their own git branches, and more. Every agent gets its own pane. They message
each other, you switch layouts while they work, and each pane shows what its agent has
cost so far, with an optional budget that stops the team when it runs out.

One Python file, no dependencies.

<img src="docs/team.png" width="900" alt="A running tmuxorch team in tmux: the lead on the left has split a task between frontend, backend and tests agents in three panes on the right, and is reviewing the reports frontend and backend sent it. Each pane border shows that agent's cost and the team total against a $2.00 budget.">

*A `team` working on a small todo app in lean mode. Frontend and backend have reported
back to the lead, which is reviewing their changes while tests still works. Each pane border
shows that agent's cost and the team total.*

## Requirements

- tmux 3.2 or newer
- Python 3.11 or newer
- Claude Code (`claude`) on your `PATH`
- git, for the setups that give each agent its own worktree (swarm, compete)

## Install

```sh
git clone https://github.com/cjensen391/tmuxorch.git
ln -s "$PWD/tmuxorch/tmuxorch" ~/.local/bin/tmuxorch   # any folder on your PATH
```

## Quick start

In your project folder, run:

```sh
tmuxorch
```

Press a key to pick a team, type a first task for the lead (or press Enter to start
without one), and you're attached to the session.

<img src="docs/launcher.png" width="760" alt="The tmuxorch launcher: one key for each of seven team setups, with the last run's cost beside two of them, and keys for view, workers, cost mode and budget">

The first time Claude Code runs in a folder, it asks each agent whether you trust the
folder. Answer in each pane.

## Team setups

| Key | Setup | Agents | How it works |
|---|---|---|---|
| `t` | team | lead, frontend, backend, tests | The lead splits the task, agrees interfaces, and delegates. |
| `p` | pair | coder, reviewer | The coder works, the reviewer reviews, for up to three rounds. |
| `l` | pipeline | planner, builder, tester, reviewer | Plan (you approve it), build, test, then review, in sequence. |
| `s` | swarm | lead, worker1–3 | Workers take independent pieces, each on its own git branch. |
| `r` | review | lead, bugs, security, performance | Specialists review in parallel; the lead checks findings and ranks them. Read-only. |
| `d` | debug | lead, detective1–3 | Each investigator tests a different theory; the lead makes the fix. |
| `c` | compete | judge, solver1–3 | Solvers attempt the same task on their own branches; the judge compares. |

In swarm, debug and compete, `+`/`-` in the launcher (or `--workers N`) sets how many
workers there are.

Agents that share a folder are told to edit only the files they were assigned. Agents
with their own worktree commit on their own branch and never push; the lead or judge
asks you before merging anything.

## While a team is running

Press `Ctrl+b`, then `O` (capital O), for the menu:

| Key | Action |
|---|---|
| `m` `g` `c` `r` `w` | View: main (lead large on the left), grid, columns, rows, one window each |
| `1`–`9` | Jump to an agent (the menu shows whether each is idle, working, or waiting for you) |
| `a` / `d` | Add / remove an agent |
| `t` | Message the lead |
| `$` / `b` | Show costs / set or change the budget |
| `n` | Launch or switch to another team |
| `X` | Stop this team |
| `?` | Keyboard reference, built from your own tmux bindings |

Changing the view rearranges the panes without restarting anything. tmuxorch adds the
`Ctrl+b O` binding to the running tmux server when a team starts (it does not edit
your `~/.tmux.conf`), and skips it if `O` is already bound to something else.

## Adding agents

`Ctrl+b O`, then `a`:

- `1`–`9` adds another copy of one of the team's roles. Copies are numbered, so a
  fourth swarm worker becomes `worker4`.
- `n` adds a new kind of agent: give it a name and say what it does.
- `m` picks its model; `w` gives it its own window instead of a place in the layout.

The lead is told about the new teammate so it can delegate to it. `Ctrl+b O`, then `d`
removes an agent (not the lead); its cost record and any git worktree are kept.

## Costs and budgets

Each pane border shows that agent's cost and the team total:

```
 coder $0.19 │ team $0.19 of $0.15
```

`tmuxorch cost` breaks it down by agent, model and tokens, and `tmuxorch cost --history`
lists past runs. The figures come from the token counts Claude Code records for each
session, priced at Anthropic's API list prices. On a Claude subscription that is not
what you are billed, but it is a fair way to compare runs and agents.

Ways to keep cost down:

- **Cost mode** (`e` in the launcher, or `--mode`):
  - `full`: models and effort as configured.
  - `lean`: helper agents on Sonnet at medium effort.
  - `frugal`: the lead on Sonnet, helpers on Haiku.
- **Budget** (`b` in the launcher, `--budget 5`, or `budget = 5` in a config). At 80%,
  agents that are working are told to finish their step and stop. At 100%, they are
  interrupted and can no longer message each other. You can still type to them
  directly. Raise the budget from the menu (`Ctrl+b O`, then `b`) or with
  `tmuxorch budget +5`.
- **Per-agent model and effort** in your own configs, for example running only the
  reviewers on Haiku.

The budget is checked every 10 seconds, so a long reply can go past it. Treat it as a
backstop, not an exact limit.

## Command line

```sh
tmuxorch up team -t "Add dark mode"          # start a team, give the lead a task
tmuxorch up swarm -w 5 -m lean -b 10 -d       # 5 workers, lean mode, $10 budget, stay detached
tmuxorch up review pair                       # start two teams at once
tmuxorch status                               # who is idle, working, or waiting for you
tmuxorch view grid                            # change layout
tmuxorch add tests                            # another copy of the tests role
tmuxorch add -n docs -p "Technical writer. Keep the README current." --model haiku
tmuxorch remove tests2
tmuxorch cost --history
tmuxorch down myproject-team
```

Sessions are named after the folder and setup, for example `myproject-team`; use
`--name` to run the same setup twice in one folder. `tmuxorch --help` and
`tmuxorch COMMAND --help` list every option.

## How agents talk to each other

Each agent is a normal interactive Claude Code session, started with an added system
prompt that explains its role, names its teammates, and gives it three commands:

```sh
tmuxorch send ROLE "message"   # deliver a message to a teammate
tmuxorch read ROLE             # see a teammate's recent output
tmuxorch status                # see who is idle, working, or waiting for you
```

Agents may run these three without asking you. Everything else, including
`tmuxorch add`, follows your normal Claude Code permission settings. `send` never types into
a pane whose Claude has exited, or into one showing a permission prompt, so one agent
cannot approve another's actions. Spotting those prompts relies on recognising Claude
Code's screen, so it is a safeguard, not a guarantee.

## Writing your own setups

Configs are TOML files in `configs/`. Put your own in `~/.config/tmuxorch/`; a file there
with the same name as a bundled one replaces it.

```toml
description = "Lead plus two Haiku researchers"   # shown in the launcher
key = "x"                 # launcher key; not one of v q e b ? + - = or a digit
view = "main"             # main, grid, columns, rows, or windows
budget = 3                # optional, dollars

[[agents]]                # the first agent is the lead and receives the task
name = "lead"
prompt = "Research lead. Split the question, delegate, and write the final answer."

[[agents]]
name = "researcher"
count = 2                 # becomes researcher1 and researcher2 (1 to 12)
model = "haiku"           # any model name or alias that claude --model accepts
effort = "low"            # low, medium, high, xhigh, or max
worktree = false          # true: its own git worktree and branch
# permission_mode = "acceptEdits"   # passed to claude --permission-mode
prompt = "Researcher. Answer the question you are given, with sources."
```

## Files and settings

- Run records (agents, session ids, costs): `~/.local/state/tmuxorch/runs/`
  (or under `$XDG_STATE_HOME`).
- `TMUXORCH_SOCKET` runs everything on a separate tmux server (`tmux -L`), which is
  useful for testing.
- `TMUXORCH_CLAUDE` overrides the command used to start Claude Code.

## License

MIT. See [LICENSE](LICENSE).
