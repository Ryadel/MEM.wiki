`mem-guard` keeps AI agents from crediting themselves in your project's history. With `agent_credit: false`, MEM's default, no commit, tag, push or pull request may carry a `Co-authored-by:` trailer naming an AI, a "Generated with" line, an assistant signature or a session link. `mem-guard` turns that rule into checks the agents cannot skip: git hooks in your repositories, hooks in the agents installed on your computer, and the rule at the top of their instruction files.

| | |
|---|---|
| Version | 1.5.1 |
| Commands | `MEM GUARD` with subcommands `CHECK`, `INSTALL`, `REMOVE` |
| Executable content | Yes: one POSIX shell script, `runner/mem-guard.sh` |
| External actions | Yes: the agents' settings and global instruction files, Claude Code's project memories, `~/.mem/guard/`, the git hooks of the project's repositories; the git template only if you choose it |
| Requirements | `sh` and git (Git for Windows ships both); Python 3 to merge the agents' JSON settings, otherwise you add those hooks by hand |

## Why it exists

A rule in a document is not enough. Coding assistants add credit lines by default, and agents have typed them by hand even with attribution switched off in their own settings and the rule in their instructions. A check that refuses the line works whichever agent writes it, and whatever it remembers.

It is an extension, not part of the core, because it changes things outside your project: the settings of every agent on the computer and the hooks of your repositories. That is a choice for you to make, on each computer, and one you can undo.

## How it works

| Layer | What it does |
|---|---|
| Git hooks | `commit-msg` refuses a message that credits an AI agent, model or tool; `pre-push` refuses outgoing commits and annotated tags that do, among those you made after the guard was installed. Older history and other people's commits are never judged. A hook your repository already has (Husky, Lefthook, pre-commit…) keeps running |
| Git template | Optional: repositories you create or clone later get the hooks at creation. It reaches every new repository, MEM's or not, so it is offered, never assumed |
| Agent hooks | In Claude Code, Codex, Factory Droid, Qwen Code, Cursor, OpenCode and Kilo Code: a commit, tag, push or pull request command that credits an AI is refused before it runs, and so are `--no-verify`, changing `core.hooksPath` and touching the guard's hooks. A pull request, merge or commit made through a GitHub, GitLab or git connector (an MCP tool) is judged by its title, body and message |
| Instructions | The rule at the top of each agent's global instruction file and, if you want, of your project's own; a note in every Claude Code project memory; Claude Code's attribution settings switched off |

The git hooks refuse only trailers that name an AI, so a colleague's co-author line still goes through when you add it yourself. The guard never sets a global `core.hooksPath`, which would silence your repositories' own hooks; if you already set one, every repository uses that folder, so the guard goes there only when you choose the template option, which then means every repository. A project whose committed `MEM.config.md` sets `agent_credit: true` gets no git hooks.

At the start of every session a check keeps the current repository's hooks in place — only where the guard belongs: the project registers mem-guard, or you installed it there — and tells the agent what else is missing.

## Installing and first setup

The extension offer at initialization, `MEM GUARD INSTALL` or the upgrade from MEM 1.4.2 shows one confirmation naming every file it changes, and asks two questions:

- whether new repositories should get the hooks at creation (the git template);
- if you have switched every hook off in an agent (`disableAllHooks` in Claude Code or Factory Droid, `hooks = false` in Codex), whether to switch them back on. Without your answer they stay off, and the check reports the guard as missing there.

Every settings file is backed up before it is changed, merged rather than overwritten, and left alone when already current. Codex runs a new hook only after you trust it with `/hooks` in Codex.

On another computer the agent notices the guard is missing and offers to install it, once per session; if you decline, it remembers that on that computer.

## Commands

| Command | What it does |
|---|---|
| `MEM GUARD` or `MEM GUARD CHECK` | Checks the guard on this computer and in the project's repositories, and offers to fix what is missing |
| `MEM GUARD INSTALL` | Installs it, after one confirmation |
| `MEM GUARD REMOVE` | Explains what each removal command takes out, and gives you the command to run |

## Configuration

None of its own. `agent_credit` in `MEM.config.md` decides whether credit lines are allowed; with `true`, committed, the repository gets no guard hooks.

## Safety and permissions

- It installs nothing until you confirm, and it needs `extensions_allow_executable_content: true`, since it ships a script.
- Removing it is your decision: the agent hooks refuse `uninstall` from an agent, so you run it yourself. `sh ~/.mem/guard/mem-guard.sh uninstall` takes out everything it added — the agent hooks, the rule blocks, the notes, the template, and the git hooks of every repository it put them in. `uninstall-repo` and `uninstall-template` remove one part; linked worktrees share their hooks, so `uninstall-repo` in one takes the guard out of all of them and names them. The script itself goes last, and stays when something could not be taken out, so that the hooks left behind still work: fix what `uninstall` reports and run it again. Your settings backups stay.
- You can always bypass a hook yourself with `--no-verify`: the guard binds agents, not you.

## Where its files and data live

| Path | What it is |
|---|---|
| `extensions/mem-guard/` in the knowledge base | The extension: `index.md` and `runner/mem-guard.sh` |
| `~/.mem/guard/mem-guard.sh` | The installed copy every hook runs |
| `~/.mem/guard/repos` | The repositories it put hooks in, so that `uninstall` finds them |
| `~/.mem/guard/backups/` | Each settings file as it was before |
| `.git/hooks/` of each repository | `commit-msg`, `pre-push` and a copy of the script |

## Limits and known issues

- An agent's file-editing tools could still change a hook or a setting; the session check reports it and puts the repository's hooks back.
- On Windows, which shell Factory Droid and Qwen Code start is not known, so the check cannot prove their hooks run there.
- Codex's trust record is not documented: after an update that changes Codex's hooks, trust them again with `/hooks`.
- Repositories set up by MEM 1.4.2, which kept no list, or created from the template keep their hooks after `uninstall` until you run `uninstall-repo` there.

## See also

- [How the Agent Works](How-the-Agent-Works): commits are yours, and unsigned by the agent
- [Configuration](Configuration): `agent_credit`
- [Extensions](Extensions): how extensions are installed and trusted
