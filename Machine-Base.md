Which runtimes and tools a computer has, and where, is not knowledge about your project: it is different on every
machine, and a copy in a repository misleads every colleague who clones it. Since 1.3.0 MEM keeps those facts in a
**machine base** — one per user account per computer, outside every repository, shared by every project on that
computer. This page explains what it holds, how projects use it, and how upgrades use it to run each step only once.

## Why it exists

On a computer with many MEM projects, each agent used to find out the machine on its own: one project's agent decided
Python was missing, another that pandoc was, each from a quick probe that was written down nowhere — or written into
that project's knowledge base, where it reached your colleagues through git and was wrong on their machines.

With a machine base, every project reads the same description of the computer. A tool found while working on one
project is known in all the others, a correction made in one is seen by all of them, and the knowledge base keeps only
what is true everywhere: what the project **needs**.

Nothing has to be set up. There are no hooks, no environment variables and no settings in your agent's own
configuration: your agent reads `MEM.md`, and `MEM.md` tells it where the machine base is. It is created the first time
it is needed, and a computer without one is a normal state — the agent simply probes.

## What it holds

```text
~/.mem/                          %USERPROFILE%\.mem\ on Windows
  README.md                      what this folder is
  hosts/<hostname>/              everything about one computer; only that computer writes here
    machine.md                   OS, shells, runtimes and tools, with paths and dates
    upgrades.md                  upgrade steps already applied on this computer
    projects.md                  the projects seen on this computer, with their versions
    checkouts/<checkout>.md      local data for one checkout of a project
  guard/                         mem-guard, when installed: mem-guard.sh, its repository list, settings backups
  <extension-id>/                extensions' own state, such as mem-stats' ledger
```

`machine.md` opens with a short summary — OS, shells, runtimes with their paths, the tools root, tools not found —
which the agent reads at the start of a session. The details of a tool are read only when that tool is needed.
[mem-toolbox](mem-toolbox), when installed, adds its catalogue choices, the tools root and the agent environments.

## Observations, not verdicts

Everything in `machine.md` is an **observation** with a date and the way it was made:

- a recorded path is trusted over a quick look at `PATH` that fails, and is changed only when the path itself stops
  working — and then for every project at once;
- "not found" never proves a tool is missing: it expires after 30 days, and the agent checks once more before telling
  you anything is not installed. On Windows, a Python shortcut under `WindowsApps` counts only if it really answers — without a
  Store installation behind it, it just opens the Store;
- whether a version is good enough depends on the project, so it is decided when a project uses the tool, against
  that project's minimum — never stored for everyone.

Your answers — where portable tools live, which Python environment to use, a tool you declined — are kept until you
change them.

## Three identities

| | Identifies | Where |
|---|---|---|
| `project_id` | the project, for everyone and on every computer | `MEM.config.md`, committed |
| host | this computer, for your user account | the computer's name; `machine.md` also records the OS machine id, to recognize a renamed computer |
| checkout | one clone or worktree of a project on this computer | derived from the folder's path |

Your user account on the computer is the boundary of everything local; your git identity plays no part in it. Two
clones of the same project on one computer share the `project_id` but keep their local data apart.

## Several computers, several agents

Each computer reads and writes only its own `hosts/<hostname>/`. You may therefore sync `~/.mem/` between your own
computers — with OneDrive, a private repository, anything — and each keeps its own facts, its own upgrade record and
its own project list. MEM itself never syncs anything. Extensions' state folders (`~/.mem/<extension-id>/`) belong to
one machine and should not be synced.

Several agents may write the same file at once. Every write runs as one short command: it checks what it is about to
write, takes a lock that the operating system itself releases when the command ends — even if it is killed — re-reads
the file, merges its change with whatever another agent wrote in the meantime, and replaces the file in one step.
Nothing is lost, no file is left half written, and a malformed or missing record changes nothing. The small `.lock`
files you may see beside these files are part of the mechanism: leave them in place.

## Keeping the knowledge base clean

The knowledge base is shared through git, so it holds nothing true of one computer only: no machine paths, hostnames,
user names, or "this tool is installed". It says what the project **requires** — a tool and its minimum version — and
the machine base says what this computer has. Logs, troubleshooting notes and examples may still show a path where
the path is the point. `MEM LINT` points out what slipped into the rest, and [mem-workspace](mem-workspace)'s
`CHECK` does the same for your public repositories.

## Upgrades

An update can need more than a new `MEM.md`: moving a file, adding a setting, cleaning up what an older version left.
Since 1.3.0 these are written as **steps** in `MEM.upgrade.md`, and an extension can bring its own in an `UPGRADE.md`.
Each step checks whether it is needed and whether it is already done, so running it twice changes nothing; each one
says whether it concerns the project, the computer, or one checkout.

What each step did is recorded:

| Step concerns | Recorded in | So it runs |
|---|---|---|
| the project | `MEM.upgrades.md`, committed | once for everyone: a colleague who pulls an upgraded project does not repeat it |
| the computer | `~/.mem/hosts/<hostname>/upgrades.md` | once per computer, not once per project |
| one checkout | the same file, by checkout | once per clone or worktree |

You see one plan per upgrade, with one confirmation: what runs on its own — only ever inside `~/.mem/` — what needs
your approval, what is blocked and why, what was already done from another project. A step you postpone, or one that
fails, stays pending and comes back; a step you refuse is remembered and not proposed again. An interrupted upgrade
picks up where it stopped. At the start of a session the agent reads the two short records, compares them with the installed versions,
and reads nothing more when nothing changed and nothing is pending.

The first such upgrade is 1.3.0 itself: it creates this computer's machine base — importing what
[mem-toolbox](mem-toolbox) 1.0.x had already recorded, without asking again — proposes a `project_id`, and lists any
machine facts left in the knowledge base, with a fix for each.

## Limits

- **A project not yet upgraded sees the old picture.** Projects still on `mem-toolbox` 1.0.x keep using their old
  machine file; what they find is merged into the new one, but corrections made by upgraded projects do not reach
  them until they are upgraded too.
- **The machine base is lost with the machine.** It is in no repository; it can be rebuilt by probing, or kept by
  syncing `~/.mem/` between your computers.
- **Sandboxed agents need a hand.** An agent that cannot write outside the repository shows you what to save and where;
  it never writes machine facts into the repository instead.

## See also

- Specification: [src/MEM.md](https://github.com/Ryadel/MEM/blob/main/src/MEM.md), "Machine base" and "Upgrade steps
  and ledgers"
- Upgrade steps: [MEM.upgrade.md](https://github.com/Ryadel/MEM/blob/main/MEM.upgrade.md), "Running an upgrade"
- [mem-toolbox](mem-toolbox) · [Configuration](Configuration) · [Knowledge Base](Knowledge-Base)
